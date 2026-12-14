# TODO

## Verify on the headset

- When one eye lags, try `nix run .#reset-eye-textures` with the game
  running. SteamVR 2.19.7 recreated both sets during a healthy stream.
  Confirm it fixes visible lag before considering a reset on reconnect.

- Loading screens and high GPU load stayed responsive without wobble
  in headset testing. Still check world stability after recentering.
  The warp now uses the submitted rotation even on an inexact PoseHistory
  match. Check for invalid pose drops and writer fence timeouts around
  any wobble. Verify recovery when GPU load falls.
- Laser pointer and controller highlight in the SteamVR status window after
  switching the Vive wand to its own input profile (`a88661a`). Before that,
  SteamVR dropped the dashboard bindings
  (`Invalid input type position … /input/joystick`). If the pointer is still
  missing, an active gamepad (SteamVR `gamepad` driver) can make the
  dashboard switch to gamepad navigation.
- Is `disableLinuxWaitForPresent` still needed on ALVR master?

## Open

- Force-exiting Aircar crashed vrcompositor on SteamVR 2.19.7. Its
  replacement failed to allocate the first 2160×2160 shared image
  (VRInitError_Compositor_CreateDriverDirectModeResolveTextures).
  Restarting SteamVR restored video. The driver now handles failed
  allocations cleanly. The original crash remains unexplained.

- SteamVR Home stutters (looks like missed frames); the plain SteamVR
  environment is smooth. Home is disabled for now (`enableHomeApp: false`).
- SteamVR shows "SteamVR Fail (-203)" at startup and the desktop VR View
  stays black, although rendering and streaming work.
- Driver unload trips SteamVR's watchdog on shutdown.
- Cleanup: debug dump of the first left-eye frames to `~/relivevr_left.h264`
  (`relivevr.rs`), timing and pose-match diagnostics at Info level.
- Rebase onto current `upstream/master`. Upstream `adaa16b` ("colours too dark
  on Linux") overlaps with our sRGB encode in `quad.comp` (`b24b96d`), so
  keep only one of them.
- Follow the client's UpdateRequest `FrameRate` instead of the fixed 75 Hz.
- HEVC: the client ignores VideoInit `CodecID`. Find what makes it request
  hevc in StartRequest (see relivevr-linux `docs/re-notes.md`).
- Only VAAPI has the per-eye encode path; NVENC and software are untested.
