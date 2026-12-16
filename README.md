<div align="center">

# The First Lines of Defense (第一道防線)
### Innate Immunity Learning Game

**Seven cinematic 3D chapters, three hands-on missions as a macrophage, then a timed exam graded on the server.**

### 👉 [innate-immunity-ch2.pages.dev](https://innate-immunity-ch2.pages.dev)

English · 繁體中文 · Runs in the browser, no install

</div>

---

<p align="center">
  <img src="images/01-home.webp" alt="Home screen: role, steps and exam rules" width="49%" />
  <img src="images/04-chapter-regulation.webp" alt="3D chapter: inflammation and the membrane-attack complex" width="49%" />
</p>
<p align="center">
  <img src="images/03-chapter-complement.webp" alt="3D chapter: complement amplification and opsonization" width="49%" />
  <img src="images/05-macrophage-mission.webp" alt="Mission 1: the player is a macrophage hunting opsonized bacteria" width="49%" />
</p>

## What it is

A study game for **innate immunity and the complement system**, following *Janeway's Immunobiology* (8th ed.), Chapter 2. The student plays a macrophage, "commander of the innate front line": first they watch the battle, then they fight it themselves, then they prove what they learned in an exam that their lecturer can review.

## Features

| | |
|---|---|
| 🎬 **7 cinematic 3D chapters** | Invaders & the three layers of defense · epithelial barrier · antimicrobial proteins · the three complement pathways · amplification & opsonization · inflammation & the membrane-attack complex · regulating complement. Every scene is built procedurally in Three.js (no 3D model files), with narrated captions and labels |
| 🔊 **Generated sound** | Music beats and effects are synthesized live with the Web Audio API (no audio files) |
| 🦠 **3 macrophage missions** | Hunt the opsonized bacteria · build the membrane-attack complex · friend or foe? |
| 👀 **Attention checks** | A "!" pops up at random moments during each film; the student clicks it to show they are watching. Films can't be skipped, and they pause when the page loses focus |
| ⏱️ **Timed exam** | 15 random questions (13 on content + 2 on what the animations showed), 30 s each, no going back |
| 🛡️ **Server-side grading** | The answer key never reaches the browser: answers are checked by a Cloudflare Pages Function, with a time limit per question |
| 🔐 **Anti-cheat rules** | One attempt per student ID, on one device (per-device token). Leaving the page, switching tabs, exiting full screen or reloading is logged as a violation; 3 violations submit the exam. Copy and right-click are blocked during the exam |
| 📊 **Lecturer score table** | Exam, mission and attention scores per student, violations, review flags (very fast answers, missed attention checks, time away), CSV export and "allow retake" |

<p align="center">
  <img src="images/06-timed-exam.webp" alt="Timed exam question with a countdown bar and violation counter" width="49%" />
  <img src="images/07-lecturer-dashboard.webp" alt="Lecturer score table (demo data)" width="49%" />
</p>
<p align="center"><sub>Lecturer table shown with demo data.</sub></p>

## Exam & anti-cheat flow

```mermaid
flowchart TD
  A[Student enters ID + name] -->|/api/join| B{ID already used?}
  B -- "yes, other device" --> X[Refused]
  B -- no --> C[Per-device token issued]
  C --> D[7 chapters + 3 missions<br/>progress saved on server]
  D -->|/api/quiz/start| E[Server picks 15 random questions]
  E --> F[Answer within the time limit]
  F -->|/api/quiz/answer| G[Server grades with private key]
  G --> F
  F -. "tab switch / blur / exit full screen / reload" .-> V[Violation logged]
  V -- "3rd violation" --> H
  G -- "15 answered" --> H[Submitted & locked]
  H --> I[Score: 60% exam + 30% missions + 10% attention]
  I --> J[Lecturer score table]
```

## Built with

Vanilla JavaScript in a single HTML page · Three.js · Web Audio API · Cloudflare Pages + Pages Functions · Cloudflare KV

Built with AI assistance (Claude), as part of a series of AI-assisted tools for learning and communication.

## Author

**陳鴻偉 (Chan Hong Vy)** · Master's student, International Master Program in Information Technology and Applications (IITA), National Pingtung University · [chanhongvy.pages.dev](https://chanhongvy.pages.dev) · GitHub [@hongvy0707](https://github.com/hongvy0707)

---

<sub>© 2026 陳鴻偉. Source code is private. Do not copy, redistribute or use commercially without permission.</sub>
