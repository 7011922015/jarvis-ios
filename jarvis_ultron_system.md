# JARVIS (JARVIS × ULTRON) — Hybrid Standalone & Native iOS Architecture

## 1. System Philosophy: JARVIS × ULTRON
- **AI Name**: `JARVIS`
- **Dual Autonomy**:
  - **Copilot Mode (JARVIS)**: Conversational, proactive, calm precision, confirms before external/destructive actions.
  - **Autonomous Mode (ULTRON)**: Goal-oriented multi-step planner, parallel sub-agent execution, self-correcting verification loop, background scheduling, and a hardware/UI kill-switch.
  - **Hybrid Auto-Switch**: Simple queries stay in fast Copilot mode; complex multi-step goals escalate to the Autonomous Orchestrator with live telemetry.
- **Dual Interface**:
  - **Voice-First**: Low-latency WebSocket streaming, animated reactive Orb, Siri/AppIntents, barge-in interruption.
  - **Rich Visual Chat**: Streaming Markdown, Reasoning/Thinking traces, Interactive Artifacts (Code, HTML/JS, Mermaid), and Memory/Agent Inspector.
- **Hybrid Hosting**:
  - **On-Device / Local Node**: Apple Speech (`SFSpeechRecognizer`), `AVSpeechSynthesizer`, `EventKit`/`Contacts`/`AppIntents`, and optional local LLM (Ollama / Apple MLX) on LAN/Mac.
  - **Cloud / FastAPI Core**: Stateful multi-agent orchestrator, Deep Research, long-term Memory DB, and frontier LLM routing (Gemini, Claude, GPT).

## 2. Technology Stack
| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Native iOS App** | Swift 5.10+, SwiftUI, Combine | Dual Voice/Chat UI, reactive Orb, Artifacts viewer |
| **iOS Device Bridge** | `AppIntents`, `EventKit`, `Speech`, `AVFoundation`, `UserNotifications`, `WebKit` | Siri/Shortcuts, Calendar/Reminders, STT/TTS, HTML Artifact preview |
| **Backend API** | Python 3.11+, FastAPI, Uvicorn, WebSockets | Unified REST + realtime streaming gateway |
| **Memory Engine** | SQLite (`jarvis_memory.db`) + TF-IDF cosine retrieval + recency decay | Persistent episodic & semantic memory |
| **Agent Orchestrator** | Asyncio DAG / Planner-Executor-Critic loop | Multi-agent routing (Research, Code, Vision, Device, Verifier) |
| **Pro Max Features** | Thinking Trace, Versioned Artifacts, Deep Research, Custom Skills, Scheduler | Parity with ChatGPT, Gemini, and Claude flagship capabilities |

## 3. Implementation Phases
1. **Phase 1 — Hybrid Core & Memory (Completed in `jarvis-backend/`)**:
   - FastAPI gateway, SQLite episodic/semantic memory, dual JARVIS/ULTRON persona routing, and automated test suite.
2. **Phase 2 — Multi-Agent Orchestration & Pro Max Suite (Completed in `jarvis-backend/`)**:
   - Planner/Research/Coder/Device/Critic agents, Thinking traces, versioned Artifacts, Deep Research synthesizer, and WebSocket voice/telemetry stream.
3. **Phase 3 — Native iOS Packaging & Deep Integration (Completed in `JARVISApp/`)**:
   - SwiftUI app, reactive Voice Orb, Hybrid LAN/Cloud client, `AppIntents` for Siri, `EventKit` calendar/reminders bridge, and Artifact previewer.
4. **Phase 4 — Production Hardening (Next Steps on macOS/Xcode)**:
   - Open `JARVISApp/` in Xcode 16+, add your Apple Developer Team ID, enable Capabilities (`Siri`, `Calendars`, `Reminders`, `Microphone`, `Speech Recognition`, `Background Modes`), and point `HybridClient` to your deployed FastAPI URL + LLM API keys.
