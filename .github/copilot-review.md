# Code Review — carreralib 2.0.0

**Date:** 2026-12-30, `__version__` 2.0.0, changelog dated 2026-08-27
**Reviewed:** `develop` at `117d064` "Add AGENTS.md, update Copilot instructions and
review.", plus the review commits; `src/` and `tests/` are unchanged since the `v2.0.0`
tag, so all code findings apply to the release, too.

**Issues and PRs:** none is open at `tkem/carreralib`. Of the closed issues, #2 led to
Docs #8, and the fixes for #15 and #18 hold: 2.0.0 creates the `asyncio.Queue` outside
the loop again, which works on 3.10 and 3.14. In the fork `tkem-ai/carreralib`, PR #2
(`claude/fix-high-findings`) fixes Code #1 to #3 and Stubs #1: on that branch their
probes no longer reproduce, and with each fix reverted its tests (58, coverage 80%)
or pyright fail. Fork PRs #3 and #4 were not reviewed.

**CI status:** `tox -p auto` passes on CPython 3.14.4 (3 tests, pyright 0 errors); the
Bluetooth probes also ran on 3.10.20, nothing else on any other interpreter. Actions is
green for the base commit, and in the fork for the review commits (3.10–3.15,
3.13t–3.15t, PyPy 3.10 and 3.11).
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
| 3 | High | `__main__.py:120` `RMS.run` | `"Unknown data from CU: " + data` runs when `poll()` returns `None`, i.e. after an empty message, and raises `TypeError`, which ends the demo RMS; `RMS.reset()` polls forever while it gets `None`. Use `warning("Unknown data from CU: %r", data)`. |
| 4 | Medium | `ble.py:19` `BleakThread` | The thread is not a daemon: a program that ends without `close()`, like the example session in the docs with a Bluetooth address, never exits, as Python waits for the thread before `Connection.__del__` could stop it. A daemon thread alone is no fix, since `close()` then runs from `__del__` at exit and waits forever for the stopped thread; closing from an `atexit` handler as well ended every kind of exit tried cleanly (3.10 and 3.14). |
| 5 | Medium | `__main__.py:135` `RMS.handle_timer` | Ignores `timer.sector`, so Check Lane events (sector 2 and 3) count as laps: one 9 s lap with two Check Lanes is shown as three laps, best lap 3 s. Only sector 1 should count. |
| 6 | Medium | `ble.py` `BleakThread` | An exception while writing, e.g. after a disconnect, ends the thread unnoticed. `send()` then drops all further data without an error or log message, and `recv()` only ever reports a timeout. A write that blocks makes `close()` block, too. |
| 7 | Medium | `protocol.py` `unpack` | A truncated message raises a bare `IndexError` or, from the checksum, `ValueError`, also from `ControlUnit.poll()` and `version()`. A short `?:` status with a wrong checksum raises `ValueError`, too, as `poll()` then tries the long form. |
| 8 | Medium | `protocol.py:8` `ChecksumError` | Derives from `Exception`, not from `ProtocolError`, "the base class of all protocol exceptions", which is never raised: `except ProtocolError` catches nothing. Fix the stub as well. |
| 9 | Low | `serial.py:10` `SerialConnection.close` | Regression in 2.0.0: "Modernize code base" removed the 0.9.2 fix (`__serial = None` and its check), so a port that cannot be opened again adds an ignored `AttributeError` from `Connection.__del__` to the real error. Restoring both lines fixes it. |
| 10 | Low | `cu.py` `ControlUnit.request` | Skips unexpected messages without a limit, and keeps nothing in step after a timeout: the late reply answers the next request with the same command, and all later ones stay one behind. An empty message makes `poll()` and `version()` return `None` (both marked `TODO: raise`). |
| 11 | Low | `protocol.py` `pack` / `unpack` | Input is not checked against the format (both marked `TODO`): too few arguments raise a bare `StopIteration`, and surplus arguments and trailing bytes are ignored. `unpack()` takes any character for a nibble, so `poll()` returns a `Status` for garbage with a matching checksum. |
| 12 | Low | `connection.py:1, 9` `ConnectionError`, `TimeoutError` | Both shadow builtins they do not derive from, so `except TimeoutError` in user code misses a `connection.TimeoutError`. `ConnectionError` itself is never raised: a port that cannot be opened raises pyserial's `SerialException`. |
| 13 | Low | `__main__.py:193` `RMS.update` | Drawing more cars than the terminal has lines raises `curses.error`, which ends the demo RMS: in a pseudo-terminal, eight cars failed with five lines and worked with nine. |
| 14 | Low | `ble.py:77` `BleakThread.main` | The stop request is told by identity with `STOP_DATA = b""`, and CPython has a single empty `bytes` object: `BLEConnection.send(b"")` ends the thread without an error, with the effects of Code #6. |
| 15 | Info | `serial.py:21` `SerialConnection.recv` | After `BufferTooShort`, the byte over the limit is lost and the rest of the message stays in the port's buffer, so the next `recv()` returns it, often empty, as a message of its own. `ControlUnit` passes no `maxlength` unless its caller does. |
| 16 | Info | `ble.py:68` `notify` | Catches `asyncio.QueueFull`, but the input queue is an unbounded `queue.Queue`, which would raise `queue.Full` if it had a limit: the handler is dead code. |
| 17 | Info | `ble.py:64` `notify` | `data: bytearray` is the only annotation in a `.py` file, against the rule in `AGENTS.md`. |

