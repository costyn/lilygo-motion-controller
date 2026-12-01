# Agent Guidelines

Rules for any agent (or human) opening pull requests here. Project background and architecture are in `CLAUDE.md`.

## PR titles drive releases

PRs are squash-merged, and the **PR title becomes the commit title** on `main`. semantic-release reads that title to decide whether to publish a release and which version bump to apply, so it must be a conventional commit:

| Title starts with | Result |
|---|---|
| `feat:` | minor release (1.10.0 → 1.11.0) |
| `fix:`, `perf:`, `refactor:`, `revert:` | patch release (1.10.0 → 1.10.1) |
| `docs:`, `style:`, `test:`, `build:`, `ci:`, `chore:` | no release |
| `feat!:` or a `BREAKING CHANGE:` footer | major release |

The `PR Title` check flags anything else. Commit messages inside the PR don't matter, because only the title survives the squash.

## Check before opening a PR

PR CI runs only the unit tests. The firmware and the filesystem image are built only after merging to `main`, so build both yourself first:

```bash
pio run -e pico32                 # firmware
pio run -e pico32 -t buildfs      # SPIFFS image (web app)
pio test -e native                # C++ unit tests
cd webapp && pnpm test -- --run   # web app tests
```

If you can't run these, say so in the PR description.

## SPIFFS is full

The SPIFFS partition is only 128 KB, and the web app in `data/` leaves almost no free space. Whether a nearly full image builds depends on the order files are written, so it can pass on your machine and fail in CI. Don't add files to `data/` or `webapp/public/`. Serve small assets from firmware flash instead, as `/icon.png` does (`src/modules/WebServer/IconPng.h`). A bigger partition needs one USB flash per board, so it's the owner's decision.

## Firmware rules

- Core 1 runs only `loop()`, which generates the step pulses. Don't put work, logging or UART access there.
- Movement code must check `motorController.isEmergencyStopActive()`.
- Use the `LOG_*` macros for logging, not `Serial.print`.
- Include `WiFiManager.h` before `ESPAsyncWebServer.h`.
