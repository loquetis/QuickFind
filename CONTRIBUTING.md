# Contributing to QuickFind

Thanks for helping improve QuickFind. Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Report bugs and suggest features

Use [GitHub Issues](https://github.com/loquetis/QuickFind/issues):

- **Bugs:** open a bug report with the QuickFind version, OS/platform, steps to reproduce, expected vs actual behavior, and logs or screenshots if you have them. The log file is `%APPDATA%\QuickFind\quickfind.log` (or under `QUICKFIND_DATA` if you set that).
- **Features:** open a feature request describing the problem and the change you want.

Do not open a public issue for a security problem. Follow [SECURITY.md](SECURITY.md) instead.

## Development workflow

1. Fork [loquetis/QuickFind](https://github.com/loquetis/QuickFind) and clone your fork.
2. Create a branch from `main` for your change.
3. Make the change and run the tests below.
4. Push the branch to your fork and open a pull request against `main`. Fill in the pull request template.

## Run from source

QuickFind is a Windows app (Python localhost server plus a web UI). From the repository root:

```text
python launcher.py
```

Useful options and environment variables:

- `--port N` or `QUICKFIND_PORT` — listen port (default `8771`)
- `--no-window` — start the server without opening the Edge app window
- `QUICKFIND_DATA` — index and settings folder (default `%APPDATA%\QuickFind`)
- `QUICKFIND_ROOTS` — roots to index (used by tests)

No extra packages are required to run from source. The runtime uses the Python standard library only.

## Tests

From the repository root:

```text
python tests/test_engine.py
python tests/test_server.py
python tests/test_should_exit.py
python tests/test_single_instance.py
python tests/uitest.py
```

`tests/uitest.py` needs Playwright (`pip install playwright`) and Google Chrome.

On Windows, also run:

```text
python tests\test_windows.py
```

## Build

Install PyInstaller (`pip install pyinstaller`), then from the repository root:

```text
pyinstaller --noconfirm --clean QuickFind.spec
```

On Windows you can also run `.\build.ps1`, which builds `dist\QuickFind.exe` with PyInstaller.

## Coding style

- Keep the runtime standard-library only; do not add packages required to run the app.
- Match the existing compact Python style in the surrounding files.
- Keep the localhost security model: bind to `127.0.0.1`, require the per-launch token on change requests, keep the strict CSP, and open or reveal items by index id only.
- In the web UI, build the DOM as text. Do not use `innerHTML`, `eval`, or inline scripts or styles.
