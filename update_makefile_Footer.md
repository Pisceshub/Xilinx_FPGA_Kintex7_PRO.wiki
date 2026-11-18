#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import configparser
import os
import sys
import re
import glob
import shlex
import tempfile
import subprocess

from io import StringIO

# ============================================================
# Global configuration
# ============================================================
cfg = configparser.ConfigParser(interpolation=None)
cfg.optionxform = str

visited = set()
mk_includes = []

special_sec = {
    "include",
    "user_define_scripts",
    "make_switch",
}

make_switches = {}
make_vars = dict(os.environ)
mk_stack = []
root_make_pwd = os.path.abspath(os.getcwd())
DEBUG = False

# ============================================================
# Files to skip
# ============================================================
SKIP_FILE_BASENAMES = {
    ".cshrc", ".tcshrc", ".bashrc", ".bash_profile", ".bash_login",
    ".profile", ".zshrc", ".zprofile", ".vimrc",
}
SKIP_FILE_SUFFIXES = {
    ".cshrc", ".tcshrc", ".bashrc", ".zshrc", ".vimrc",
}

def _should_skip_file(path):
    if not path:
        return True
    basename = os.path.basename(path).lower()
    if basename in SKIP_FILE_BASENAMES:
        return True
    _, ext = os.path.splitext(basename)
    if ext.lower() in SKIP_FILE_SUFFIXES:
        return True
    return False

# ============================================================
# Parse make command line args (like mode=Hi1660V100_B200)
# ============================================================
def _parse_cmdline_args():
    for arg in sys.argv[1:]:
        m = re.match(r"^([A-Za-z_][A-Za-z0-9_.-]*)=(.*)$", arg)
        if m:
            key, value = m.groups()
            make_vars[key] = value
            if DEBUG:
                print(f"[DEBUG] cmdline override: {key}={value}")

# ============================================================
# Make variable assignment handler
# ============================================================
def update_make_var(line):
    pattern = re.compile(
        r"^\s*(?:export\s+)?"
        r"([A-Za-z_][A-Za-z0-9_.-]*)\s*"
        r"(:=|=|\?=|\+=)\s*(.*?)\s*$"
    )
    match = pattern.match(line)
    if not match:
        return
    key, op, value = match.groups()

    if op == ":=":
        make_vars[key] = expand_make_vars(value, strict=False)
    elif op == "=":
        make_vars[key] = value
    elif op == "?=":
        if key not in make_vars:
            make_vars[key] = value
    elif op == "+=":
        old = make_vars.get(key, "")
        if old:
            make_vars[key] = f"{old} {value}"
        else:
            make_vars[key] = value

# ============================================================
# Make function helpers
# ============================================================
def _split_make_args(argstr):
    parts = []
    depth = 0
    buf = []
    for ch in argstr:
        if ch in "({":
            depth += 1
            buf.append(ch)
        elif ch in ")}":
            depth -= 1
            buf.append(ch)
        elif ch == "," and depth == 0:
            parts.append("".join(buf))
            buf = []
        else:
            buf.append(ch)
    parts.append("".join(buf))
    return parts

def _patsubst_one(pat, rep, word):
    if "%" not in pat:
        return rep if word == pat else word
    pre, _, suf = pat.partition("%")
    if not (word.startswith(pre) and word.endswith(suf)
            and len(word) >= len(pre) + len(suf)):
        return word
    stem = word[len(pre):len(word) - len(suf)] if suf else word[len(pre):]
    if "%" in rep:
        return rep.replace("%", stem, 1)
    return rep

# ============================================================
# Make variable expansion
# ============================================================
def expand_make_vars(value, depth=0, strict=True):
    if depth > 30:
        raise RuntimeError(f"Make variable recursive expansion overflow: {value}")

    placeholder = "\x00DOLLAR\x00"
    value = value.replace("$$", placeholder)

    result = []
    i = 0
    n = len(value)
    while i < n:
        ch = value[i]
        if ch != '$' or i + 1 >= n:
            result.append(ch)
            i += 1
            continue

        nxt = value[i + 1]
        if nxt in ('(', '{'):
            close_ch = ')' if nxt == '(' else '}'
            depth_c = 1
            j = i + 2
            while j < n:
                if value[j] == nxt:
                    depth_c += 1
                elif value[j] == close_ch:
                    depth_c -= 1
                    if depth_c == 0:
                        break
                j += 1
            if j >= n:
                result.append(value[i])
                i += 1
                continue
            inner = value[i + 2:j]
            result.append(_expand_inner(inner, depth, strict))
            i = j + 1
            continue

        result.append(ch)
        i += 1

    return "".join(result).replace(placeholder, "$")

