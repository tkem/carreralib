# Code Review — carreralib 2.0.0

**Date:** 2026-12-26, `__version__` 2.0.0, changelog dated 2026-08-27
**Reviewed:** `develop` at `117d064` "Add AGENTS.md, update Copilot instructions and
review.", plus this review commit; `src/` and `tests/` are unchanged since the `v2.0.0`
tag, so all code findings apply to the release, too. Open issues and PRs were not
reviewed.

**CI status:** `tox -p auto` passes on CPython 3.13.18 (3 tests, pyright 0 errors); no
other interpreter run here. Actions is green for the same code, before this review
commit (3.10–3.15, 3.13t–3.15t, PyPy 3.10 and 3.11).
**Coverage:** 25% with branches: `protocol.py` 75%, `connection.py` 46%, `cu.py` 33%,
`serial.py`, `ble.py`, `fw.py` and `__main__.py` 0%.

Nothing was tested on hardware: `cu.py` was probed with a fake `Connection`, the backends
with a stubbed `serial_for_url()` or `BleakClient`, and the demo RMS with a fake
`ControlUnit`, also in a pseudo-terminal.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | High | `ble.py` `BLEConnection.__init__` | If connecting fails, `BleakThread` dies with the exception before setting its connected event, but `__init__` waits for that event without a timeout: `ControlUnit(address)` hangs forever, whatever `timeout` is given. Passing the timeout to `start()` is not enough, as the thread then stays alive after a slow connect, and `stop()` fails if the loop is not set yet. |
| 2 | High | `connection.py:44` `open` | Any name with four dashes is taken for a Bluetooth UUID, including common Linux paths like `/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A50285BI-if00-port0`, which then run into Code #1. Match the hexadecimal MAC and UUID patterns instead. |
| 3 | High | `__main__.py:120` `RMS.run` | `"Unknown data from CU: " + data` runs when `poll()` returns `None`, i.e. after an empty message, and raises `TypeError`, which ends the demo RMS. Use `warning("Unknown data from CU: %r", data)`. |
| 4 | Medium | `ble.py:19` `BleakThread` | The thread is not a daemon: a program that ends without `close()`, like the example session in the docs with a Bluetooth address, never exits, as Python waits for the thread before `Connection.__del__` could stop it. `super().__init__(daemon=True)` fixes it. |
| 5 | Medium | `__main__.py:135` `RMS.handle_timer` | Ignores `timer.sector`, so Check Lane events (sector 2 and 3) count as laps: one 9 s lap with two Check Lanes is shown as three laps, best lap 3 s. Only sector 1 should count. |
| 6 | Medium | `ble.py` `BleakThread` | An exception while writing, e.g. after a disconnect, ends the thread unnoticed. `send()` then drops all further data without an error or log message, and `recv()` only ever reports a timeout. A write that blocks makes `close()` block, too. |
| 7 | Medium | `protocol.py` `unpack` | A truncated message raises a bare `IndexError` or, from the checksum, `ValueError`, also from `ControlUnit.poll()` and `version()`. A short `?:` status with a wrong checksum raises `ValueError`, too, as `poll()` then tries the long form. |
| 8 | Medium | `protocol.py:8` `ChecksumError` | Derives from `Exception`, not from `ProtocolError`, "the base class of all protocol exceptions", which is never raised: `except ProtocolError` catches nothing. Fix the stub as well. |
| 9 | Low | `serial.py:10` `SerialConnection.close` | Regression in 2.0.0: "Modernize code base" removed the 0.9.2 fix (`__serial = None` and its check), so a port that cannot be opened again adds an ignored `AttributeError` from `Connection.__del__` to the real error. Restoring both lines fixes it. |
| 10 | Low | `cu.py` `ControlUnit.request` | Skips unexpected messages without a limit, and keeps nothing in step after a timeout: the late reply answers the next request with the same command, and all later ones stay one behind. An empty message makes `poll()` and `version()` return `None` (both marked `TODO: raise`). |

## Type Stubs

