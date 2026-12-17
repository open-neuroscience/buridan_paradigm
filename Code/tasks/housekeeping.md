# Task: housekeeping

Status: todo

Goal: remove leftovers that mislead people (and Claude).

Items:
- [ ] `docs/getting-started.md` and `pi/scripts/setup_pi.sh` still use the old folder
      name `buridan_bonsai1` (`cd ~/buridan_bonsai1/pi` and the folder tree).
- [ ] `README.md` is the original brief written to Claude. Split it into a user-facing
      README and `docs/requirements.md` for the brief.
- [ ] `bonsai/.bonsai/Settings/BuridanArena.layout` (window positions) is committed,
      because the ignore rule `*.bonsai.layout` doesn't match its name.
- [ ] `bonsai/packages/` holds versions 0.1.0 and 0.2.0, but only 0.2.1 is used.
- [ ] The frame-rate limit is written in six places. Build the error messages from
      `kMaxFrameRateHz` (C++) and one constant in `ProtocolDefinition.cs` (C#).

Done when: all items are ticked, `make -C pi preview` still builds, and Andre has
checked the Bonsai side on Windows if any C# changed.

Open decisions:
- Licences: the repository has one GPL-3.0 LICENSE for everything. Andre's defaults
  are CERN-OHL-S-2.0 for hardware and CC-BY-4.0 for documentation. Changing the
  software licence would need BFKLAB's agreement.
