# 🔥 Hot Hub — AI Video & Media Tool Stack

Curated open-source tools for AI video production, TTS, animation, and knowledge management.

## Tools

| # | Tool | What it does | Repo | Stars |
|---|---|---|---|---|
| 1 | **Chatterbox** | TTS + voice cloning (MIT, Resemble AI) | [github.com/resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) | ⭐ |
| 2 | **MoneyPrinterTurbo** | AI short video from topic/keyword | [github.com/harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐ 24k+ |
| 3 | **Manim** | 3Blue1Brown math animation engine | [github.com/3b1b/manim](https://github.com/3b1b/manim) | ⭐ |
| 4 | **auto-editor** | Auto-edit video (silence removal) | [github.com/WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | ⭐ |
| 5 | **yt-dlp** | YouTube/website downloader | [github.com/yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | ⭐ |
| 6 | **video-use** | Edit videos with coding agents | [github.com/browser-use/video-use](https://github.com/browser-use/video-use) | ⭐ |
| 7 | **obsidian-wiki** | AI agent digital brain / knowledge base | [github.com/Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) | ⭐ 3.2k |

---

## 1. Chatterbox
**TTS + Voice Cloning** — Resemble AI, MIT License

- Clone voice from ~5 seconds of audio
- Emotion intensity control + paralinguistic tags
- Real-time generation
- Zero-shot multilingual voice cloning

**Links:**
- GitHub: https://github.com/resemble-ai/chatterbox
- Turbo variant: https://huggingface.co/ResembleAI/chatterbox-turbo
- Server: https://github.com/devnen/Chatterbox-TTS-Server
- API: https://github.com/travisvn/chatterbox-tts-api
- ONNX: https://github.com/TigreGotico/chatterbox-onnx
- Fine-tuning: https://github.com/gokhaneraslan/chatterbox-finetuning

---

## 2. MoneyPrinterTurbo
**AI Short Video Generation** — harry0703

- Generate HD short videos from a topic/keyword
- AI auto-writes script, sources footage, adds subtitles + music
- Chinese + English support
- Web UI included

**Links:**
- GitHub: https://github.com/harry0703/MoneyPrinterTurbo
- Extended: https://github.com/Asad-Ismail/MoneyPrinterTurbo-Extended
- Easy: https://github.com/yl365/MoneyPrinterTurboEasy

---

## 3. Manim
**Math Animation Engine** — 3Blue1Brown

- Programmatic precise animations for explanatory videos
- Python-based
- Two versions: 3b1b original + ManimCommunity edition

**Links:**
- Original: https://github.com/3b1b/manim
- Community: https://github.com/ManimCommunity/manim
- Docs: https://3b1b.github.io/manim/
- 3b1b video code: https://github.com/3b1b/videos

---

## 4. auto-editor
**Effortless Video Editing** — WyattBlue

- Auto-detects silent/quiet sections and removes them
- CLI tool, cross-platform
- Audio waveform analysis + motion detection
- Can also remove sections based on a reference audio

**Links:**
- GitHub: https://github.com/WyattBlue/auto-editor
- PyPI: `pip install auto-editor`

---

## 5. yt-dlp
**YouTube & Site Downloader**

- Feature-rich command-line audio/video downloader
- Supports thousands of sites
- Fork of youtube-dl, actively maintained
- Extract audio, subtitles, thumbnails, metadata

**Links:**
- GitHub: https://github.com/yt-dlp/yt-dlp

---

## 6. video-use
**Edit Videos with Coding Agents** — browser-use

- Drop raw footage in a folder
- Tell Claude Code / Codex / Hermes what you want
- Get back final.mp4
- Natural language → curated video

**Links:**
- GitHub: https://github.com/browser-use/video-use

---

## 7. obsidian-wiki
**AI Agent Digital Brain** — Ar9av, MIT License

- Karpathy's LLM Wiki pattern, productionized
- pip install → AI agent maintains interconnected markdown knowledge base
- 39 agent skills (Claude Code, Codex, Cursor, Hermes, etc.)
- Ingest docs, code, chat exports, screenshots, URLs
- Query with `[[wikilink]]` citations — no RAG needed
- Dedup, lint, cross-link, session brain
- Zero API keys, zero vendor, plain markdown

**Install:**
```bash
pip install obsidian-wiki
obsidian-wiki setup --vault ~/brain
```

**Links:**
- GitHub: https://github.com/Ar9av/obsidian-wiki
- PyPI: https://pypi.org/project/obsidian-wiki/