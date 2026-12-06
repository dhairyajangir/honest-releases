<p align="center">
  <img src="https://beinghonest.here/assets/logo.svg" alt="HONEST." width="460" />
</p>

# HONEST Releases

Public binary releases for **HONEST** (macOS Apple Silicon & Windows x64).

- **Website & Pricing:** https://beinghonest.here
- **Support & Enterprise:** hello@beinghonest.here
- **Legal & EULA:** https://beinghonest.here/legal.html

## Latest Release (`v1.5.10`)

- **macOS Terminal Installer:**
  ```bash
  curl -fsSL https://beinghonest.here/install.sh | sh
  ```
- **Windows PowerShell Installer:**
  ```powershell
  irm https://beinghonest.here/install.ps1 | iex
  ```
- **macOS (Apple Silicon):** [honest-1.5.10-arm64.dmg](https://github.com/dhairyajangir/honest-releases/releases/download/v1.5.10/honest-1.5.10-arm64.dmg)
- **Windows (x64):** [honest-1.5.10.Setup.exe](https://github.com/dhairyajangir/honest-releases/releases/download/v1.5.10/honest-1.5.10.Setup.exe)

## Plans

- **Starter (`$9/mo`, 150 requests/mo):** One-shot `Cmd+Enter` capture & solve, top-aligned stealth Teleprompter, bundled AI.
- **Pro (`$24/mo`, 1,000 requests/mo):** Everything in Starter, plus priority reasoning models, Auto-Write, Caps Lock LED signaling, and session memory.
- **Special / Enterprise (`Custom`):** Custom monthly caps and team licensing via `hello@beinghonest.here`.

## Version Progression (`v0.0.2` → `v1.5.10`)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': 'transparent', 'xyChart': {'backgroundColor': 'transparent', 'titleColor': '#f5f5f5', 'xAxisLabelColor': '#a1a1aa', 'yAxisLabelColor': '#a1a1aa', 'xAxisTitleColor': '#a1a1aa', 'yAxisTitleColor': '#a1a1aa', 'xAxisTickColor': '#52525b', 'yAxisTickColor': '#52525b', 'xAxisLineColor': '#3f3f46', 'yAxisLineColor': '#3f3f46', 'plotColorPalette': '#f5f5f5, #e5ded1, #71717a'}}}}%%
xychart-beta
  title "HONEST Version Progression (Score / 10)"
  x-axis ["v0.0.2", "v0.0.5", "v0.0.9", "v0.1.0", "v1.5.0", "v1.5.3", "v1.5.6", "v1.5.7", "v1.5.8", "v1.5.9", "v1.5.10"]
  y-axis "Score (0-10)" 0 --> 10
  line [4.0, 5.8, 7.0, 8.4, 8.9, 9.2, 9.4, 9.5, 9.6, 9.7, 9.9]
  line [5.0, 6.5, 7.5, 8.5, 8.8, 9.0, 9.1, 9.3, 9.6, 9.8, 9.9]
  line [3.5, 4.5, 5.5, 6.5, 7.8, 8.5, 8.8, 9.0, 9.2, 9.6, 9.9]
```

> Lines (top to bottom at `v1.5.10`): **Responsiveness & Speed**, **Cost Efficiency**, **Security & Reliability**.

## Release Comparison (`v1.5.8` → `v1.5.10`)

| Area | `v1.5.8` | `v1.5.9` | `v1.5.10` (Latest) |
|---|---|---|---|
| **Billing & Plans** | Dodo Payments checkout & webhooks + Starter/Pro gates | Strict `product_id` plan resolution, `payment_links` D1 table, `success.html` retries | Full Dodo billing + `no-store` headers + bounded `/api/enterprise` & `/api/ai/proxy` inputs |
| **Security & Secrets** | `HonestApp` / `window.honest` rebrand | Zero embedded provider keys + `app.asar` secret scanner | Electron `sandbox: true`, IPC channel allowlists, `openExternal` URL guard, `0o600` credential files, Pages `_headers` |
| **Capture & Permissions** | `desktopCapturer` + `screencapture` fallback | Same as `v1.5.8` | **One-shot `/usr/sbin/screencapture` only** on macOS — zero Screen Recording prompts or `GetDisplayMedia` |
| **Updater & CLI** | Public `honest-releases` + `latest.json` + Windows `install.ps1` | Rebuilt with zero embedded keys | Trusted HTTPS-only updater download host allowlist |
| **License** | MIT (`GPL-3.0` in `package.json`) | MIT (`GPL-3.0` in `package.json`) | **Proprietary Commercial (`UNLICENSED`, `private: true`)** |

## License

Proprietary Commercial Software — All Rights Reserved. See https://beinghonest.here/legal.html and https://beinghonest.here/terms.html.