_FUNC_NAMES = {
    "subst", "patsubst", "lastword", "dir", "realpath", "shell",
    "strip", "notdir", "basename", "suffix", "addprefix", "addsuffix",
}

def _expand_inner(inner, depth, strict=True):
    m = re.match(r"^([a-zA-Z_][a-zA-Z0-9_]*)\s+(.*)$", inner, re.S)
    if m and m.group(1) in _FUNC_NAMES:
        return _call_make_func(m.group(1), m.group(2), depth, strict)

    key = inner.strip()
    if key == "MAKEFILE_LIST":
        return mk_stack[-1] if mk_stack else ""
    if key not in make_vars:
        if strict:
            return ""
        else:
            return f"$({key})"
    return expand_make_vars(str(make_vars[key]), depth + 1, strict)

def _call_make_func(fname, args_raw, depth, strict=True):
    if fname == "subst":
        parts = _split_make_args(args_raw)
        if len(parts) != 3:
            raise RuntimeError(f"subst expects 3 args, got {len(parts)}: {args_raw!r}")
        fr = expand_make_vars(parts[0], depth + 1, strict)
        to = expand_make_vars(parts[1], depth + 1, strict)
        text = expand_make_vars(parts[2], depth + 1, strict)
        return text.replace(fr, to)

    if fname == "patsubst":
        parts = _split_make_args(args_raw)
        if len(parts) != 3:
            raise RuntimeError(f"patsubst expects 3 args, got {len(parts)}: {args_raw!r}")
        pat = expand_make_vars(parts[0], depth + 1, strict)
        rep = expand_make_vars(parts[1], depth + 1, strict)
        words = expand_make_vars(parts[2], depth + 1, strict).split()
        return " ".join(_patsubst_one(pat, rep, w) for w in words)

    if fname == "lastword":
        a = expand_make_vars(args_raw, depth + 1, strict).split()
        return a[-1] if a else ""

    if fname == "dir":
        a = expand_make_vars(args_raw, depth + 1, strict)
        if not a.strip():
            return ""
        out = []
        for tok in a.split():
            p = os.path.dirname(tok)
            out.append((p + os.sep) if p else "./")
        return " ".join(out)

    if fname == "realpath":
        a = expand_make_vars(args_raw, depth + 1, strict)
        if not a.strip():
            return ""
        return " ".join(os.path.realpath(t) for t in a.split())

    if fname == "shell":
        a = expand_make_vars(args_raw, depth + 1, strict)
        # 内部解析时为了防止卡住，做个假（但我们不会把这个假的值写进 mk）
        if "date" in a:
            return "20260101 000000"
        try:
            out = subprocess.check_output(
                a, shell=True, cwd=root_make_pwd,
                stderr=subprocess.DEVNULL, text=True
            )
            return out.rstrip("\n")
        except Exception:
            return ""

    if fname == "strip":
        return " ".join(expand_make_vars(args_raw, depth + 1, strict).split())

    if fname == "notdir":
        a = expand_make_vars(args_raw, depth + 1, strict)
        return " ".join(os.path.basename(t) for t in a.split())

    if fname == "basename":
        a = expand_make_vars(args_raw, depth + 1, strict)
        return " ".join(os.path.splitext(t)[0] for t in a.split())

    if fname == "suffix":
        a = expand_make_vars(args_raw, depth + 1, strict)
        return " ".join(
            os.path.splitext(t)[1] for t in a.split() if os.path.splitext(t)[1]
        )

    if fname == "addprefix":
        parts = _split_make_args(args_raw)
        pre = expand_make_vars(parts[0], depth + 1, strict)
        words = expand_make_vars(parts[1], depth + 1, strict).split() if len(parts) > 1 else []
        return " ".join(pre + w for w in words)

    if fname == "addsuffix":
        parts = _split_make_args(args_raw)
        suf = expand_make_vars(parts[0], depth + 1, strict)
        words = expand_make_vars(parts[1], depth + 1, strict).split() if len(parts) > 1 else []
        return " ".join(w + suf for w in words)

    raise RuntimeError(f"Unsupported make function `${fname}`\nArgs: {args_raw!r}")

