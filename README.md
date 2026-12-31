## krts.dev Community app store for umbrelOS

To add it to your Umbrel, open the **App Store** → **⋯** → **Community App Stores** and enter:

```
https://github.com/l12-krts/krts-umbrel-app-store
```

### Apps

| App | What it does |
| --- | --- |
| [Quicknote](krts-quicknote) | Markdown notes in any browser, with a layout for phones, a sync server for the desktop app and an MCP server for AI agents. [Guide](https://github.com/l12-krts/quicknote/blob/main/docs/umbrel.md) |

### Updating Quicknote

Each Quicknote release publishes an image, `ghcr.io/l12-krts/quicknote-server:<version>`. Set the new version in both `krts-quicknote/umbrel-app.yml` (`version`, and what's new in `releaseNotes`) and `krts-quicknote/docker-compose.yml` (`image`), and push to `master`. Umbrels that have the store then offer the update.
