# harlequin-odbc-vertica

[![PyPI](https://img.shields.io/pypi/v/harlequin-odbc-vertica)](https://pypi.org/project/harlequin-odbc-vertica/)
[![CI](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml/badge.svg)](https://github.com/clang-engineer/harlequin-odbc-vertica/actions/workflows/ci.yml)

**Connect Harlequin to Vertica with working table and column metadata.**

Extends harlequin-odbc to resolve missing catalog names and avoid unsupported SQLColumns catalog parameters.

## Requirements

- Python 3.10+
- Harlequin 1.25 or newer, below 3.0
- harlequin-odbc 0.4.0+ (installed as a dependency)
- A compatible native Vertica ODBC driver and driver manager

## Installation

Three separate components are required:

1. **Harlequin and this Python plug-in**: `odbc-vertica` is the Harlequin
   adapter name. Installing the plug-in also installs its `harlequin-odbc` and
   `pyodbc` dependencies; it does **not** install a Vertica database driver.
2. **An ODBC driver manager**: unixODBC locates and loads registered native
   drivers. `odbcinst` is its configuration/query utility, not a driver.
3. **The native Vertica ODBC driver**: a separate library supplied by Vertica.
   It must be loadable by the driver manager and registered under the name
   `Vertica`, which matches `DRIVER={Vertica}` in the connection string.

### 1. Install Harlequin, unixODBC, and the plug-in

On macOS with Homebrew:

```sh
brew install harlequin unixodbc
```

On Debian/Ubuntu, install the driver manager with `sudo apt install unixodbc`;
install Harlequin using its [installation instructions](https://harlequin.sh/docs/getting-started).
Neither package manager command above installs the **native Vertica driver**.

Install this plug-in **in the same Python environment as Harlequin**. For a
virtual environment containing Harlequin:

```sh
python -m pip install harlequin-odbc-vertica
```

For a Homebrew-installed Harlequin, `pip` on your shell's `PATH` may point to
a different Python. Use the interpreter from Harlequin's entry-point script:

```sh
HARLEQUIN_PYTHON="$(head -n 1 "$(command -v harlequin)" | sed 's/^#!//')"
"$HARLEQUIN_PYTHON" -m pip install harlequin-odbc-vertica
```

If installing Harlequin as a `uv` tool instead:

```sh
uv tool install harlequin --with harlequin-odbc-vertica
```

After a Homebrew upgrade replaces Harlequin's environment, reinstall the
plug-in into the new environment. `harlequin --version` should list
`odbc-vertica` under installed adapters.

### 2. Install and register the native Vertica driver

Obtain the ODBC driver for your operating system from the
[Vertica client-driver installation documentation](https://docs.vertica.com/26.3.x/en/connecting-to/client-libraries/client-drivers/install-config/odbc/installing-odbc/).
Follow the vendor's installer instructions. On macOS, ensure the driver
library supports the architecture of the Python process running Harlequin:
an x86_64-only library cannot be loaded into an arm64 process.

```sh
odbcinst -j       # locations used by this unixODBC installation
odbcinst -q -d    # registered driver names; look for Vertica
```

If the vendor installer did not register `Vertica` with **this** unixODBC
installation, add an entry to the `odbcinst.ini` shown as `DRIVERS` by
`odbcinst -j`. Use the actual absolute path to the installed library (often
`.dylib` on macOS or `.so` on Linux), not the example below:

```ini
[Vertica]
Description = Vertica ODBC driver
Driver = /absolute/path/to/installed/vertica-odbc-library
FileUsage = 1
```

The `[Vertica]` section is the name referenced by `DRIVER={Vertica}`; the
`Driver` value is a filesystem path, **not** `harlequin-odbc-vertica`. A DSN
in `odbc.ini` is not required when passing a full connection string. After
registration, rerun `odbcinst -q -d` and check that the library path exists.
Listing a driver confirms its registration, not that it can load or connect.

### macOS with Homebrew unixODBC

The macOS Vertica `.pkg` may register its driver in `/etc/odbcinst.ini`,
while Homebrew unixODBC reads `/opt/homebrew/etc/odbcinst.ini` on Apple
Silicon. If `odbcinst -j` points there and `odbcinst -q -d` does not show
`[Vertica]`, register the installed
`/Library/Vertica/ODBC/lib/libverticaodbc.dylib` in Homebrew's
`odbcinst.ini` using the `[Vertica]` section above.

Registration alone may still leave `SQLDriverConnect` failing with
`('H000', '[H000] [ (50404) (SQLDriverConnect)')`: the vendor's default
`vertica.ini` uses iODBC (`UTF-32`), whereas Homebrew `pyodbc` uses
unixODBC. Run `mkdir -p ~/.config/vertica` and create
`~/.config/vertica/vertica.ini` with:

```ini
[Driver]
ErrorMessagesPath=/Library/Vertica/ODBC/messages/
ODBCInstLib=/opt/homebrew/lib/libodbcinst.2.dylib
DriverManagerEncoding=UTF-16
```

Launch Harlequin with the example profile below and the new file:

```sh
export VERTICAINI="$HOME/.config/vertica/vertica.ini"
harlequin -P vertica
```

This avoids editing the root-owned vendor file. Check that the configured
path exists. On other architectures or Homebrew prefixes, use the actual
path to the installed unixODBC library. Check the
fix by launching Harlequin with a valid profile: a listed driver or a
successful `isql` test alone does not prove Python's Unicode ODBC path
works.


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
