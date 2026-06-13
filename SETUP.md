# Setup Instructions

## Copy Config to ~/.config

```bash
ln -s ~/dotfiles/cava ~/.config/cava
```

## PC/Discord Audio (Required for System Audio)

macOS blocks system audio capture by design. To visualize Discord or other PC audio:

**Install BlackHole:**
```bash
brew install --cask blackhole-2ch
# Restart your Mac after installation
```

**Route Discord through BlackHole:**
1. Open System Preferences → Sound
2. Output tab → Select "BlackHole 2ch" 
3. Discord → Settings → Voice & Video → Output Device: "BlackHole 2ch"

**Cava will auto-capture from BlackHole** once installed and set as output device.

## Test Without BlackHole

Currently cava listens to system default input (your mic). To see it working:
- Speak into mic or tap your desk
- Run: `cava`

Colors use standard terminal colors (magenta → blue → cyan → green gradient).

## Troubleshooting

**No colors showing?**
- Try: `echo $TERM`
- Must be `xterm-256color` or similar
- Add to ~/.zshrc: `export TERM=xterm-256color`

**No audio bars?**
- Restart cava after installing BlackHole
- Verify output device is set to "BlackHole 2ch" in Sound settings
