<div align="center">

<img src="./logo.png" width="140" alt="ErrLens logo">

# ErrLens

**Understand errors. Keep building.**

Understand Python errors directly in your terminal.

[![PyPI](https://img.shields.io/pypi/v/errlens-cli?style=flat-square&color=00b98b)](https://pypi.org/project/errlens-cli/)
![Python](https://img.shields.io/badge/Python-3.11%2B-00b98b?style=flat-square)
[![License](https://img.shields.io/badge/License-MIT-00b98b?style=flat-square)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-00b98b?style=flat-square)

[Русский](README.md) · [English](README.en.md)

</div>


<div align="center">
  <img src="./demo.gif" width="100%" alt="ErrLens terminal demonstration">
</div>

---

## About

ErrLens runs Python programs and adds an explanation of recognized errors and their possible causes to the original traceback. Analysis is rule-based and runs locally. No internet connection is needed after installation, and no API key or language model is required.

## Installation

Python 3.11 or newer is required. The test matrix covers CPython 3.11-3.13. ErrLens runs on Windows, Linux (including WSL) and macOS, subject to the limitations below.

```bash
python -m pip install errlens-cli
errlens --version
```

The PyPI package is named `errlens-cli`. Both the command and the importable module are named `errlens`.

## Quick start

```bash
errlens run python main.py
```

Try it without creating a script:

```bash
errlens run python -c "print(undefined_variable)"
```

ErrLens displays the original traceback and adds an explanation of the `NameError`. Successful commands and failures without recognized diagnostics do not produce an explanation.

```bash
errlens run --lang en -- python main.py
errlens run --no-explain -- python main.py
errlens --help
```

Russian is the default explanation language. Place ErrLens options before the executable. The `--` separator is optional.

## Supported errors

| Error | What to check |
| --- | --- |
| `ModuleNotFoundError`, `ImportError` | Imports and dependencies |
| `SyntaxError`, `IndentationError`, `TabError` | Syntax and indentation |
| `NameError` | Names and scope |
| `TypeError` | Types and arguments |
| `AttributeError` | Object attributes |
| `KeyError` | Dictionary keys |
| `FileNotFoundError`, `PermissionError` | Paths and permissions |

Other recognized exceptions receive a neutral notice. For exception chains, ErrLens explains the final exception and notes related exceptions. `ExceptionGroup` is summarized at its outer level. Incomplete diagnostics are marked explicitly.

ErrLens does not fix code or execute suggested commands. A pip suggestion is available only for the exact `requests` import when an absolute Python executable path is explicitly supplied. Check whether the package is actually needed in that environment before installing it.

## Execution modes

### Pipe (default)

Original stdout and stderr are forwarded separately as they arrive. Up to 1 MiB per stream is retained in memory for analysis. Explanations are written to stderr. Exact ordering between streams is not guaranteed.

Pipes affect `isatty()`, buffering and colors. Compatibility with interactive and full-screen programs is not guaranteed.

### PTY / ConPTY

```bash
errlens run --terminal-mode pty -- python script.py
```

Linux and macOS use POSIX PTY. Windows 10 1809+ and Windows 11 use ConPTY. Terminal input, Ctrl+C and window resizing are supported. stdout and stderr are merged, with up to 1 MiB of combined output retained for analysis. Terminal stdin and stdout are required. Windows also requires console handles and a native `.exe` or `.com` executable. No additional compiler or winpty is needed.

Use pipe mode for pipelines and redirection. Full screen emulation and job control are not guaranteed. Complex screen redraws can interfere with recognition. Transport failures never trigger a second run. Terminal settings are restored on ordinary exit, cancellation and transport errors; SIGKILL or a host crash may prevent restoration. ConPTY uses a Windows Job Object to clean up remaining descendants, while deliberately detached POSIX processes may survive cleanup.

## Shell integration

Once enabled, ordinary `python` commands run through ErrLens in pipe mode. Integration is opt-in, preserves existing profile settings and creates backups when modifying an existing profile. Unowned scripts, edited connection lines and existing `python` functions or aliases are not overwritten.

### PowerShell 7 (Windows)

```powershell
errlens shell install powershell
errlens shell status powershell
errlens shell uninstall powershell
```

Restart PowerShell after installation or removal. Integration uses the current user's all-hosts PowerShell 7 profile. Administrator access is not required and ExecutionPolicy is not changed. For a custom profile, use `--profile PATH` and load it manually.

To temporarily disable analysis:

```powershell
$env:ERRLENS_DISABLE='1'
Remove-Item Env:ERRLENS_DISABLE
```

The first command disables analysis; the second restores it. Use `Remove-Item Function:python` to remove the wrapper from the current session.

The wrapper respects the active virtual environment, but the ErrLens runtime is bound to the interpreter used during integration setup. Reinstall the integration when moving to another environment. The exit code is available through `$LASTEXITCODE`; `$?` may reflect function success rather than Python's status. PowerShell 7.0-7.2 retains legacy argument-passing limitations. Pipeline input is not forwarded, and binary output identity is not guaranteed.

### Bash and Zsh (Linux and macOS)

```bash
errlens shell install bash
errlens shell status bash
errlens shell uninstall bash

errlens shell install zsh
errlens shell status zsh
errlens shell uninstall zsh
```

The default profiles are `~/.bashrc` and `${ZDOTDIR:-$HOME}/.zshrc`. Use `--profile PATH` for a custom profile. Restart the shell or load the profile with `source`. Bash login shells must load `.bashrc` themselves if needed.

```bash
ERRLENS_DISABLE=1 python main.py
```

This bypasses analysis for one command. Use `unset -f python` to remove the wrapper from the current session. If ErrLens is missing from PATH, the native Python interpreter runs directly. Active virtual environments are respected. If starting Zsh from Bash causes prompt issues, start a clean Zsh session and activate the environment again.

All shell integrations wrap only `python`. Absolute interpreter paths, `pip`, `py` and `python3` bypass the wrapper.

## Limitations in 0.1.0

- Recognition targets standard CPython tracebacks. IPython, Jupyter and logger-prefixed tracebacks are not supported.
- Diagnostics from stdout are used only for failed Python commands. REPL exceptions followed by a successful exit do not produce explanations.
- Original output is not sanitized. Control characters in explanations are escaped or rendered literally. Redirected explanations contain no ANSI styling.
- Explanation fields are limited to 2,048 characters and related exception messages to 256 characters. These limits do not shorten the original traceback.
- Normal child exit codes are preserved. POSIX signal termination returns `128 + signal`; user interruption returns 130. Runner errors use 125 (internal failure), 126 (permission denied), 127 (executable not found) and 141 (broken pipe).
- Pipe mode does not guarantee cleanup of an entire Windows process tree. Pipes held open by descendants after the main process exits have a one-second drain timeout.
- Arguments are passed without `shell=True`. Pipelines and shell builtins are handled by the invoking shell; Windows may launch `.bat` and `.cmd` files through a command interpreter.
- ErrLens does not save output logs to disk, collect telemetry or send data to external services.
- The 0.1.0 release commit was not tested on macOS. Earlier macOS tests passed on other commits; a separate manual macOS workflow is currently available. Python versions beyond 3.11-3.13 have not been qualified.

## Development

```bash
git clone https://github.com/Avendot/errlens-cli.git
cd errlens-cli
python -m venv .venv
```

Activate the virtual environment, then run:

```bash
python -m pip install -e ".[dev]"
python -m pytest
python -m mypy
python -m pip check
python -m build
```

The source distribution and wheel are created in `dist/`.

## Documentation

- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [Manual acceptance record](docs/manual-acceptance.md)
- [Windows ConPTY notes](docs/windows-conpty.md)
- [Release guide](docs/releasing.md)

## Roadmap

Improved terminal compatibility, VS Code integration, analyzers for additional languages and optional AI providers. These features are not included in the current release.

## License

[MIT](LICENSE)
