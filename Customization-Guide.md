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