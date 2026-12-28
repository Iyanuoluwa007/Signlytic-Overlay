# Signlytic Overlay

[![Sponsor](https://img.shields.io/github/sponsors/Iyanuoluwa007?label=Sponsor&logo=GitHub&color=ea4aaa)](https://github.com/sponsors/Iyanuoluwa007)

**Real-time British Sign Language signing for Chrome, Windows and macOS.**

Signlytic Overlay detects live captions from YouTube, BBC iPlayer, Netflix and more - and translates them into animated BSL signing in a floating panel. Type or speak in English and watch the signs play back in real time.

Part of **[Signlytic AI](https://github.com/Iyanuoluwa007/Signlytic_AI)**. This repository holds the released apps; the source code, issues and [contributing guide](https://github.com/Iyanuoluwa007/Signlytic_AI/blob/main/CONTRIBUTING.md) are in Signlytic_AI.

[![Website](https://img.shields.io/badge/Website-signlytic--ai--website.vercel.app-0e7c6b?style=flat-square)](https://signlytic-ai-website.vercel.app)
[![Extension](https://img.shields.io/badge/Chrome_Extension-Beta-5eead4?style=flat-square)](https://signlytic-ai-website.vercel.app/extension)
[![Feedback](https://img.shields.io/badge/Feedback-Google_Form-white?style=flat-square)](https://forms.gle/oTy7Bi414fuThFc1A)

---

## Downloads

| Product | Platform | Version | Download |
|---------|----------|---------|----------|
| Chrome Extension | Chrome | v0.4.6 beta | [signlytic-extension.zip](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/v0.4.6/signlytic-extension.zip) |
| Desktop App | Windows 11 | v0.3.11 beta | [Signlytic AI Setup 0.3.11.exe](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/desktop-v0.3.11/Signlytic.AI.Setup.0.3.11.exe) |
| Desktop App | macOS 13+ | v0.3.11 beta | [Signlytic AI-0.3.11-universal.dmg](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/desktop-v0.3.11/Signlytic.AI-0.3.11-universal.dmg) |

All are free and need no account. None of the builds are code-signed, so each needs talking past the operating system once. Windows SmartScreen warns on first run: choose **More info**, then **Run anyway**. macOS is stricter: the first time, macOS will refuse to open it. Choose **Done**, then open **System Settings**, **Privacy and Security**, scroll down to **Security**, choose **Open Anyway** next to the message about Signlytic AI, and authenticate. On macOS 13 or 14 you can instead right-click the app and choose Open; on macOS 15 and later that no longer works.

The Mac desktop build is universal, so one file covers Apple silicon and Intel. It is on its first release and is less tested than the Windows one, which has been through several.

### Check your download

Every release lists a `SHA256SUMS.txt` file, and GitHub shows the SHA-256 of each file on the [releases page](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases). Work out the checksum of the file you downloaded and compare it with the one listed. If they differ, do not open the file: download it again, and open an issue if it still differs.

On Windows, in PowerShell, in the folder you downloaded to:

```powershell
Get-FileHash Signlytic*.exe -Algorithm SHA256
```

On macOS, in Terminal, in the folder you downloaded to:

```bash
shasum -a 256 Signlytic*.dmg
```

On Linux, or anywhere with `sha256sum`, put `SHA256SUMS.txt` in the same folder as your download and run:

```bash
sha256sum --check --ignore-missing SHA256SUMS.txt
```

A matching checksum shows the file is exactly the one published here and was not changed or damaged on the way. It does not show who built it: the builds are not code-signed yet, and reproducible builds are tracked in [#5](https://github.com/Iyanuoluwa007/Signlytic-Overlay/issues/5).

---

## What It Does

- Detects page captions automatically on YouTube, BBC iPlayer, Netflix, Amazon Prime, All4, Disney+ and more
- Falls back to microphone (Web Speech API) when captions are unavailable
- Translates English to BSL glosses using a rule-based converter with 11,000+ gloss vocabulary
- Animates signing using 2D skeleton (MediaPipe pose landmarks) or 3D Mixamo avatar (Three.js)
- 174 BSL signs bundled for offline use - extended to 5,203 signs when connected to the local Signlytic AI system
- Draggable, resizable, always-on-top floating panel

---

## Products

### Extension - Chrome Extension (Beta)

Real-time BSL signing overlay for Chrome. Works on any website with captions.

**[Download Beta v0.4.6](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/v0.4.6/signlytic-extension.zip)** or see the [install page](https://signlytic-ai-website.vercel.app/extension).

See the [`Extension/`](./Extension) folder for source code and install instructions.
What it reads, sends and stores is in the [privacy statement](./Extension/PRIVACY.md).

---

### Software App - Desktop App (Windows and macOS beta)

BSL signing for your whole computer, not just your browser. It works with video calls, media players and any other desktop application.

**[Download for Windows](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/desktop-v0.3.11/Signlytic.AI.Setup.0.3.11.exe)** (v0.3.11 beta, 99 MB)
&nbsp;|&nbsp;
**[Download for macOS](https://github.com/Iyanuoluwa007/Signlytic-Overlay/releases/download/desktop-v0.3.11/Signlytic.AI-0.3.11-universal.dmg)** (v0.3.11 beta, 208 MB universal)

Both platforms are on 0.3.11, which carries every 3D avatar fix so far: where the hands are placed, the female avatar, the hand and finger shapes, finger motion that looks natural (no tremor, no claws, relaxed hands at rest, no hands sinking into the body), and each hand on the right arm where the capture's hand tracker had swapped left and right. From 0.3.11 the 2D skeleton also draws each arm to its own hand.

The two platforms reach the same place by different routes. Windows reads the Live Captions window, which transcribes system audio, so it needs Windows 11 22H2 or newer. macOS has no equivalent window to read, so the app recognises speech itself, from the microphone or from system audio, and feeds the same sentence assembler. Everything after the text arrives is shared.

See the [`Software App/`](./Software%20App) folder for details and current limitations.

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Caption Detection | MutationObserver, Web Speech API |
| Gloss Conversion | Rule-based English → BSL (JS) |
| 2D Signing | MediaPipe Holistic pose landmarks + Canvas |
| 3D Signing | Three.js r128, Mixamo GLB avatars |
| Extension | Chrome MV3, iframe overlay architecture |
| Desktop App | Electron, PowerShell UI Automation on Windows, Swift speech recognition on macOS |
| Backend Integration | FastAPI (local), Cerebras gpt-oss-120b with Groq gpt-oss-120b as fallback |

---

## Related

This project is part of the broader **Signlytic AI** system - a bidirectional BSL translation pipeline featuring Video-SWIN-T sign recognition over a 5,203-sign dictionary (BSL-500 research model: 59.26% Top-1 on validation), Whisper speech recognition, Groq LLM translation, and Coqui XTTS v2 voice synthesis.

- **Website:** https://signlytic-ai-website.vercel.app
- **Live Demo:** https://signlytic-ai-website.vercel.app/demo
- **Feedback:** https://forms.gle/oTy7Bi414fuThFc1A
- **Source code and contributing:** https://github.com/Iyanuoluwa007/Signlytic_AI

---

## Author

**Oke Iyanuoluwa Enoch**
Independent Robotics & AI Systems Engineer
[LinkedIn](https://www.linkedin.com/in/iyanuoluwa-enoch-oke/) · [GitHub](https://github.com/Iyanuoluwa007)

---

## Third-party assets and licensing

The code in this repository is the author's own work. It does **not** cover
third-party assets used while running or developing the project, which remain
under their own terms.

### 3D avatar models

The 3D avatar models are Mixamo characters and are **not licensed for
redistribution by this project**. They are used for rendering only, and are
not offered for download, resale, or redistribution as standalone assets.
Anyone building on this project should obtain their own models from Mixamo
under an Adobe account and accept Adobe's terms directly:
https://www.mixamo.com

If a model file appears in this repository, its releases, or its history,
that is unintentional and not an offer to distribute it. Please open an issue
and it will be removed.

### Other third-party material

The same applies to any other third-party asset that may be present without
having been excluded: sign language video or pose data derived from
third-party corpora, pretrained model weights, fonts, icons, and audio. Each
remains the property of its owner and is subject to that owner's licence.
Their presence here is incidental to development and is not a grant of any
right to redistribute them.

Nothing here is intended to distribute third-party assets. If you believe
something has been included that should not have been, please open an issue
and it will be taken down.
## Support this project

Signlytic AI is built and maintained by one person, in the open, and given away
free. If the extension or the app is useful to you, you can sponsor the work:

**[github.com/sponsors/Iyanuoluwa007](https://github.com/sponsors/Iyanuoluwa007)**

Sponsorship covers the running costs, the demo hosting, the language model usage
behind live translation and the sign data storage, and buys time for the parts
still missing: continuous recognition, wider vocabulary, and testing with BSL
users.

If sponsoring is not for you, reporting a sign that renders badly, or telling me
where the overlay fails on a site you use, is worth just as much.

## Licence and attribution

Signlytic AI is released under the MIT Licence. See [LICENSE](LICENSE) for the
full text.

Copyright (c) 2025 Oke Iyanuoluwa Enoch.

You are free to use, modify and build on this work, commercially or otherwise.
The licence asks one thing in return, and it is not optional: **keep the
copyright notice and the licence text with any copy or substantial portion of
the software.** That notice is how the work stays credited to its author.

If you fork this project, publish something derived from it, or use it in a
product, paper or demo, please also credit it visibly and link back here:

> Built on [Signlytic AI](https://github.com/Iyanuoluwa007/Signlytic-Overlay)
> by Oke Iyanuoluwa Enoch.

Academic or written work can cite it as:

> Oke, I. E. (2025). *Signlytic AI: real-time English to British Sign Language
> translation*. https://github.com/Iyanuoluwa007/Signlytic-Overlay

The MIT Licence covers this project's own code. It does not extend to the
third-party assets described above, which stay under their owners' terms.
