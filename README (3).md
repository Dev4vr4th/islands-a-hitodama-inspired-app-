# Island

A floating, always-on-top "island" for Windows: a notch-style pill at the top of your screen that expands into a dashboard, and doubles as a voice assistant, dictation tool and screen-aware AI helper.

Built with **Tauri 2**, **React** and **TypeScript** (Rust backend).

> **Status: early / experimental (v0.1.0).** Windows only. Parts of the Rust code (dictation, audio capture, keyboard hook, text typing, screen capture, Circle to Ask) were written without access to a Windows build machine and may need fixes on first compile. If you hit a build error or a bug, please [open an issue](../../issues) with the output.

---

## Features

| | |
| --- | --- |
| **Notch island** | Fused to the top edge of the screen with three animated states: `pill` (clock), `ring` (listening) and `dashboard`. Drag it anywhere, on any monitor. |
| **Circle to Ask** | Press `Ctrl+Alt+A`, circle anything on screen, and ask an AI vision model about it. |
| **Smart Dictation** | Hold `Ctrl+Win`, talk naturally, release. Cleaned-up text is typed into whatever app has focus. |
| **Voice commands** | Press `Ctrl+Alt+L` and say things like "open Spotify and Chrome" or "remind me to stretch in 20 minutes". |
| **App launcher** | Fuzzy search over your Start Menu apps. Frequently used apps rank higher. |
| **Clipboard history** | Searchable history of the last 100 text clips. |
| **Today** | To-dos plus natural-language routines ("open Spotify at 9am on weekdays"). |
| **Stats** | Live CPU, RAM, disk, network, top apps, battery and screen time. |
| **Media** | Now-playing info and controls for Spotify, browsers and anything else using Windows media sessions. |
| **Wallpaper** | Carousel of images from your Pictures folder; pick one to set as your wallpaper. |
| **Sidebar dock** | Drag the island to a screen edge and it becomes a full-height sidebar. |

## Quick start

### Prerequisites

