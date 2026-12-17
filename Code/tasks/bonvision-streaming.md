# Task: BonVision streaming

Status: not started

Goal: render custom stimuli with BonVision on the Windows PC and stream them to the
ring, for stimuli the Pi's built-in types (stripes, grating, bar_regions, blank)
can't produce.

Inputs:
- The Pi side already exists: `pi/src/FrameReceiver.*` (port 5556) and the `stream` mode.
- The PC side sender exists: `bonsai/src/Buridan.Bonsai/Network/StreamRingFrames.cs`.
- Frame format: `docs/protocol-schema.md`, section 3.3 (384 × 64 packed RGB, 73,728 bytes).
- BonVision: https://bonvision.github.io

Done when:
- a BonVision stimulus shows correctly on the ring (checked by Andre in the arena);
- the achieved frame rate (Pi frame counter vs. frames sent) is measured and written here.

Open decisions:
- Reading pixels back from BonVision's render target is not a documented feature
  (Bonsai.Shaders). Try a small test first; the fallback is drawing frames with
  Bonsai.Vision.
- Target frame rate for streamed stimuli.
