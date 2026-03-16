# Customization Guide 🎨

You can tailor QueryRouter to fit your exact workflow by editing the `config.yaml` file.

### ⚡ Custom Separators
By default, QueryRouter uses `:`. If you prefer a more natural feel, you can use a space or a double arrow:
- `separator: " "` -> Search like this: `yt fast and furious`
- `separator: ">>"` -> Search like this: `gh>>fastapi`

### 🔌 Changing the Port
If port `9191` is occupied, change it in the config:
```yaml
port: 8080
```

**Note:** After changing the port, you must update your browser's search engine URL to match.

### 🔗 Alias Management

You can map multiple keywords to the same destination:

YAML

```
shortcuts:
  "yt, tube, video":
    url: "[https://youtube.com](https://youtube.com)"
---

## 🥷 Pagina 4: Platform Specific Setup
Dettagli per Windows e Mac (quello che abbiamo risolto oggi).

```markdown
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