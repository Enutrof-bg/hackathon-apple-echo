# ECHO — On-Device AI Voice Memos (Apple × 42 Paris Hackathon)

🏆 **Winner of the Apple Intelligence Prize** — Apple × 42 Paris Hackathon (July 2026)

> *Speak a memory. Echo turns it into a card you can keep.*

Built in a team of 4 under tight hackathon constraints, **ECHO** is an **offline-first** iOS SwiftUI application that captures spoken or typed cultural memories and turns them into structured, searchable cards using **on-device AI (Apple Intelligence)** — with no backend and no account required.

<p align="center">
  <img src="docs/echo1.webp" alt="ECHO Screenshot 1" width="200" />
  <img src="docs/echo2.webp" alt="ECHO Screenshot 2" width="200" />
  <img src="docs/echo3.webp" alt="ECHO Screenshot 3" width="200" />
  <img src="docs/echo4.webp" alt="ECHO Screenshot 4" width="200" />
</p>

## Team

Built during the Apple × 42 Paris Hackathon (July 2026) with:

- **Kevin Wang** (`kevwang`)
- **Edouard Chatelain** (`echatela`)
- **Jeanne Delattre** (`jdelattr`)
- **Francois Moulin** (`fmoulin`)

---

## Key Features & Apple Stack

- **Voice & Text Capture:** On-device speech-to-text transcription and typed input to quickly record cultural memories.
- **On-Device AI Extraction (Apple Intelligence):** Turns raw memos into structured, searchable memory cards automatically, with local fallback.
- **Camera Capture & Cover Scanning:** Attach visual references directly from the camera.
- **Siri & Shortcuts Integration:** Hands-free capture and search via iOS App Intents.
- **Offline-First Storage & Discovery:** Fully local persistence with SwiftData (no backend, no account), search, trash/restore flow, and recommendations.

---

## Project Architecture

For a detailed breakdown of the product scope, data contracts, and UI surfaces, see **[ECHO/Docs/Architecture.md](ECHO/Docs/Architecture.md)**.

```text
ECHO/
├── Docs/
│   └── Architecture.md    # System architecture, product flow & service contracts
└── ECHO/
    ├── Models/            # EchoMemory, CaptureInputMode, EchoRecommendation, ...
    ├── Services/          # FoundationModels extraction, SpeechAnalyzer, SwiftData persistence, Search
    ├── Intents/           # Siri & Shortcuts AppIntents
    └── Views/             # SwiftUI views & reusable components
```

---

## Requirements & Running Locally

- macOS with **Xcode** (iOS SDK supporting SwiftUI, SwiftData, `SpeechAnalyzer`, and `FoundationModels`)
- Open `ECHO/ECHO.xcodeproj` in Xcode, select a target device/simulator, and build (`⌘R`).