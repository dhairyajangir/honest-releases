# HONEST — Complete Version Comparison (`v0.0.1` → `v1.6.2`)

A complete feature, visual, security, and architecture comparison across HONEST releases from `v0.0.1` to `v1.6.2`.

---

## 1. Version Progression Line Chart (`v0.0.1` → `v1.6.2`)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'background': 'transparent', 'xyChart': {'backgroundColor': 'transparent', 'titleColor': '#f5f5f5', 'xAxisLabelColor': '#a1a1aa', 'yAxisLabelColor': '#a1a1aa', 'xAxisTitleColor': '#a1a1aa', 'yAxisTitleColor': '#a1a1aa', 'xAxisTickColor': '#52525b', 'yAxisTickColor': '#52525b', 'xAxisLineColor': '#3f3f46', 'yAxisLineColor': '#3f3f46', 'plotColorPalette': '#f5f5f5, #e5ded1, #71717a'}}}}%%
xychart-beta
  title "HONEST Release Progression (Score / 10)"
  x-axis ["v0.0.1", "v0.0.5", "v0.1.0", "v1.5.0", "v1.5.10", "v1.5.14", "v1.6.0", "v1.6.1", "v1.6.2"]
  y-axis "Score (0-10)" 0 --> 10
  line [3.0, 5.8, 7.6, 8.4, 8.8, 9.2, 9.5, 9.8, 10.0]
  line [3.0, 5.2, 6.8, 7.6, 8.0, 8.4, 9.1, 9.5, 10.0]
  line [3.0, 4.5, 6.5, 7.8, 8.8, 9.2, 9.5, 9.8, 10.0]