# ============================================================
# Eval ifeq / ifneq / ifdef / ifndef
# ============================================================
def _eval_cond(cond_str):
    cond_str = cond_str.strip()
    m = re.match(r"^(ifdef|ifndef)\s+([A-Za-z_][A-Za-z0-9_.-]*)$", cond_str)
    if m:
        op, key = m.groups()
        is_defined = (key in make_vars and str(make_vars[key]).strip() != "")
        return is_defined if op == "ifdef" else not is_defined

    m = re.match(r"^(ifeq|ifneq)\s*(.*)$", cond_str, re.S)
    if m:
        op, args = m.groups()
        args = args.strip()

        if args.startswith("(") and args.endswith(")"):
            inner = args[1:-1]
            parts = _split_make_args(inner)
            if len(parts) == 2:
                a, b = parts
            else:
                a, b = inner, ""
        elif '"' in args or "'" in args:
            parts = shlex.split(args)
            if len(parts) >= 2:
                a, b = parts[0], parts[1]
            else:
                a, b = args, ""
        else:
            parts = args.split(None, 1)
            if len(parts) >= 2:
                a, b = parts[0], parts[1]
            else:
                a, b = args, ""

        va = expand_make_vars(str(a), strict=False).strip()
        vb = expand_make_vars(str(b), strict=False).strip()

        is_eq = (va == vb)
        return is_eq if op == "ifeq" else not is_eq

    return True

# ============================================================
# Normalize lines
# ============================================================
_ASSIGN_LIKE = re.compile(
    r"^[ \t]*(?:export\s+)?[A-Za-z_][A-Za-z0-9_.-]*\s*(:=|=|\?=|\+=)"
)

def _normalize_line(line):
    if line.startswith("\t") and _ASSIGN_LIKE.match(line):
        return line.lstrip("\t")
    return line

def _indent_line(line, level):
    if not line.strip():
        return line
    body = line.rstrip("\r\n")
    suffix = line[len(body):]
    body = body.lstrip(" \t")
    return (" " * (level * 4)) + body + suffix

_COND_START = re.compile(r"^\s*(ifeq|ifneq|ifdef|ifndef)\b(.*)$")
_COND_ELSE  = re.compile(r"^\s*else\b")
_COND_END   = re.compile(r"^\s*endif\b")

def _is_target_line(line):
    s = line.lstrip(" \t")
    if not s or s.startswith("#"):
        return False
    if re.match(r"^[A-Za-z_][A-Za-z0-9_.-]*\s*(?::=|\?=|\+=|=)", s):
        return False
    if re.match(r"^[^\s:=#][^:=#]*:(?!=)", s):
        return True
    return False

# ============================================================
# Parse include arguments
# ============================================================
def parse_include_args(include_args_raw, path, line_num, mk_dir):
    include_args = expand_make_vars(include_args_raw, strict=True)
    try:
        files = shlex.split(include_args, posix=False)
    except ValueError as e:
        raise RuntimeError(
            f"Invalid include syntax:\nFile: {path}\nLine: {line_num}\nError: {e}"
        )
    resolved = []
    for f in files:
        f = f.strip("\"'")
        f = os.path.expandvars(f)
        if os.path.isabs(f):
            p = f
        else:
            p = os.path.join(root_make_pwd, f)
        p = os.path.normpath(os.path.abspath(p))
        resolved.append(p)
    return resolved

# ============================================================
# Merge backslash line continuation
# ============================================================
def merge_continue_lines(raw_lines):
    merged = []
    buf = ""
    for line in raw_lines:
        stripped = line.rstrip("\r\n")
        if stripped.endswith("\\"):
            buf += stripped[:-1] + " "
        else:
            merged.append(buf + line)
            buf = ""
    if buf:
        merged.append(buf + "\n")
    return merged

