# ECHO — On-Device AI Voice Memos (Apple × 42 Paris Hackathon)

## Team

Built during the Apple × 42 Paris Hackathon (July 2026) with:

- **Kevin Wang** (`kevwang`)
- **Edouard Chatelain** (`echatela`)
- **Jeanne Delattre** (`jdelattr`)
- **Francois Moulin** (`fmoulin`)

🏆 **Winner of the Apple Intelligence Prize** — Apple × 42 Paris Hackathon (July 2026)

Built in a team of 3–4 under tight hackathon constraints, **ECHO** is an iOS SwiftUI application that captures voice memos and turns them into structured, searchable memories using **on-device AI (Apple Intelligence)**.

![ECHO App](docs/echo1.webp)
![ECHO App](docs/echo2.webp)
![ECHO App](docs/echo3.webp)
![ECHO App](docs/echo4.webp)
---

## Key Features

- **Voice Capture & On-Device Transcription:** Audio recording and speech-to-text powered on-device (`SpeechCaptureSessionController`, `SpeechTranscriptionService`).
- **On-Device AI Extraction:** Automatic title extraction, structured metadata, and contextual links using Apple Intelligence (`AIExtractionService`, `EchoTitleExtractionService`).
- **Camera Capture & Cover Scanning:** Visual input mode to attach and scan covers/references (`EchoCoverScanService`, `CameraImagePicker`).
- **Siri & App Intents Integration:** Hands-free capture, search, and playback via native `AppIntents` (`CreateEchoIntent`, `OpenVoiceCaptureIntent`, `SearchEchoesIntent`, `EchoAppShortcuts`).
- **Local-First Persistence & Discovery:** Offline storage with SwiftData (`EchoModelContainerProvider`), full-text search, and smart recommendations.

---

## Project Architecture

```text
ECHO/
├── Docs/              # Architecture notes
└── ECHO/
    ├── Models/        # EchoMemory, CaptureInputMode, EchoRecommendation, ...
    ├── Services/      # AIExtractionService, SpeechTranscriptionService, Persistence, Search
    ├── Intents/       # Siri & Shortcuts AppIntents
    └── Views/         # SwiftUI views & reusable components
```

---

## Requirements & Running Locally

- macOS with **Xcode** (iOS SDK supporting Apple Intelligence / SwiftUI)
- Open `ECHO/ECHO.xcodeproj` in Xcode, select a target device/simulator, and build (`⌘R`).