```

> Lines (top to bottom): **Speed & UX**, **AI & Platform Reach**, **Privacy & Reliability**.

### Multi-Category Progression (`v1.6.2` → `v0.0.2`)

| Version | Speed & UX | AI & Platform Reach | Privacy & Reliability | Key Milestone |
|---|---|---|---|---|
| **`v1.6.2`** *(Latest)* | `██████████` 10/10 | `██████████` 10/10 | `██████████` 10/10 | **Full Linux Support** (`honest-1.6.2-x64.AppImage`, Wayland/X11 capture, `tesseract-ocr`, AppImage self-updater) |
| **`v1.6.1`** | `██████████` 9.8/10 | `█████████░` 9.5/10 | `██████████` 9.8/10 | **Working Local AI** (`llama.cpp` + OCR fallback), **Profile-Adaptive AI Customization**, zero telemetry & opt-in crash logs |
| **`v1.6.0`** | `█████████░` 9.5/10 | `█████████░` 9.1/10 | `██████████` 9.5/10 | **Open Source (MIT)**, removed paywalls & license gates, restored **BYOK** + all cloud/local providers |
| **`v1.5.14`** | `█████████░` 9.2/10 | `████████░░` 8.4/10 | `█████████░` 9.2/10 | **Zero-click Hover Preview**, sticky defaults, inside-out **Apple-Notarized & Stapled DMG** |
| **`v1.5.10`** | `█████████░` 8.8/10 | `████████░░` 8.0/10 | `█████████░` 8.8/10 | One-shot `screencapture`, Electron `sandbox: true`, `0o600` storage |
| **`v1.5.0`** | `████████░░` 8.4/10 | `████████░░` 7.6/10 | `████████░░` 7.8/10 | Minimalist UI redesign, hover opacity, `contextIsolation` |
| **`v0.1.0`** | `████████░░` 7.6/10 | `███████░░░` 6.8/10 | `███████░░░` 6.5/10 | Whisper-turbo / Gemini Flash STT + Teleprompter |
| **`v0.0.5`** | `██████░░░░` 5.8/10 | `█████░░░░░` 5.2/10 | `█████░░░░░` 4.5/10 | Windows OCR (`Windows.Media.Ocr`) + unified dark UI |
| **`v0.0.2`** | `████░░░░░░` 4.0/10 | `████░░░░░░` 3.5/10 | `████░░░░░░` 3.5/10 | Initial one-click in-app auto-updater |

---

## 2. Feature-by-Feature Release Matrix (`v0.0.1` → `v1.6.2`)

| Version | Capture & AI Routing | UI & Visual Appearance | Platform & Delivery | Billing, Security & License |
|---|---|---|---|---|
| **`v1.6.2`** *(Latest)* | **Full Linux Support**: Wayland/X11 capture fallbacks (`grim`, `scrot`, `gnome-screenshot`, etc.), `tesseract-ocr`, `xdotool --clearmodifiers`, `PATH` `llama-server` / `whisper-server` | Transparent-visuals support on Linux (`enable-transparent-visuals`) + Linux CLI/AppImage site & docs | **macOS** (`honest-1.6.2-arm64.dmg`) + **Windows** (`honest-1.6.2.Setup.exe`) + **Linux** (`honest-1.6.2-x64.AppImage` + `install-linux.sh`) | **100% Free & Open Source (MIT)** + **Linux AppImage in-place self-updater** |
| **`v1.6.1`** | **Working Local AI (`llama.cpp` + on-device OCR fallback)**, optional `mmproj`, **Profile-Adaptive AI Customization** synced with Session Mode | Redesigned two-column **AI Customization**, icon-only top-left update button w/ animated green check, working GitHub button, **App Updates** moved to bottom of Settings | Signed & **Apple-Notarized** `honest-1.6.1-arm64.dmg` + `honest-1.6.1.Setup.exe` | **100% Free & Open Source (MIT)**; zero silent telemetry, strict CSP, `8s` capture timeout, `render-process-gone` self-heal, opt-in crash log reporting |
| **`v1.6.0`** | **BYOK & All AI Providers Restored** (Gemini multi-key, Groq, OpenRouter, DeepSeek, xAI, OpenAI, Local AI) | Restored **Cloud / API** & **Local AI** toggle + **Settings → API Keys** + **App Updates** | Signed & **Apple-Notarized** `honest-1.6.0-arm64.dmg` + `honest-1.6.0.Setup.exe` | **100% Free & Open Source (MIT)**; removed all paywalls & license gates |
| **`v1.5.14`** | Whole-screen `-x` capture | **Zero-click Hover Preview** (`Teleprompter`, `Shorter`, `Bullets`, `Simpler`, `Copy`, `Auto-Write`) + sticky defaults | Apple-notarized & stapled `.dmg` | Inside-out hardened runtime signing (`9PPPUAUX9V`) |
| **`v1.5.13`** | **Whole-screen silent `-x` capture** (no cursor selection) | Clean full-display capture | `Developer ID Application` signed (`9PPPUAUX9V`) | Persistent macOS Screen Recording permissions across builds |
| **`v1.5.12`** | Interactive `-i` fallback on macOS | Inline **Open Screen Recording Settings** button | macOS + Windows + restored ASCII wave website | Capture telemetry (`error_logs`) |
| **`v1.5.11`** | Zero audio/screen-share hooks (`SystemAudioDump` removed); server DeepSeek only | Top-left **`Download Update`** button + **Settings → App Updates** | In-place **Download Update** installer flow | License key gate (removed in `v1.6.0`) |
| **`v1.5.10`** | **One-shot `/usr/sbin/screencapture`** on macOS (zero Screen Recording prompts or `GetDisplayMedia`) | Monochrome obsidian site, direct `mailto:` **Get Support**, clean `HelpView` | Public `honest-releases` `.dmg` & `.Setup.exe`, `beinghonest.here/latest.json` | Renderer `sandbox: true`, IPC allowlists, `0o600` credentials, Pages `_headers`, **Proprietary (`UNLICENSED`)** |
| **`v1.5.9`** | Bundled AI strictly via `/api/ai/proxy` (DeepSeek) + proxy metering & refunds | `docs/success.html` retry polling | Zero embedded provider keys in `app.asar` | CI/Release `app.asar` secret scanner, strict Dodo `product_id` mapping, `payment_links` D1 table |
| **`v1.5.8`** | Paid-only enforcement + Starter/Pro gates (`Auto-Write`, `Caps Lock LED`, `Session memory`) | Full **`HonestApp` / `window.honest`** rebrand | Public `honest-releases` repo + Windows `install.ps1` CLI installer | **Dodo Payments** checkout & Standard Webhooks (`4% + $0.40`), `X-Honest-Plan` |
| **`v1.5.7`** | `HONEST-XXXX-XXXX-XXXX` license key unlock + OCR → DeepSeek proxy | `beinghonest.here` launch, ASCII waves hero, flat obsidian pricing cards | macOS `install.sh` + Cloudflare Pages + Workers + D1 (`honest-billing`) | Initial Stripe paywall & monthly quota enforcement (`150` Starter / `1,000` Pro) |
| **`v1.5.6`** | Exam-mode zero-audio gating (`Cmd+Enter` screenshot-only workflow) | Exam empty state prompt (`Cmd+Enter` guidance) | macOS + Windows builds | `85 / 85` unit tests passing |
| **`v1.5.5`** | One-shot screenshots + `ocr-darwin` (Apple Vision) | Refined stealth overlay properties | Post-package `codesign --deep --strict` verification on macOS | Strict macOS binary signature verification |
| **`v1.5.4`** | Removed macOS screen-sharing handler (`setDisplayMediaRequestHandler` skipped on Darwin) | Same as `v1.5.3` | macOS signing config | Reduced macOS permission surface |
| **`v1.5.3`** | Strictly one-shot on-demand screenshots (no continuous background capture) | Clean status updates during capture | macOS + Windows | Privacy-first on-demand capture |
| **`v1.5.2`** | Top-aligned Teleprompter + opacity hotkeys (`Cmd+Shift+=/-`) | **Circular update progress ring**, custom DMG background, animated ASCII hero | Custom macOS DMG + Windows installer | In-app update progress UI |
| **`v1.5.1`** | Same as `v1.5.0` | Same as `v1.5.0` | **Portable Windows `.zip`** + CI code-signing support | Multi-artifact Windows CI |
| **`v1.5.0`** | DeepSeek / Gemini / Groq / OpenRouter / xAI routing | **Minimalist UI redesign**, hover opacity, borderless stealth window | macOS + Windows | Enabled Electron `contextIsolation: true` |
| **`v0.1.0`** | Whisper-turbo / Gemini Flash STT + DeepSeek Exam routing | Full-stage Teleprompter | Cross-platform desktop | `8/10` responsiveness |
| **`v0.0.9`** | Adaptive **Session Memory** across turns | **Right-to-left (`←`) Teleprompter** ticker | Cross-platform desktop | Local session history storage |
| **`v0.0.8`** | Bulletproof screen capture fallbacks | Status indicators | macOS + Windows | Improved capture reliability |
| **`v0.0.7`** | **Optional BYOK API Keys** in Settings | Settings key management UI | macOS + Windows | Local credential storage |
| **`v0.0.6`** | Start session reliability fix | App startup polish | macOS + Windows | Stability fixes |
| **`v0.0.5`** | Zero-setup global keys + **Windows OCR** (`Windows.Media.Ocr`) | Unified dark UI | macOS + Windows | Cross-platform native OCR |
| **`v0.0.4`** | Same as `v0.0.3` | **Global HONEST favicon & app icons** | macOS + Windows | Brand identity alignment |
| **`v0.0.3`** | **Packaged Windows Auto-Write** | Auto-Write progress bar | Windows `.Setup.exe` | Focus-aware typing safety |
| **`v0.0.2`** | **One-click in-app auto-updater** | Update banner in `AppHeader` | GitHub Releases updater | Automated DMG / Squirrel install |
| **`v0.0.1`** | Initial Electron AI assistant + Caps Lock LED signaling | Initial floating overlay | Initial GitHub Actions CI/Release | First packaged build |

---

## 3. Visual & UX Evolution

1. **Desktop App (`v0.0.1` → `v1.5.10`)**:
   - **Early (`v0.0.1`–`v0.1.0`)**: Standard floating Electron overlay with basic shortcut controls, evolving into the right-to-left (`←`) **Teleprompter** (`v0.0.9`–`v0.1.0`) so eyes stay locked on a single top-center angle.
   - **Minimalist Redesign (`v1.5.0`–`v1.5.2`)**: Stripped visual noise with hover opacity, borderless stealth framing (hidden from Dock, `Cmd+Tab`, Mission Control, and screen sharing), circular update ring, and opacity hotkeys.
   - **Commercial Polish (`v1.5.7`–`v1.5.10`)**: Unified License Key activation in `MainView`, `HonestApp` / `window.honest` rebrand, direct `Get Support` (`mailto:hello@beinghonest.here`) in `HelpView`, and clean `Cmd+Enter` screenshot-first UX without macOS Screen Recording popups.
2. **Website (`beinghonest.here`)**:
   - **Typography & Palette**: Monochrome obsidian (`#090909`), `Bricolage Grotesque` + `Instrument Serif` italic accent + `Geist` / `Geist Mono`, animated ASCII wave hero (`ascii-waves.js`), OS-aware `macOS` / `Windows` download & CLI installer toggle (`install.sh` / `install.ps1`), flat-edge 3-column pricing grid, and transparent payment status page (`success.html`).

