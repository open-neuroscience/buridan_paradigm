# Buridan arena control software

Control system for a Buridan arena: a ring of six 64×64 RGB LED panels driven by a
Raspberry Pi 4, and a top-down USB camera (ELP) on a Windows PC running Bonsai-RX.
Hardware documentation (assembly, BOM, mechanical parts) is in the repository root.

## Status
- Done: Pi server, network interface, Bonsai workflow and GUI (phases 1–3 of the
  original plan). Test sessions were recorded with it on 22 October 2026.
- Not started: BonVision streaming (`tasks/bonvision-streaming.md`).
- Open work lives in `tasks/`, one file per task.
- `Claude_plan.md` is the original plan from October 2026. It is useful for the
  architecture but out of date: don't treat it as the current status.

## Layout
- `pi/`: `buridan_server` (C++17, rpi-rgb-led-matrix, ZeroMQ, nlohmann-json).
- `bonsai/`: the workflow `BuridanArena.bonsai`, the Bonsai environment (`.bonsai/`),
  the `Buridan.Bonsai` package (C#, net472, `src/`) and its self-tests (`tests/`).
- `docs/`: getting started, and the protocol / network / data file reference.
- `legacy/`: old panel-mapper code, kept for reference. Don't change it.

## Hardware (you can't see it)
- Raspberry Pi 4 with a 3-chain adapter board (rpi-rgb-led-matrix `regular` mapping).
- Two panels per chain: chain 1 = panels 1–2, chain 2 = 3–4, chain 3 = 5–6.
  The ring image is 384 × 64 px; 1 px = 0.9375°.
- Panel order and orientation: `~/buridan/arena_config.json` on the Pi
  (template: `pi/arena_config.json`).
- On the Pi: user `buridan`, install prefix `~/buridan` (bin/, protocols/,
  arena_config.json), systemd service `buridan-server`.
- Ports on the Pi: 5555 commands (REQ/REP), 5556 streamed frames (PUSH/PULL),
  5557 status at 10 Hz and events (PUB/SUB). No authentication: lab network only.
- Never write the Pi password into code, docs, tests or commits.

## Checking your work
On this Linux machine:
- Pi code without the LED library: `make -C pi preview`, then
  `pi/bin/render_preview <protocol.json> /tmp/preview 0 10 60` and look at the
  384 × 64 PPM images. `pi/bin/render_preview --test-pattern /tmp/test.ppm` renders
  the panel test pattern. Needs g++ and `nlohmann-json3-dev`.
- C# self-tests, part 1 (protocol model, JSON, protocol files):
  `dotnet run --project bonsai/tests/Buridan.Bonsai.Tests -- pi/protocols`
<!-- check: not yet confirmed to run on Linux; the package targets net472 -->

Needs the Pi (tell me which of these a change needs, and why):
- `python3 pi/tools/test_client.py --host <pi address> selftest` (16 checks)
- C# self-tests, part 2: the command above with the Pi address as a second argument
- the test pattern on the panels (docs/getting-started.md, section 1)
- frame rate per colour bit depth (docs/getting-started.md, section 1)

Needs the Windows PC (list what I should check there):
- opening and running the workflow (`bonsai/Start.cmd`)
- building the package (`bonsai/build.ps1`)

## Rules for this project
- Code style (from the original brief): thorough comments, explicit over implicit,
  one operation per line, C++ on the Pi.
- Bonsai stays at version 2.9.1.
- After changing the C# code: raise `<Version>` in `Buridan.Bonsai.csproj`, rebuild with
  `bonsai/build.ps1` (Windows), and set the same version in `.bonsai/Bonsai.config`.
- Protocol rules (field ranges, the 1–1000 Hz frame-rate limit) are checked in both
  `pi/src/Protocol.{h,cpp}` and `bonsai/src/Buridan.Bonsai/Protocols/ProtocolDefinition.cs`.
  Change both together, plus `docs/protocol-schema.md` and `pi/tools/test_client.py`.
- A protocol's `name` is also its file name on the Pi, so two protocols must never
  share a name.
- Recordings go to `bonsai/data/` by default. Git ignores that folder; never add
  recordings to git.
