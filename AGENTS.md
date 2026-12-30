# carreralib

Python interface to Carrera® DIGITAL 124/132 slotcar systems, connected via serial
(cable) or Bluetooth LE (Carrera AppConnect®). Python ≥ 3.10, depends on `pyserial` and
`bleak`, `src/` layout, inline type stubs (`*.pyi`, `py.typed`). Single maintainer;
`master` is the release branch, `develop` prepares the next release, rebased onto
`master`. Reviews: `.github/copilot-instructions.md`.

`ControlUnit` (`cu.py`) is the main public API, on top of the wire `protocol` (packing,
unpacking, checksums) and an abstract `connection`, whose backends `serial.py` and
`ble.py` are internal and undocumented. `python -m carreralib` (`__main__.py`) runs a
curses-based demo race management system, `python -m carreralib.fw` the firmware CLI.

## Commands

Run everything through `tox`, never bare `pytest`, `ruff` or `pyright`:

```bash
tox -p auto                                        # all environments, as CI does
tox -e py -- tests/test_protocol.py -k chksum      # tests; posargs go to pytest
tox -e pyright,ruff,ruff-format,docs,doctest       # stubs, lint, format, docs
```

`tox` installs the built package into its own environments, so coverage reports paths
below `.tox/py/`, not `src/`; creating one and building the docs (intersphinx) need
network access. Run one-off scripts with `PYTHONPATH=src .tox/py/bin/python`.

CI (GitHub Actions, every push) runs CPython 3.10–3.15, free-threaded 3.13t–3.15t and
PyPy 3.10 and 3.11; without `gh`, list runs via
`api.github.com/repos/tkem/carreralib/actions/runs` and read job logs, which need a
login there, with the GitHub MCP `get_job_logs`. The tests cover little beyond
`protocol.py`, so a green run proves little: probe changes with fakes, too.

## Code Style

- No annotations in `.py` files; types live in the `.pyi` stubs, which only the public
  modules (`__init__`, `cu`, `connection`, `protocol`) have: update them together with
  the code, and keep `__all__` in sync.
- pyright must report 0 errors. Its two warnings and three notes on `__main__.py` are
  known (twice as many while a stale `build/` directory exists); do not add new ones.
- Response types (`ControlUnit.Status`, `ControlUnit.Timer`) are `namedtuple` subclasses
  with `__slots__ = ()`; their fields are documented as tables in the docstring.
- Docs (`docs/index.rst`, reST docstrings pulled in by autodoc): wrap prose at column
  70, two spaces after a sentence, single backticks for parameters. Keep the example
  session in `README.rst` and `docs/index.rst` in sync; it needs a Control Unit, so it
  is a `code-block` that `tox -e doctest` does not run.

## Architecture Constraints

- `connection.open()` and `scan()` import the backends lazily, and `ble.py` imports
  `bleak` only where it is used: `import carreralib` must load neither library.
- `open()` picks BLE for MAC addresses (six `:` parts) and UUIDs (five `-` parts, as on
  macOS); everything else is a pyserial port or URL.
- Backends hide the framing: `send()` and `recv()` take and return a message without the
  serial `"`, `$` and `#` delimiters. BLE notifications ending in `$` lack the command
  letter, which `BLEConnection.recv()` restores from the length.
- `Connection.__del__` calls `close()`, also on a half-built object and at interpreter
  exit: `close()` must cope with both, and must not block there.
- `ControlUnit.request()` skips messages until one starts with the command letter sent.
- Controller addresses are zero-based in the API, but one-based in the timer messages:
  `poll()` subtracts one.
- Recent firmware adds two unknown bytes to `?:` status messages; `poll()` must parse
  both forms.
- In `protocol` formats, the count of `C` is an *offset* from which the checksum is
  calculated, not a repeat count.
- `max_fwu_block_size` selects the firmware update format: `None` (serial) sends each
  line as one `E` message, a number (BLE) splits it into `F` blocks followed by an `E`.
- `BleakThread` runs its own event loop; other threads reach it only through its queues
  and `run_coroutine_threadsafe()`.

## Testing

- New behavior needs tests in `tests/`, user-visible features docs in `docs/index.rst`.
  Tests are `unittest.TestCase` classes, not bare pytest functions.
- Test without hardware: pass `ControlUnit` a fake `connection.Connection` subclass with
  scripted `recv()` results and recorded `send()` calls. It must be a subclass, as
  anything else is taken for a device name. For the backends, stub `serial_for_url()`
  in `carreralib.serial`, and put a fake `bleak` module into `sys.modules`.
- `__main__.py` parses its arguments on import, so tests cannot import it.
- Do not rely on reference counting, e.g. on when `__del__` runs: CI includes PyPy and
  free-threaded builds. Scratch files: `.cache/tmp/`; delete after.

## Boundaries

- Never run `python -m carreralib.fw` with a firmware file, or call `fwu_start()` or
  `fwu_write()` on a real device: a failed update may wreck the hardware.
- Do not connect to or scan for real devices unless asked; `python -m carreralib`
  without a device scans. State clearly that changes to `serial.py` and `ble.py` were
  not tested on hardware.
- Never add firmware files to the repository; they belong to Carrera Toys GmbH.
- This is not an official Carrera® product: do not imply otherwise in docs or comments.
- Never edit `CHANGELOG.rst` or bump `__version__` unless the maintainer asks.

## Git

- PRs that address an issue reference it, initially in separate commits to reproduce it
  (may be squash-merged later): `Fix`/`Tests for`/`Docs for #123: ...`.
- Run `tox -p auto` before pushing. Never change this file or the `.github/copilot-*`
  files in a code PR; they get a PR of their own. Keep this file under 100 lines.
