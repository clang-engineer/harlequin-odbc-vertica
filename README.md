# harlequin-odbc-vertica

[![PyPI](https://img.shields.io/pypi/v/harlequin-odbc-vertica)](https://pypi.org/project/harlequin-odbc-vertica/)
[![CI](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml/badge.svg)](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml)

**Connect Harlequin to Vertica with working table and column metadata.**

Extends harlequin-odbc to resolve missing catalog names and avoid unsupported SQLColumns catalog parameters.

## Install

```sh
uv tool install harlequin --with harlequin-odbc-vertica
```

Also install unixODBC and the native Vertica ODBC driver. The Python package does not include either. See the [driver setup guide](docs/manual.md#installation), including macOS architecture and encoding requirements.

## Quick start

Create a private Harlequin profile:

```toml
[profiles.vertica]
adapter = "odbc-vertica"
conn_str = ["DRIVER={Vertica};SERVER=your-server;PORT=5433;DATABASE=your-db;UID=user;PWD=your-password"]
```

Restrict access to the profile file and run:

```sh
harlequin -P vertica
```

[Full manual](docs/manual.md) — driver registration, Homebrew installation, connection setup, and troubleshooting.

MIT.
