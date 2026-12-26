# Code Review — carreralib 2.0.0

**Date:** 2026-12-26, `__version__` 2.0.0, changelog dated 2026-08-27
**Reviewed:** `develop` at `117d064` "Add AGENTS.md, update Copilot instructions and
review.", plus this review commit; `src/` and `tests/` are unchanged since the `v2.0.0`
tag, so all code findings apply to the release, too. Open issues and PRs were not
reviewed.

**CI status:** `tox -p auto` passes on CPython 3.13.18 (3 tests, pyright 0 errors); no
other interpreter run here. Actions is green for the reviewed code (3.10–3.15,
3.13t–3.15t, PyPy 3.10 and 3.11).
**Coverage:** 25% with branches: `protocol.py` 75%, `connection.py` 46%, `cu.py` 33%,
`serial.py`, `ble.py`, `fw.py` and `__main__.py` 0%.

Nothing was tested on hardware: `cu.py` was probed with a fake `Connection`, the backends
with a stubbed `serial_for_url()`, `BleakClient` or `BleakThread`, and the demo RMS
with a mock `ControlUnit`.

## Code — Potential Issues

| # | Priority | Location | Finding |
|---|----------|----------|---------|
| 1 | High | `ble.py` `BLEConnection.__init__` | If connecting fails, `BleakThread` dies with the exception before setting its connected event, but `__init__` waits for that event without a timeout: `ControlUnit(address)` hangs forever, whatever `timeout` is given. Passing the timeout to `start()` is not enough, as the thread then stays alive after a slow connect, and `stop()` fails if the loop is not set yet. |
| 2 | High | `connection.py:44` `open` | Any name with four dashes is taken for a Bluetooth UUID, including common Linux paths like `/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A50285BI-if00-port0`, which then run into Code #1. Match the hexadecimal MAC and UUID patterns instead. |
| 3 | High | `__main__.py:120` `RMS.run` | `"Unknown data from CU: " + data` runs when `poll()` returns `None`, i.e. after an empty message, and raises `TypeError`, which ends the demo RMS. Use `warning("Unknown data from CU: %r", data)`. |
| 4 | Medium | `__main__.py:135` `RMS.handle_timer` | Ignores `timer.sector`, so Check Lane events (sector 2 and 3) count as laps: one 9 s lap with two Check Lanes is shown as three laps, best lap 3 s. Only sector 1 should count. |
| 5 | Medium | `ble.py` `BleakThread` | An exception while writing, e.g. after a disconnect, ends the thread unnoticed. `send()` then drops all further data without an error or log message, and `recv()` only ever reports a timeout. |
| 6 | Medium | `protocol.py` `unpack` | A truncated message raises a bare `IndexError`, also from `ControlUnit.poll()`, instead of a protocol exception. |
| 7 | Medium | `protocol.py:8` `ChecksumError` | Derives from `Exception`, not from `ProtocolError`, "the base class of all protocol exceptions", which is never raised: `except ProtocolError` catches nothing. Fix the stub as well. |
| 8 | Low | `cu.py` `ControlUnit.request` | Skips unexpected messages without a limit, so a steady stream of them blocks forever. An empty message ends the loop, and `poll()` and `version()` then return `None` (both marked `TODO: raise`). |
| 9 | Low | `protocol.py` `pack` / `unpack` | Mismatched input goes unnoticed or fails oddly: too few arguments raise `StopIteration`, extra arguments and trailing bytes are ignored (both marked `TODO`), and `s` cuts off values that are too long. |
| 10 | Low | `connection.py:20` `Connection.__del__` | Calls `close()` even if `__init__` failed: when a serial port cannot be opened, Python also prints an ignored `AttributeError` for the missing `__serial`. |

## Type Stubs

| # | Priority | Finding |
|---|----------|---------|
| 1 | Info | `Connection.recv()` is declared to return `bytes`, but `BLEConnection.recv()` returns the `bytearray` from `bleak` for messages not ending in `$`, and so does `ControlUnit.request()`. |

## Tests — Gaps

Of 15 deliberate errors in `cu.py`, `connection.py`, `protocol.py`, `serial.py` and
`ble.py`, each run with the whole suite, the tests caught one.

| # | Priority | Finding |
|---|----------|---------|
| 1 | High | `ControlUnit` has no tests. A fake `Connection` with scripted `recv()` results and recorded `send()` calls, shared by all test modules, is enough for `poll()`: both `?:` status forms, the zero-based timer address, and empty, truncated and corrupted messages. |
| 2 | Medium | The `ControlUnit` commands are untested: exact bytes sent by `setword()` and the methods built on it (including the `setlap()` nibbles), `press()`, `ignore()` and `reset()`, and their range checks. |
| 3 | Medium | `fwu_write()` is untested, although an error there may damage hardware: one `E` message without `max_fwu_block_size`, else `F` blocks followed by an `E`. |
| 4 | Medium | No test covers an error in `protocol.py`: `ChecksumError` can be removed unnoticed, as can the range checks in `pack()` and the argument checks in `chksum()`. |
| 5 | Medium | `pack()` is not tested for `I`, `s` and `x`, and `unpack()` only with values that leave the top nibble of `I` zero. Round trips would cover both directions. |
| 6 | Medium | The choice of backend in `connection.open()` is untested: MAC address and UUID for BLE, port names, `/dev/serial/by-id/` paths (Code #2) and URLs for serial. |
| 7 | Medium | The message framing in both backends is untested: delimiters, `maxlength` and timeouts in `SerialConnection`, and the command letter `BLEConnection.recv()` restores from the length. |
| 8 | Low | `__main__.py` parses its arguments on import, so `RMS`, `formattime()` and `posgetter()` cannot be tested. A `main()` function would allow tests for Code #3 and #4. |
| 9 | Low | The table-driven tests in `test_protocol.py` do not use `subTest()`, so the first failure hides the remaining rows. |

## Docs (docstrings and `docs/index.rst`)

| # | Priority | Finding |
|---|----------|---------|
| 1 | Medium | The `ControlUnit.Status` docstring calls `pit` an "8-bit pit lane bit mask" and `fuel` an "Eight-item list"; both are tuples, `pit` of eight `bool` values, as the stub and the examples show. |
| 2 | Low | `docs/index.rst` introduces serial connections only and says `device` "should name a serial port"; `README.rst` and the demo section also cover Bluetooth LE addresses. |
| 3 | Low | The `poll()` docstring does not mention that the method may return `None`, which the stub declares. |
| 4 | Info | `ControlUnit.close()` also closes a `Connection` passed in by the caller, which is not documented. |
| 5 | Info | Typos in docstrings: "fule mode" and "milleseconds" (`cu.py`), "data rom an object" and "too small a message" (`connection.py`). |

## Changelog

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | There is no section for the next release yet; "Add support for Python 3.15." is user-visible and needs an entry. |
