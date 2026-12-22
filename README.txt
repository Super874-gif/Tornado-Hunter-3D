TORNADO HUNTER 3D — PERFORMANCE FIX + MOD MANAGER

ITCH.IO BROWSER UPLOAD
1. Upload this ZIP as an HTML game on itch.io.
2. Keep “This file will be played in the browser” enabled.
3. The ZIP contains index.html at its root, which is the required launch file.

WHAT CHANGED
- Reduced graphics-buffer memory retained between frames.
- Storm damage checks now run on a short interval rather than every rendered frame.
- Adaptive quality now measures render submission time and can reduce resolution/detail when needed.
- Temporary storm-world vehicles and city objects release their geometry/material resources when removed.
- Supplemental city and ambient-world updates are throttled to reduce per-frame overhead.
- The original single-player Mod Manager and multiplayer lockout remain included.

TESTING NOTE
The HTML and its inline JavaScript passed syntax checks, and the ZIP structure was verified.
This is a code-level performance patch; actual stability still needs to be tested in the browser on your device.