| # | Priority | Finding |
|---|----------|---------|
| 1 | High | In `cu.pyi`, the `Status` constants (`FUEL_MODE: int` etc.) are annotated in a `NamedTuple` body, which makes them fields: pyright sees nine, and reports an error for `ControlUnit.Status(fuel, start, mode, pit, display)` and for unpacking five values. `ClassVar[int]` and `Final` are rejected by pyright there; `FUEL_MODE = 1` works, but fails `ruff check`. |
| 2 | Low | `Connection.send()`, `protocol.unpack()` and `chksum()` declare `bytes`, so pyright rejects the `bytearray` and `memoryview` arguments the code accepts; the `send()` docstring asks for "an object supporting the buffer interface". |
| 3 | Info | `Connection.recv()` is declared to return `bytes`, but `BLEConnection.recv()` returns the `bytearray` from `bleak` for messages not ending in `$`, and so does `ControlUnit.request()`. |

## Tests — Gaps

Of 36 deliberate errors in `cu.py`, `connection.py`, `protocol.py`, `serial.py` and
`ble.py`, each run with the whole suite, the tests caught three, all in `chksum()` and
`unpack()`.

| # | Priority | Finding |
|---|----------|---------|
| 1 | High | `ControlUnit` has no tests. A fake `Connection` with scripted `recv()` results and recorded `send()` calls, shared by all test modules, is enough for `poll()`: both `?:` status forms, the pit mask, the zero-based timer address, and empty, truncated and corrupted messages. |
| 2 | Medium | The `ControlUnit` commands are untested: exact bytes sent by `setword()` and the methods built on it (including the `setlap()` nibbles), `press()`, `ignore()` and `reset()`, and their range checks. |
| 3 | Medium | `fwu_write()` is untested, although an error there may damage hardware: one `E` message without `max_fwu_block_size`, else `F` blocks with their length followed by an `E`. |
| 4 | Medium | No test covers an error in `protocol.py`: `ChecksumError` can be removed unnoticed, as can the range and format checks in `pack()` and `unpack()` and the argument checks in `chksum()`. |
| 5 | Medium | `pack()` is not tested for `I`, `s` and `x`, `unpack()` only with values that leave the top nibble of `I` zero, and neither with an explicit `C` offset. Round trips would cover both directions. |
| 6 | Medium | The choice of backend in `connection.open()` is untested: MAC address and UUID for BLE, port names, `/dev/serial/by-id/` paths (Code #2) and URLs for serial. |
| 7 | Medium | The message framing in both backends is untested: delimiters, baud rate, `maxlength` and timeouts in `SerialConnection`, and the command letter `BLEConnection.recv()` restores from the length. |
| 8 | Medium | The 0.9.2 fix had no test, so its loss went unnoticed (Code #9). A test must not rely on when `__del__` runs; call `close()` on a connection that failed to open. |
| 9 | Low | `__main__.py` parses its arguments on import, so `RMS`, `formattime()` and `posgetter()` cannot be tested. A `main()` function would allow tests for Code #3 and #5. |
| 10 | Low | The table-driven tests in `test_protocol.py` do not use `subTest()`, so the first failure hides the remaining rows. |

## Docs (docstrings and `docs/index.rst`)

| # | Priority | Finding |
|---|----------|---------|
| 1 | Medium | The `ControlUnit.Status` docstring calls `pit` an "8-bit pit lane bit mask" and `fuel` an "Eight-item list"; both are tuples, `pit` of eight `bool` values, as the stub and the examples show. |
| 2 | Medium | Public names are missing from the docs: `ControlUnit.setword()` has no docstring, so autodoc skips it, and `ProtocolError` and `ChecksumError` are not listed, although `poll()` raises the latter. |
| 3 | Low | `docs/index.rst` introduces serial connections only and says `device` "should name a serial port"; the Connection Module section still suggests writing "a Bluetooth implementation". `README.rst` and the demo section cover Bluetooth LE. |
| 4 | Low | The `poll()` docstring does not mention that the method may return `None`, which the stub declares. |
| 5 | Low | The `timeout` argument is undocumented, and its default differs: `None` for serial ports, which blocks forever, `1.0` for Bluetooth LE, where it does not apply to connecting. |
| 6 | Info | `ControlUnit.close()` also closes a `Connection` passed in by the caller, which is not documented. |
| 7 | Info | Typos in docstrings: "fule mode" and "milleseconds" (`cu.py`), "data rom an object" and "too small a message" (`connection.py`). |

## Changelog

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | There is no section for the next release yet; "Add support for Python 3.15." is user-visible and needs an entry. |
