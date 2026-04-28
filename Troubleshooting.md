## 🐛 Troubleshooting

### Strip won't connect
1. Restart Bluetooth adapter (disable/enable in Settings)
2. Forget the device and re-pair
3. Ensure MAC_ADDR in `config.py` matches your device
4. Check device is powered and within range

### Music Sync is silent or shows "No audio backend"
- Install pyaudiowpatch: `pip install pyaudiowpatch`
- Or install sounddevice fallback: `pip install sounddevice`
- Restart the app

### Colours look wrong / shifted
- Adjust **White Balance** or **Colour Temperature** in Settings
- Some strips have weak red channels — increase R gain

### Hotkeys not working
- Run the app as Administrator
- Check **Global Hotkeys** status in Settings
- Ensure no conflicting hotkeys in other apps

See **[Troubleshooting](docs/TROUBLESHOOTING.md)** for more.