# ============================================================
# INI parser
# ============================================================
def load_ini(path):
    abspath = os.path.abspath(path)
    if abspath in visited:
        return
    if not os.path.isfile(abspath):
        raise FileNotFoundError(f"INI file not found: {abspath}")
    visited.add(abspath)
    base_dir = os.path.dirname(abspath)

    with open(abspath, "r", encoding="utf-8") as f:
        content = f.read()

    first_line = content.lstrip().splitlines()[0] if content.strip() else ""
    if not first_line.startswith("["):
        content = "[__root__]\n" + content

    tmp_cfg = configparser.ConfigParser(interpolation=None)
    tmp_cfg.optionxform = str
    tmp_cfg.read_file(StringIO(content), source=abspath)

    for sec in tmp_cfg.sections():
        if sec in special_sec:
            continue
        if sec not in cfg:
            cfg[sec] = {}
        for key, value in tmp_cfg[sec].items():
            clean_key = key.rstrip(":").strip()
            clean_value = value.strip()

            # 核心修复：如果原始 key 是以 : 结尾的，说明用户写的是 :=，此时需要把 value 开头的 = 剥离
            if key.rstrip().endswith(":") and clean_value.startswith("="):
                clean_value = clean_value[1:].strip()

            if clean_key not in make_vars:
                make_vars[clean_key] = clean_value
            cfg[sec][clean_key] = clean_value

    if "USER" not in make_vars and "USERNAME" in make_vars:
        make_vars["USER"] = make_vars["USERNAME"]
    if "USERNAME" not in make_vars and "USER" in make_vars:
        make_vars["USERNAME"] = make_vars["USER"]

    for key in list(make_vars.keys()):
        if isinstance(make_vars[key], str) and "$" in make_vars[key]:
            make_vars[key] = expand_make_vars(make_vars[key], strict=False)

    if "include" in tmp_cfg.sections():
        for _, inc_ini in tmp_cfg["include"].items():
            inc_ini = inc_ini.strip()
            if _should_skip_file(inc_ini):
                continue
            real_inc = os.path.join(base_dir, inc_ini)
            load_ini(real_inc)

    if "user_define_scripts" in tmp_cfg.sections():
        for _, inc_mk in tmp_cfg["user_define_scripts"].items():
            inc_mk = inc_mk.strip()
            if _should_skip_file(inc_mk):
                continue
            real_mk_path = expand_make_vars(inc_mk, strict=False)
            if not os.path.isabs(real_mk_path):
                real_mk_path = os.path.join(root_make_pwd, real_mk_path)
            mk_includes.append(os.path.normpath(real_mk_path))

    if "make_switch" in tmp_cfg.sections():
        for key, value in tmp_cfg["make_switch"].items():
            make_switches[key] = value.strip()

# ============================================================
# Find cfg.ini upward
# ============================================================
def find_ini(start_path: str):
    cur = os.path.abspath(start_path)
    while True:
        candidate = os.path.join(cur, "cfg", "cfg.ini")
        if os.path.isfile(candidate):
            return candidate
        parent = os.path.dirname(cur)
        if parent == cur:
            break
        cur = parent
    return None

# ============================================================
# Make variable initialization
# ============================================================
def init_make_vars():
    if "USER" not in make_vars and "USERNAME" in make_vars:
        make_vars["USER"] = make_vars["USERNAME"]
    if "USERNAME" not in make_vars and "USER" in make_vars:
        make_vars["USERNAME"] = make_vars["USER"]

    for key, value in make_switches.items():
        if key not in make_vars:
            make_vars[key] = value

    for sec in cfg.sections():
        for key, value in cfg[sec].items():
            if key not in make_vars:
                make_vars[key] = value

    for key in list(make_vars.keys()):
        if isinstance(make_vars[key], str) and "$" in make_vars[key]:
            make_vars[key] = expand_make_vars(make_vars[key], strict=False)

