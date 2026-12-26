# Copilot Instructions for carreralib

Project conventions live in [`AGENTS.md`](../AGENTS.md); this file adds only the code
review process.

## Code Review

- Reviews **amend `.github/copilot-review.md` in place** (header: date, commit, CI
  status, coverage); no new files, dated sections, change summaries or lists of what was
  verified. A review changes nothing; fix only when asked.
- Findings are tables ordered High, Medium, Low, Info with columns
  `# | Priority | Location | Finding` (no Location outside code), renumbered after
  changes and cross-referenced as "Code #3".
  **Resolved issues are removed**, never marked resolved.
- Run `git status` and `git log` first: the maintainer rebases and amends, so the base,
  hashes and staged work change between looks. Name the reviewed tree by its base commit
  (hash, subject, release tag if any) plus "this review commit", and cite no other
  commit hash, since a rebase invalidates it. List only interpreters actually run, and
  say whether Actions ran for the reviewed code. Read a failed job's log and report it
  even when it cannot be reproduced.
- Keep it brief: under 100 lines, at most ten rows per section, one or two sentences per
  row, current snapshot only. Drop "no issues" sections and, when a section is over the
  limit, its least important rows. When rewriting a row, keep what the maintainer asked
  it to say. Record settled matters in this file under *Maintainer Decisions (do not
  re-raise)*, adding that section with the first one.
- `CHANGELOG.rst` is reviewed, too: imperative one-liners with ``double backticks`` and
  no issue numbers, tagged "(breaking change)" where due. Every `Fix #123` commit and
  user-visible change needs exactly one entry. Before a release, check that the heading
  has the date and matches `__version__`. Check that fixes listed for earlier releases
  still hold.
- Verify before reporting: probe with scripts, and try a suggested fix as a temporary
  edit with the whole suite. Run probes on the last release as well, to tell regressions
  from old behavior.
- Probe `cu.py` with a fake `Connection` and the backends with a stubbed
  `serial_for_url()` or `BleakThread`, never with a device. Feed them what the wire may
  deliver: truncated, corrupted, unexpected and empty messages, timeouts, and both forms
  of the `?:` status. Check exact bytes sent, not only results.
- Probe `connection.open()` with device names as they occur in practice: `/dev/ttyUSB0`,
  `/dev/serial/by-id/` paths, `COM3`, pyserial URLs, MAC addresses and UUIDs.
- Probe the demo RMS, too: `__main__.py` cannot be imported, so execute its source up to
  the argument parser and drive `RMS` with a mock `ControlUnit`. Include timer events
  from Check Lanes (sector 2 and 3) and `poll()` returning `None`.
- What real hardware does cannot be verified here: mark findings that depend on it "not
  tested on hardware", and do not infer Control Unit behavior beyond what the code, its
  comments and the docs say.
- For `ble.py`, check the thread's whole life: connection timeout, disconnect while
  sending or receiving, `close()` after a failed start, calling `close()` twice, and
  ending the program without `close()`.
- Tests: find gaps by reading the tests against the code and coverage, and confirm each
  by reverting or breaking the code in question for one run of the whole suite. A new
  test must fail without its fix.
- Stubs: compare signatures, defaults and exception classes with the code. pyright skips
  files under `.cache/` and reports "0 errors", so check stubs with a file in the
  repository root (`tox -e pyright -- <file>`) with one deliberate error as a control.
  In that file, create and unpack each response type and pass every argument type the
  code accepts.
- Docs: read docstrings, `README.rst` and `docs/index.rst` against the code and the
  stubs; a stale example or a wrong field type is a finding.
- When asked to look at issues and PRs, include those closed since the last review, and
  verify each against the code: the mechanism, the reporter's example as far as possible
  without hardware, and the implied fix.
- Mark whatever could not be verified where it stands ("not run on 3.13") and say why.
  Never state an unchecked claim as fact, not even that a file is missing.
