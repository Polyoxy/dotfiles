# Setup Instructions

## macOS Discord Audio Capture

Discord audio won't work with cava by default on macOS due to privacy restrictions. Fix:

1. **Install BlackHole** (free, open-source)
   ```bash
   brew install blackhole-2ch
   # Requires reboot after installation
   ```

2. **Create Multi-Output Device** (macOS Audio MIDI Setup)
   - Open: Applications → Utilities → Audio MIDI Setup
   - Click + (bottom left) → Create Multi-Output Device
   - Name it (e.g., "Speakers + BlackHole")
   - Enable both: "LG ULTRAGEAR" and "BlackHole 2ch"
   - Set as default output

3. **Configure Discord**
   - Settings → Voice & Video
   - Output Device: "Speakers + BlackHole"

4. **Verify**
   ```bash
   cava
   # Should show bars when Discord audio plays
   ```

Cava config is already set to use BlackHole as source. After installation, it'll work automatically.

## Alternative: Use Built-in Mic (Quick Test)

If you want quick testing without BlackHole:
- Change `source = auto` in cava config to capture mic input
- Limitations: only captures mic, not system audio