- Windows 10 or 11
- [Node.js](https://nodejs.org) (LTS)
- [Rust](https://rustup.rs) (with the MSVC toolchain)
- WebView2 runtime (preinstalled on Windows 11)
- An API key from [Groq](https://console.groq.com/keys) (free tier available) or [OpenAI](https://platform.openai.com/api-keys), needed for voice, dictation and Circle to Ask

### Run from source

```bash
git clone https://github.com/<your-username>/island.git
cd island
npm install
npm run tauri dev
```

### Build an installer

```bash
npm run tauri build
```

The installer is written to `src-tauri/target/release/bundle/`.

### Browser preview (UI only)

```bash
npm run dev
```

Opens the UI in a browser with mock data, which is handy for styling. Useful query strings: `?dock=left`, `?dock=right`, and `?battery=charging|full|low|none`.

## First-time setup: add an API key

Voice commands, Smart Dictation and Circle to Ask all use the same speech/vision provider and key.

1. Open the island and go to **Voice → Dictation**.
2. Choose **Groq** or **OpenAI**.
3. Paste your API key.

Alternatively, set the `GROQ_API_KEY` or `OPENAI_API_KEY` environment variable before launching.

## Hotkeys

| Key | Action |
| --- | --- |
| `Alt+Space` | Apps tab (press again to close) |
| `Ctrl+Alt+V` | Clipboard tab |
| `Ctrl+Alt+T` | Today tab |
| `Ctrl+Alt+L` | Voice command (press again to cancel) |
| Hold `Ctrl+Win` | Smart Dictation |
| `Ctrl+Alt+A` | Circle to Ask (press again to close) |
| `Esc` | Close / collapse |

## Feature details

### Circle to Ask

Press `Ctrl+Alt+A` (or click the magnifier in the sidebar). Island freezes the monitor under your mouse and dims it. Draw a circle around anything (a word, a chart, an error message, a photo), or switch to **Box** for a rectangle. A panel appears next to your selection with quick actions (*What is this? / Explain / Translate to English / Extract text / Summarize*) and a box to ask anything. You can keep chatting with follow-ups. `Copy` copies the last answer; `Esc` closes everything.

Only the circled crop (downscaled to at most 1600 px) is sent to the provider, and only when you ask a question. Default models: `qwen/qwen3.6-27b` on Groq, `gpt-4o-mini` on OpenAI. If a model is ever retired, set `vision_model` in `dictation.json` to a current vision model.

### Smart Dictation

Hold `Ctrl+Win` in any app, speak (false starts and "um"s included) and let go.

| You say | It types |
| --- | --- |
| `uh so let's meet at nine no wait ten tomorrow` | `Let's meet at ten tomorrow.` |
| `i i think we should should ship it friday um if the tests pass` | `I think we should ship it Friday if the tests pass.` |
| `send me the report actually no send me the slides` | `Send me the slides.` |

Pipeline: keyboard hook → microphone capture → Whisper transcription (`whisper-large-v3-turbo` on Groq, `gpt-4o-mini-transcribe` on OpenAI) → LLM clean-up → typed into the focused field (or pasted with `Ctrl+V` if you choose **Paste**, for terminals and games that ignore synthetic typing).

Settings on the Dictation tab: clean-up on/off, language (auto-detect by default), a "names & terms" list to bias spelling, trailing space, and a "Try it here" test box. Models can be overridden in `dictation.json` (`stt_model`, `llm_model`).

If clean-up fails, the raw transcript is typed. Holds shorter than 0.35 s are ignored.

### Voice commands

Press `Ctrl+Alt+L`, say one command, and Island runs it. The **Voice** tab has the same input as a text box, so everything also works without a microphone.

| You say | It does |
| --- | --- |
| `open Spotify and Chrome` | Launches both (falls back to a website, e.g. `open youtube`) |
| `add buy milk to my to-do list` | Adds a to-do |
| `remind me to stretch in 20 minutes` | One-off reminder; the island pops open when due |
| `remind me to call Sam tomorrow at 9am` | Also `at 5pm`, `tonight`, `on friday at 3pm`, `in half an hour` |
| `remind me to stretch every day at 3pm` | Creates a recurring routine |
| `go to youtube`, `visit github dot com` | Opens the site in your default browser |
| `search for best ramen near me` | Google search; also `search youtube for lo-fi`, `play despacito` |
| `show my clipboard` | Switches to that tab |
| `pause the music`, `next song` | Media keys |
| `close` / `never mind` | Collapses the island |

Starting with "Island," or "please" is fine.

### Routines

On the **Today** tab, describe a routine in plain English and the island shows how it understood you before you confirm.

| You type | It does |
| --- | --- |
| `open Spotify and Chrome at 9am on weekdays` | Opens both apps at 9:00, Mon-Fri |
| `every monday, wednesday and friday at 18:30 launch Discord` | Opens Discord at 18:30 on those days |
| `at 7:45 pm on sat and sun open Steam` | Opens Steam at 19:45 on weekends |
| `remind me to stretch every day at 3pm` | Shows a reminder at 15:00 daily |

Times: `9am`, `9:30 pm`, `21:15`, `noon`, `midnight`. Days: `daily`, `weekdays`, `weekends`, `mon-fri`, `every tuesday`, and so on. A routine fires up to 10 minutes late (e.g. right after the PC wakes).

### Sidebar dock

Drag the island to the left or right edge and leave it there for a moment. It becomes a slim full-height rail that expands into a 420 px panel when clicked. Drag it away to undock. Tray menu → **Reset position** snaps it back to the top centre.

## Privacy and security

- **Audio** is recorded only while you hold the dictation keys (or during one voice command) and is sent only to the provider you chose.
- **Circle to Ask** sends only the circled crop, only when you ask. Anything visible in the crop is sent, including passwords or private messages, so look before you ask.
- **API keys are stored in plain text** in `dictation.json` in the app data directory. Other programs running as your user can read it. Consider using environment variables instead.
- **Local data** (clipboard history, to-dos, routines, reminders, screen time, window position) is stored as JSON files in the app data directory. Nothing is uploaded.
- The app installs a low-level keyboard hook for the `Ctrl+Win` chord. Some security software flags any keyboard hook.
- Windows ignores synthetic typing from a normal process into apps running as administrator. Run Island elevated if you need dictation there.

## Known limitations

- Windows only.
- The routine and voice-command parsers are English-oriented. One routine sentence means one time.
- Routines run from inside Island (not Task Scheduler), so they only fire while Island is running. It lives in the tray; add it to Startup to keep it on.
- Circle to Ask works on one monitor at a time (the one under the mouse) and captures a single still frame. Answers are not streamed.
- Dictation uses the default input device only, has no streaming, and may miss the first ~100 ms after you press the keys.
- Acrylic blur is rectangular and only used on the dashboard. On Windows 10 the dashboard corners are square. Acrylic can feel laggy while a window is being moved on some Windows builds.
- Voice, dictation and Circle to Ask need an internet connection and an API key.

## Project layout

```
src/                       React UI
  App.tsx                  island state machine + hotkeys
  Snip.tsx                 Circle to Ask overlay (loaded only at #snip)
  components/              Launcher, Today, Stats, Clipboard, Media, Wallpaper, Voice, Dictation, Battery
  lib/
    ipc.ts                 typed wrappers around Tauri commands (+ browser mocks)
    voice.ts               spoken sentence -> command (pure, tested)
    routine.ts             natural-language routine parser
    sites.ts, fuzzy.ts     site names / search URLs, string matching
    speech.ts, useVoice.ts, useDictation.ts, useBattery.ts, useMedia.ts
src-tauri/src/             Rust backend
  lib.rs                   window modes, acrylic, tray
  dictation.rs, audio.rs   dictation pipeline, microphone capture (cpal)
  cloud.rs, wav.rs         Whisper / LLM / vision HTTP calls, WAV encoding
  keyhook.rs, chord.rs     low-level keyboard hook, Ctrl+Win state machine
  typing.rs                SendInput typing and paste
  screen.rs, snip.rs       screen capture and Circle to Ask overlay
  today.rs, schedule.rs    to-dos, routines, scheduler
  launcher.rs, clipboard.rs, media.rs, stats.rs, screentime.rs, battery.rs, wallpaper.rs, ...
```

## Development

```bash
npm test                  # voice-command parser tests
cd src-tauri && cargo test   # Rust unit tests (wav, chord, cloud, screen, ...)
npm run build             # type-check + production frontend build
```

Replace the placeholder icons with your own:

```bash
npx tauri icon path/to/logo.png
```

Before shipping your own build, change the bundle `identifier` in `src-tauri/tauri.conf.json` (currently `com.example.island`).

## Roadmap

- [x] Notch shell, Apps, Clipboard, Stats
- [x] Dictation into the active window
- [x] Circle to Ask
- [x] Routines and to-dos
- [ ] Multi-monitor selection and streaming answers for Circle to Ask
- [ ] "Ask about the active window" without circling
- [ ] Streaming dictation, Gemini chat / Gemini Live
- [ ] WASAPI loopback + FFT visualiser
- [ ] Clipboard images and SQLite storage

## Contributing

Issues and pull requests are welcome. Please run `npm test` and `npm run build` before submitting.

## License

_No license has been chosen yet. Add a `LICENSE` file (for example MIT) and update this section before publishing._
