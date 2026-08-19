## 🛠️ Troubleshooting

### 🔧 General fixes

If crashing, metadata, scraping, playback, or features are not working, try these in order:

Open Prism and go to **Tools**:
- **Clear Cache**
- **Rebuild Database**
- **Wipe Addon Data** (optional — resets local data)
- **Reinstall The Addon** (fixes most issues)
- **Reinstall InputStream Adaptive** (fixes most crashing issues)
- **Reinstall Kodi** (last resort)

Connection issues can also be the cause:
- Restart your device and router
- Disable IPv6 on your router or device
- Adjust Kodi cache settings

### ☁️ Debrid sources not appearing

Reconfigure your accounts in **Prism → Settings → Accounts**:
![Accounts](https://user-images.githubusercontent.com/62456796/192692217-71f37e01-ab11-4a77-ba7d-d2956a10272e.png)

Supported services: Real-Debrid, Premiumize, AllDebrid, TorBox, and Offcloud. Make sure each account shows as authorized (username visible).

### 🔍 Provider / scraping issues

If sources are not being found:
- Verify you have installed and enabled third-party provider packages (Prism does not include any by default)
- Check individual provider settings in **Provider Manager**
- Some providers offer proxy or alternate endpoints for ISP blocks — enable these in provider settings if available
- Try **Clear Cache** and **Rebuild Database**

### ▶️ Playing Next dialog not showing

Make sure your Kodi video settings match the defaults, otherwise Play Next may not work consistently:
![Media Settings](https://user-images.githubusercontent.com/62456796/217864861-8b1a01ac-aa2d-4d6b-b0b7-ccbac7b25831.png)

### 📋 Watchlist not updating

Re-authorize Simkl in **Prism → Settings → Accounts**:
![Watchlist](https://user-images.githubusercontent.com/62456796/192693592-f4901249-5799-41b9-b014-74436cc7ad70.png)

If errors persist, adjust watchlist sync settings.

### 🌐 ISP or region issues

Enable provider proxies in individual provider settings if available:
![Bad ISP or region problem](https://telegra.ph/file/093b989ae7c09f3adb2d1.png)

If problems continue, try changing your DNS settings.

### 📱 Device-specific issues

Prism is in early release. Some devices may have edge-case bugs:

| Device | Known issues |
|--------|-------------|
| **Apple TV** | Report issues on [GitHub Issues](https://github.com/Goldenfreddy0703/Prism/issues) with device model and Kodi version |
| **Xbox** | Report issues on [GitHub Issues](https://github.com/Goldenfreddy0703/Prism/issues) with device model and Kodi version |
| **Android TV / Fire TV** | Generally supported; try clearing cache and rebuilding database first |
| **Windows / Linux / macOS** | Generally supported |

When reporting device-specific bugs, include your Kodi version, Prism version, device model, and steps to reproduce.
