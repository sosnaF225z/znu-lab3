# Glossary

| Term / Abbreviation | Definition |
|---------------------|------------|
| **Achievement** | A milestone unlocked when a patient reaches a predefined rehabilitation or engagement target. |
| **Affected Hand** | The patient's hand that is undergoing rehabilitation. |
| **API** | Application Programming Interface — the set of HTTP endpoints through which the frontend communicates with the backend. |
| **Canvas 2D** | The HTML5 `<canvas>` element rendered via the 2D rendering context, used for the game engine. |
| **Confidence Score** | A value between 0.0 and 1.0 output by MediaPipe Hands indicating the model's certainty that a hand is present and that its landmarks are correctly localised. |
| **DPIA** | Data Protection Impact Assessment — a GDPR-mandated analysis of privacy risks prior to processing sensitive data at scale. |
| **fps** | Frames per second — a measure of rendering frequency for both the game canvas and the webcam feed. |
| **Gesture Accuracy (%)** | The percentage of captured gesture frames in a session where the MediaPipe confidence score was ≥ 0.90. |
| **Gesture Axis** | A dimension of hand movement used as a game input: `x` (horizontal wrist), `y` (vertical wrist), `z` (depth), `pinch` (finger pinch ratio), `rotation` (wrist rotation angle). |
| **Gesture Event** | A single snapshot of 21 hand landmarks with associated metadata (timestamp, gesture type, confidence) captured from one video frame. |
| **GDPR** | General Data Protection Regulation — EU Regulation 2016/679, governing the processing of personal data. |
| **Hand Landmark** | One of 21 predefined anatomical points on the hand tracked by MediaPipe Hands (e.g., wrist, fingertip, knuckle). |
| **HUD** | Heads-Up Display — the translucent overlay showing score, time, and confidence during gameplay. |
| **ISO/IEC/IEEE 29148:2011** | International standard defining requirements for the content and quality characteristics of requirements specifications throughout the software and system life cycle. |
| **JWT** | JSON Web Token — a compact, digitally signed token used to authenticate API requests. |
| **Landmark** | See *Hand Landmark*. |
| **MediaPipe Hands** | A Google open-source ML pipeline that detects and tracks 21 hand landmarks in real time from a video stream, running in-browser via WebAssembly. |
| **MoSCoW** | Prioritisation method: **M**ust Have, **S**hould Have, **C**ould Have, **W**on't Have (this version). |
| **Motor Rehabilitation** | The clinical process of restoring or improving motor function (movement, coordination, strength) following injury or illness. |
| **NFR** | Non-Functional Requirement — a quality attribute of the system (e.g., performance, security, usability). |
| **OpenAPI** | A specification format (YAML or JSON) for describing REST APIs; the machine-readable foundation of the [API Reference](/api). |
| **p95 / p99** | 95th / 99th percentile — a statistical measure indicating that 95% / 99% of measured values fall at or below the specified threshold. |
| **Range of Motion (cm)** | The maximum spatial extent (Euclidean distance) covered by the patient's wrist landmark across all frames in a session. |
| **Session** | A single continuous play period, starting when the patient selects a game and ending when they stop or the timer expires. |
| **Session Metrics** | Computed quantitative measurements derived from gesture events: accuracy, speed, range of motion, event count. |
| **SPA** | Single-Page Application — a web application that loads a single HTML page and dynamically updates content without full page reloads. |
| **SRS** | Software Requirements Specification — this document. |
| **TLS** | Transport Layer Security — cryptographic protocol securing HTTPS communication. |
| **WASM** | WebAssembly — a binary instruction format enabling near-native performance for code running in the browser; used by MediaPipe. |
| **WebGL 2.0** | A web API for GPU-accelerated graphics and compute; required by MediaPipe Hands for efficient inference. |
| **WebRTC** | Web Real-Time Communication — a browser API that provides access to camera and microphone streams via `getUserMedia()`. |
| **Zudoku** | An open-source, OpenAPI-powered documentation framework used to publish this SRS and API reference. |