---

## 4. System Architecture (`v1.6.2` Open Source)

```mermaid
flowchart LR
  User["Desktop App (macOS / Windows / Linux)"] -->|"1. Cmd/Ctrl+Enter Screenshot"| OCR["Native OCR (Apple Vision / Windows.Media.Ocr / tesseract)"]
  OCR -->|"2a. Direct BYOK Request"| Providers["Gemini / Groq / OpenRouter / DeepSeek / xAI / OpenAI"]
  OCR -->|"2b. Offline Mode"| Local["Local AI (llama.cpp + On-Device OCR Fallback)"]
  User -->|"3. Check Updates (latest.json)"| Site["beinghonest.here (CF Pages)"]
  User -->|"4. Download Binary"| Releases["dhairyajangir/honest-releases"]
```

### Key Architectural Guarantees
- **100% Free & Open Source (MIT `v1.6.0+`)**: Full source code is public at `dhairyajangir/honest` with zero embedded API keys, subscriptions, or paywalls.
- **Sandboxed Desktop Runtime**: `nodeIntegration: false`, `contextIsolation: true`, `sandbox: true`, explicit IPC channel allowlists in `preload.js`, `openExternal` protocol validation (`https:`, `http:`, `mailto:`), stricter CSP, `setPermissionRequestHandler` lockdown, and `0o600` local credential file permissions (encrypted via OS keychain when available).
- **Direct BYOK & Offline Local AI**: Requests go directly from your machine to your chosen provider using your own API keys, or stay 100% offline via Local AI (`llama.cpp` + on-device OCR fallback).
- **Cross-Platform Distribution**: Signed & Apple-notarized `.dmg` (macOS), `.Setup.exe` (Windows), and `.AppImage` (Linux x64) served publicly from `dhairyajangir/honest-releases` via `https://beinghonest.here/latest.json`.
