# harlequin-odbc-vertica

[![PyPI](https://img.shields.io/pypi/v/harlequin-odbc-vertica)](https://pypi.org/project/harlequin-odbc-vertica/)
[![CI](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml/badge.svg)](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml)

A [Harlequin](https://harlequin.sh) adapter for [Vertica](https://www.vertica.com/) via ODBC.

This adapter extends `harlequin-odbc` to fix Vertica-specific issues with catalog and column metadata retrieval.

## Problem

The standard `harlequin-odbc` adapter has two issues when used with Vertica:

1. **Empty Data Catalog**: Vertica's ODBC driver returns `None` for catalog names, causing all tables to be filtered out.
2. **Column listing error**: Vertica's ODBC driver does not support the `catalog` parameter in `SQLColumns`, resulting in `HYC00` errors.

## Solution

`harlequin-odbc-vertica` overrides two methods in the ODBC adapter:

- `_list_tables`: Resolves `SELECT current_database()` before streaming `SQLTables` metadata, then uses it when the catalog name is `None`. Vertica cannot execute another query on the same connection while that metadata result is active.
- `_list_columns_in_relation`: Omits the `catalog` parameter when calling `pyodbc.Cursor.columns()`.

## Installation

See [Installation in the README](../README.md#installation).

### 1. Install Harlequin, unixODBC, and the plug-in

See [1. Install Harlequin, unixODBC, and the plug-in in the README](../README.md#1-install-harlequin-unixodbc-and-the-plug-in).

### 2. Install and register the native Vertica driver

See [2. Install and register the native Vertica driver in the README](../README.md#2-install-and-register-the-native-vertica-driver).

### macOS with Homebrew unixODBC

See [macOS with Homebrew unixODBC in the README](../README.md#macos-with-homebrew-unixodbc).

## Usage

With a reachable Vertica server and valid credentials:

```sh
harlequin -a odbc-vertica 'DRIVER={Vertica};SERVER=your-server;PORT=5433;DATABASE=your-db;UID=user;PWD=your-password'
```

Real passwords in command-line arguments can appear in shell history and
process listings. For regular use, add a profile to a private Harlequin
config file (for example `~/.harlequin.toml`) instead:

```toml
[profiles.vertica]
adapter = "odbc-vertica"
conn_str = ["DRIVER={Vertica};SERVER=your-server;PORT=5433;DATABASE=your-db;UID=user;PWD=your-password"]
```

Replace the placeholders locally, restrict the file with
`chmod 600 ~/.harlequin.toml`, and launch with `harlequin -P vertica`.

## Troubleshooting

- **"Could not load an adapter named odbc-vertica"**: the plug-in is missing
  from the Python environment used by the `harlequin` executable. Check
  `harlequin --version` and reinstall into that environment as above.
- **`odbcinst -q -d` reports `SQLGetPrivateProfileString failed`**: inspect
  the `DRIVERS` path from `odbcinst -j`; no driver definitions may be
  available to this unixODBC installation. Install/register the native
  driver as described above.
- **"[unixODBC][Driver Manager] Can't open lib 'Vertica'"**: the native
  driver is missing, unregistered, or points to a library that cannot be
  loaded. Check `odbcinst -j`, `odbcinst -q -d`, the `Driver` path, and the
  library's architecture (`file /absolute/path/to/installed/library`).
- **`H000` / `50404` after registering the driver on macOS**: check
  [`VERTICAINI` and Homebrew unixODBC encoding](#macos-with-homebrew-unixodbc).
- **Connection/authentication error after the driver loads**: check the
  server, port, database, credentials, and network access; registering a
  driver does not establish a database connection.
- **Empty catalog or column metadata errors with `-a odbc`**: use
  `-a odbc-vertica`, which applies the Vertica-specific metadata fixes.
- **Catalog error `(20)` executing `SELECT current_database()`**: older
  adapter builds issue this query while iterating `SQLTables` on the same
  connection. Install a build containing the cursor-ordering fix into
  Harlequin's Python environment and restart Harlequin. This source resolves
  the database name before starting the table metadata result.

## License

MIT
