# Task: one home for each protocol

Status: waiting on Andre (decision)

Goal: no two protocol files share a name but differ in content.

Inputs:
- `bonsai/protocols/` and `pi/protocols/` both contain bar_regions_example,
  classic_buridan, optomotor_cw_ccw and stripes_then_sine_grating, and all four differ.
- `bonsai/protocols/classic_buridan_with_reversal.txt` is JSON with a .txt extension,
  and its `name` is `classic_buridan`, so saving it to the Pi would overwrite
  `classic_buridan.json` there.

Done when:
- each protocol name exists once, or the two folders have clearly different roles,
  written down in CLAUDE.md;
- the reversal protocol is a .json file with its own name, and `render_preview`
  renders it.

Open decisions:
- Which folder is the real one? One option: `pi/protocols/` = examples installed on
  every Pi, `bonsai/protocols/` = your lab's protocols, with different names.
