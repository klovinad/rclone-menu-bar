# Verification

Run from the repository root on macOS with Swift, Python 3.9+ and rclone 1.74+:

```sh
python3 -m unittest discover -s Tests -v
python3 build.py
```

The tests create private temporary state, use an empty rclone configuration, and
stop their service in `finally`. They never use configured cloud remotes. The
build writes only `build/<architecture>/`; its receipt records source and bundle
hashes. It does not launch or install the app.

| User path | Executable check | Expected result |
| --- | --- | --- |
| Start the companion on an idle engine | `test_monitor.py`: RC lifecycle | Idle, connected; null groups are accepted |
| Upload, download, copy, or transfer in both directions | `DirectionTests.swift` via `test_monitor.py` | Correct fixed-size template icon; unknown direction is not guessed |
| Read progress during file checks | `MonitorTests.swift` | Checks and active files remain visible together |
| Lose the service or restart it | `MonitorTests.swift` | Stale progress disappears; a new engine cannot inherit completion |
| Start a second service against the same state | `test_runtime.py` | Existing engine is preserved |
| Copy a file and finish | `test_runtime.py` | Live intermediate progress; destination size and MD5 match |
| Open the private local API | `test_runtime.py`, `test_service.py` | Authentication is required; credentials remain out of logs |

For native UI acceptance, launch the built executable with
`--preview examples/demo.json --light` or `--dark`. This renders synthetic data
and never contacts or starts a service. Check file rows, percent labels, keyboard
focus and the actions menu. Close the preview afterward; it owns no transfer
process. A panel preview does not prove the live status-bar click target or
placement on every display. Verify those separately using isolated service state
when the native automation route is available.

Intel and macOS 13 runtime acceptance require those environments. Ad-hoc signing
is for local development; it is not Developer ID signing or notarization.
