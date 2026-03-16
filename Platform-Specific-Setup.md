# Platform Specific Setup 💻

### 🪟 Windows (Background Mode)
To ensure the `run_router.vbs` works correctly:
1. Ensure Python is added to your system **PATH**.
2. If `qr` is not recognized, use the full path to `qr.exe` inside the VBS script.
3. Place a shortcut of the VBS in `shell:startup`.

### 🍎 macOS (Service Control)
The `qr install` command creates a LaunchAgent at `~/Library/LaunchAgents/com.comiago.queryrouter.plist`.

**Safari Setup:**
Since Safari locks search engines, we recommend the **Custom Search Engine** extension. 
- **Search URL**: `http://127.0.0.1:9191/search?q={query}`
- **Note**: Ensure the extension has permission to access "all websites" to intercept the address bar.