# ============================================================
# Recursive Makefile expansion
# ============================================================
def expand_makefile(path, stack=None):
    if stack is None:
        stack = []

    if _should_skip_file(path):
        return ""

    path = os.path.expanduser(path)
    path = os.path.abspath(path)

    if path in stack:
        raise RuntimeError("Circular Makefile include:\n" + "\n".join(stack + [path]))
    if not os.path.isfile(path):
        raise FileNotFoundError(f"Makefile not found: {path}")

    stack = stack + [path]
    mk_stack.append(path)
    mk_dir = os.path.dirname(path)

    with open(path, "r", encoding="utf-8") as f:
        raw_lines = f.readlines()
    merged_lines = merge_continue_lines(raw_lines)

    include_pattern = re.compile(r"^\s*(-?include|sinclude)\s+(.+?)\s*$")
    cond_start_pat = re.compile(r"^\s*(ifeq|ifneq|ifdef|ifndef)\b(.*)$")
    cond_else_pat = re.compile(r"^\s*else\b")
    cond_end_pat = re.compile(r"^\s*endif\b")

    for line in merged_lines:
        if cond_start_pat.match(line) or cond_else_pat.match(line) or cond_end_pat.match(line):
            continue
        if include_pattern.match(line):
            continue
        update_make_var(line)

    result = []
    cond_stack = []

    def is_active():
        return all(c['active'] for c in cond_stack)

    for line_num, line in enumerate(merged_lines, 1):
        m_cond = cond_start_pat.match(line)
        if m_cond:
            directive = m_cond.group(1)
            args = m_cond.group(2)
            parent_active = is_active()
            cond_true = _eval_cond(f"{directive}{args}") if parent_active else False
            cond_stack.append({
                'parent_active': parent_active,
                'taken': cond_true,
                'active': parent_active and cond_true
            })
            result.append(_indent_line(line, max(len(cond_stack) - 1, 0)))
            continue

        if cond_else_pat.match(line):
            if cond_stack:
                top = cond_stack[-1]
                if top['taken']:
                    top['active'] = False
                else:
                    top['active'] = top['parent_active']
                    top['taken'] = True
            result.append(_indent_line(line, max(len(cond_stack) - 1, 0)))
            continue

        if cond_end_pat.match(line):
            if cond_stack:
                cond_stack.pop()
            result.append(_indent_line(line, max(len(cond_stack), 0)))
            continue

        if not is_active():
            result.append(_indent_line(line, len(cond_stack)))
            continue

        m_inc = include_pattern.match(line)
        if m_inc:
            directive = m_inc.group(1)
            inc_args_raw = m_inc.group(2).strip()
            inc_args_raw = inc_args_raw.split("#", 1)[0].strip()
            if not inc_args_raw:
                continue

            inc_files = parse_include_args(inc_args_raw, path, line_num, mk_dir)
            for inc_file in inc_files:
                if _should_skip_file(inc_file):
                    continue
                if "*" in inc_file or "?" in inc_file:
                    matched = sorted(glob.glob(inc_file))
                else:
                    matched = [inc_file] if os.path.isfile(inc_file) else []
                matched = [m for m in matched if not _should_skip_file(m)]
                if not matched:
                    if directive == "include":
                        raise FileNotFoundError(
                            f"Include file not found:\n{inc_file}\nFrom: {path}:{line_num}"
                        )
                    continue
                for sub_mk in matched:
                    result.append(f"\n# ===== BEGIN: {sub_mk} =====\n")
                    result.append(expand_makefile(sub_mk, stack))
                    result.append(f"\n# ===== END: {sub_mk} =====\n")
            continue

        line2 = _normalize_line(line)
        if not line2.strip():
            result.append(line2)
            continue
        if line2.startswith("\t"):
            result.append(line2)
            continue
        if _is_target_line(line2):
            result.append(line2)
            continue

        if len(cond_stack) > 0:
            result.append(_indent_line(line2, len(cond_stack)))
        else:
            result.append(line2)

    mk_stack.pop()
    return "".join(result)

# ============================================================
# Generate final Makefile
# ============================================================
def write_makefile(cfg_mk):
    output = []
    output.append("# Auto generated from ini, DO NOT EDIT!\n\n")

    # 强制 make 使用兼容 bash 的 shell，避免 Windows 下 date 报错
    output.append("SHELL := bash\n\n")

    for key, value in make_switches.items():
        # 【原汁原味】：直接输出原始的 ini 字符串（包括 $(shell date ...) 和 $(USER)）
        output.append(f"export {key} := {value}\n")
    output.append("\n")

    for sec in cfg.sections():
        in_switch = sec in make_switches
        if in_switch:
            output.append(f"ifeq ($({sec}),on)\n")
        indent = "    " if in_switch else ""
        for key, value in cfg[sec].items():
            output.append(f"{indent}export {key} := {value}\n")
        if in_switch:
            output.append("endif\n")
        output.append("\n")

    for inc in mk_includes:
        if _should_skip_file(inc):
            continue
        output.append(f"\n# ===== ROOT INCLUDE: {inc} =====\n")
        expanded = expand_makefile(inc)
        output.append(expanded)
        output.append(f"\n# ===== END ROOT INCLUDE: {inc} =====\n")

    content = "".join(output)

    cfg_dir = os.path.dirname(os.path.abspath(cfg_mk))
    fd, tmp_path = tempfile.mkstemp(prefix="cfg_", suffix=".mk.tmp", dir=cfg_dir)
    try:
        with os.fdopen(fd, "w", encoding="utf-8", newline="\n") as f:
            f.write(content)
        os.replace(tmp_path, cfg_mk)
    except Exception:
        if os.path.exists(tmp_path):
            os.remove(tmp_path)
        raise

# ============================================================
# Main entry
# ============================================================
if __name__ == "__main__":
    script_path = os.path.abspath(__file__)
    _parse_cmdline_args()

    cfg_ini = find_ini(os.path.dirname(script_path))
    if cfg_ini is None:
        print("ERROR: can not find cfg/cfg.ini upward!")
        sys.exit(1)

    cfg_mk = os.path.splitext(cfg_ini)[0] + ".mk"
    try:
        load_ini(cfg_ini)
        init_make_vars()
        write_makefile(cfg_mk)
    except Exception as e:
        print(f"ERROR: {e}")
        sys.exit(1)

    print(f"update_makefile: {cfg_mk}")