## Type Stubs

| # | Priority | Finding |
|---|----------|---------|
| 1 | High | In `cu.pyi`, the `Status` constants (`FUEL_MODE: int` etc.) are annotated in a `NamedTuple` body, which makes them fields: pyright sees nine, and reports an error for `ControlUnit.Status(fuel, start, mode, pit, display)` and for unpacking five values. `ClassVar[int]` and `Final` are rejected by pyright there; moving the fields to a private `NamedTuple` base class works, and passes `ruff check`. |
| 2 | Low | `Connection.send()`, `protocol.unpack()` and `chksum()` declare `bytes`, so pyright rejects the `bytearray` and `memoryview` arguments the code accepts; the `send()` docstring asks for "an object supporting the buffer interface". |
| 3 | Info | `Connection.recv()` is declared to return `bytes`, but `BLEConnection.recv()` returns the `bytearray` from `bleak` for messages not ending in `$`, and so does `ControlUnit.request()`. |

## Tests — Gaps

Of 45 deliberate errors in `cu.py`, `connection.py`, `protocol.py`, `serial.py` and
`ble.py`, each run with the whole suite, the tests caught four, all in `protocol.py`
(`chksum()`, `pack()` of `B` and `c`, `unpack()` of `Y`). Which rows fork PR #2 closes
was not checked.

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
| 7 | Info | Typos: "fule mode" and "milleseconds" (`cu.py`), "data rom an object" and "too small a message" (`connection.py`), the full stop inside `` `fmt.` `` (`protocol.py`), "the address the autonomous car" (`docs/index.rst`). |
| 8 | Info | The docs do not say that `Status.fuel` is zero for all cars unless a Pit Lane is connected, as the maintainer explained in issue #2 and a comment in `__main__.py` notes (not tested on hardware). |
| 9 | Info | The demo section names the space, `R` and `Q` keys only; the screen also offers ESC for the pace car and `S`, `B`, `F` and `C` for the Control Unit's buttons. |

## Changelog

| # | Priority | Finding |
|---|----------|---------|
| 1 | Low | There is no section for the next release yet; "Add support for Python 3.15." is user-visible and needs an entry. |
| 2 | Info | 2.0.0 has no entry for `pack()` now raising `TypeError`, not `ValueError` as in 1.0.3, for an `s` argument that is not `bytes`; `fwu_write()` passes it on. |
