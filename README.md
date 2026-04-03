<h1 align="center">
  <a href="https://github.com/bradtownley/jada">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo.svg">
      <img alt="J.A.D.A." src=".github/assets/logo.svg" width="600">
    </picture>
  </a>
  <br>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square&logo=opensourceinitiative&logoColor=white" alt="License">
  </a>
  <a href="https://www.rust-lang.org">
    <img src="https://img.shields.io/badge/%F0%9F%A6%80%20Backend-Rust-orange?style=flat-square" alt="Rust">
  </a>
  <a href="https://react.dev">
    <img src="https://img.shields.io/badge/%E2%9A%9B%EF%B8%8F%20Frontend-React_19-61DAFB?style=flat-square" alt="React">
  </a>
  <a href="https://www.postgresql.org">
    <img src="https://img.shields.io/badge/%F0%9F%90%98%20Database-PostgreSQL_18-336791?style=flat-square" alt="PostgreSQL">
  </a>
  <a href="https://www.dragonflydb.io">
    <img src="https://img.shields.io/badge/%F0%9F%94%A5%20Cache-Dragonfly-00ADD8?style=flat-square" alt="Dragonfly">
  </a>
  <a href="https://www.docker.com">
    <img src="https://img.shields.io/badge/%F0%9F%90%B3%20Deploy-Docker-2496ED?style=flat-square" alt="Docker">
  </a>
</h1>

<p align="center">
  <em><b>J.A.D.A.</b> — <b>Just Another Damn Assistant</b> — except there's nothing "just another" about it.<br>
  Your private, self-hosted AI command center that sees your emails, messages, photos, documents, calendar, and contacts — and actually <b>understands</b> them.<br>
  Not in the cloud. Not on someone else's server. On <b>your</b> machine, under <b>your</b> control.</em>
</p>

<p align="center">
  <b>Total recall. Instant connections. Zero privacy compromises.</b>
</p>

---

## Why JADA?

Most "AI assistants" are chatbots with a search bar. JADA is a **personal intelligence system**. It doesn't just answer questions — it builds a living, breathing map of your world and gives you superpowers on top of it.

**Everything runs locally.** Your data never leaves your machine. No cloud subscriptions. No data harvesting. No "we updated our privacy policy" emails. Just you and your data, together at last.

---

<p align="center">
  <img src=".github/assets/header_ai.svg" width="600" alt="AI That Actually Knows You">
</p>

JADA doesn't start from zero every conversation. It builds a **Knowledge Graph** — a web of entities, relationships, and context constructed from everything you feed it.

Ask *"what did Sarah say about the Johnson deal last month?"* and JADA doesn't just search — it **knows** who Sarah is, what the Johnson deal is, how they're connected, and pulls up the exact email thread, the calendar invite where it was discussed, and the document she shared.

### Multi-Model AI Chat

Talk to **Claude, GPT, Gemini, Grok**, or your own **local LLM** running on your GPU. Switch models mid-conversation. Compare answers side-by-side with **dual-chat mode**. The AI has access to **46 built-in tools** — search contacts, check your calendar, find documents, browse the web, query the knowledge graph, look up places, and more.

Watch the AI think in real-time with **ReAct agent reasoning** — step-by-step tool use and logic as it works through complex questions about your world.

### Voice Interface

Talk to JADA out loud. **Whisper speech recognition** runs directly on your GPU for instant, private transcription. Hear JADA respond with natural **Kokoro text-to-speech**. Every voice conversation is archived with paired audio and transcripts.

### AI Research Mode

Deep research with **6 focus modes** — Web, Academic, Reddit, YouTube, Wolfram Alpha, and Writing. Every claim gets mandatory source citations. Follow-up suggestions keep the research flowing.

### Document Intelligence (Cortex)

Upload PDFs, docs, and text files. JADA chunks them intelligently — prose, code, tables, and lists each handled differently — then generates **vector embeddings** for semantic search. Ask questions and get answers with **citations pointing to the exact source paragraph**.

<details>
  <summary><b>Full AI capabilities list</b></summary>

| Capability | Description |
|:---|:---|
| **Multi-Model Chat** | Claude, GPT, Gemini, Grok, local LLMs via vLLM |
| **Dual-Chat Mode** | Compare answers from two models side-by-side |
| **46 Built-in Tools** | Contacts, calendar, documents, web, knowledge graph, places |
| **ReAct Reasoning** | Transparent step-by-step agent logic |
| **Whisper STT** | GPU-accelerated local speech recognition |
| **Kokoro TTS** | Natural text-to-speech, fully local |
| **6 Research Modes** | Web, Academic, Reddit, YouTube, Wolfram, Writing |
| **Cortex RAG** | Chunked document intelligence with vector embeddings |
| **Citation Engine** | Every answer traced to source paragraphs |

</details>

---

<p align="center">
  <img src=".github/assets/header_knowledge.svg" width="600" alt="The Knowledge Graph">
</p>

This is the secret weapon. JADA automatically builds a **unified knowledge graph** from everything it touches. Every email sender becomes a known entity. Every calendar attendee gets linked to their contact. Every iMessage conversation builds relationship context. Every face detected in your photos gets matched to a person. Every document gets chunked, embedded, and connected.

### Relationship Engine

The **identity resolution engine** works across platforms automatically. That `sarah.j@company.com` in your email, "Sarah Johnson" in your contacts, and the face in your team photos? JADA knows they're all the same person — and connects every interaction into a single, searchable timeline.

### Contact Dossier

Click on any contact and see their complete **dossier**: every email exchanged, every message sent, every meeting attended, every photo they appear in, every document shared, every note mentioning them. One page. Your entire history with that person. Instantly.

---

<p align="center">
  <img src=".github/assets/header_comms.svg" width="600" alt="Communication Hub">
</p>

All your conversations in one place, fully searchable, all feeding the knowledge graph.

| Channel | Features |
|:---|:---|
| **Email** | Gmail OAuth, background sync, **semantic search**, automatic knowledge graph extraction |
| **iMessage** | Send/receive texts, photos, videos, reactions, replies, effects, read receipts, typing indicators, scheduled messages, **Find My** locations |
| **Discord** | Message sync, semantic search, contact linking, knowledge graph integration |
| **Encrypted Chat** | **Proton-style zero-knowledge encryption** — messages encrypted before leaving the browser, server stores only ciphertext |

---

<p align="center">
  <img src=".github/assets/header_media.svg" width="600" alt="Media Intelligence">
</p>

Not just a photo gallery — a visual memory with brains.

### Face Recognition

**ONNX-powered face detection** automatically identifies people in your photos and clusters them into groups. Link faces to contacts and search *"photos with Sarah"* to get real results. Quality scoring ensures the best shots surface first.

### Smart Organization

EXIF intelligence extracts camera, lens, GPS coordinates, and dates from every photo. See your entire photo library **plotted on a map**. Albums, favorites, archive, automatic thumbnails at multiple resolutions, video metadata, audio tags — all indexed and searchable.

### Deduplication

Import from anywhere without worrying about duplicates. **SHA256 content addressing** ensures every file is stored exactly once, no matter how many times or from how many sources you import it.

---

<p align="center">
  <img src=".github/assets/header_productivity.svg" width="600" alt="Productivity">
</p>

| Feature | What It Does |
|:---|:---|
| **Calendar** | Full calendar with event management, attendees, reminders, recurring events. **Google Calendar sync**. Events feed into the knowledge graph — every attendee linked, every meeting part of the timeline. |
| **Tasks** | Priorities, due dates, project organization, **commitment extraction** from emails and meetings. Recurring tasks with full RFC 5545 RRULE support. |
| **Notes** | Rich text, code, and sticky note editors with **AI-assisted note-taking sessions**. Full knowledge graph integration. |
| **Stash** | Bookmark manager with **automatic metadata crawling**, tags, collections, and full-text search. |

---

<p align="center">
  <img src=".github/assets/header_maps.svg" width="600" alt="Maps & Location Intelligence">
</p>

Interactive maps powered by Google Maps with **Places, Directions, and Distance Matrix**. Neighborhood intelligence surfaces schools, safety data, demographics, and local services. Search across **154 million+ US addresses**. Geolocation via cell towers and WiFi. Property information lookups. Air quality monitoring.

---

<p align="center">
  <img src=".github/assets/header_security.svg" width="600" alt="Security & Privacy">
</p>

Your data is nobody's business but yours.

| Layer | Implementation |
|:---|:---|
| **Zero-Knowledge Vault** | AES-256 encrypted password manager — server stores only ciphertext, master password never leaves the client |
| **RBAC** | Granular permissions with role inheritance, department organization, namespace-level controls, full audit trail |
| **Authentication** | JWT with **ES256 signing**, 15-minute access tokens, 7-day refresh tokens, bcrypt at cost 12. **OAuth2** for Google, Microsoft, Apple. HttpOnly cookies. DragonflyDB revocation list. |

---

<p align="center">
  <img src=".github/assets/header_extend.svg" width="600" alt="Extend Everything">
</p>

### MCP Integration

JADA speaks **Model Context Protocol** — both as a server and a client. Expose JADA's 46 tools to any MCP-compatible AI application. Connect external MCP servers like Brave Search, GitHub, Puppeteer, and more. A unified tool hub orchestrates it all.

### Scout: Remote Eyes

Deploy a lightweight agent on any machine — **Windows, Mac, or Linux**. Scout indexes files and directories across your network, searches remote filesystems from JADA's interface, detects duplicates across machines, and reports back via secure heartbeat.

### Web Search

Multi-provider search across **Tavily, SearXNG, and Jina AI** with intelligent query analysis, date range filters, domain targeting, and two-tier caching. Privacy-focused — no tracking, no profiling.

### Browser Agent

Automated web interaction via **headless Chromium** with anti-detection support. DOM accessibility tree injection lets the AI read and interact with web pages programmatically.

<details>
  <summary><b>Marketing Suite</b></summary>

Built-in email marketing — campaigns, templates, send tracking, analytics, suppression lists. **CAN-SPAM and GDPR compliant.** No Mailchimp needed. Runs entirely local.

</details>

---

<p align="center">
  <img src=".github/assets/header_stack.svg" width="600" alt="The Stack">
</p>

Built for speed, safety, and sovereignty.

| Layer | Technology | Why |
|:---|:---|:---|
| **Backend** | Rust + Axum | Single binary, blazing fast, memory safe |
| **Frontend** | React 19 + TypeScript + Vite | Modern, reactive, type-safe |
| **Database** | PostgreSQL 18 + PostGIS + pgvector | Relational + geospatial + vector search |
| **Cache** | Dragonfly | Redis-compatible, dramatically faster |
| **Speech** | Whisper + Kokoro TTS | GPU-accelerated, fully local |
| **Vision** | InsightFace ONNX | Face detection and recognition on CPU |
| **Embeddings** | BGE-M3 + BGE-small | Semantic understanding at two scales |
| **Search** | Hybrid vector + full-text + metadata | Find anything, any way |
| **Storage** | Disk-first TOML + thin PG index | Your files are always just files |
| **Infrastructure** | Docker Compose | One command to launch |

### Disk-First Philosophy

Your data lives as **plain files on your filesystem**. Contacts are TOML files. Emails are text files. Photos are photos. PostgreSQL is a thin, rebuildable index on top. If the database disappears tomorrow, your data is still right there on disk, readable by any text editor. No vendor lock-in. No proprietary formats. No hostage situations.

---

<p align="center">
  <img src=".github/assets/header_performance.svg" width="600" alt="Performance">
</p>

| Operation | Target |
|:---|:---|
| Simple queries | `< 5ms` |
| Complex joins | `< 20ms` |
| Cache hits | `< 5ms` |
| API search | `< 50ms` |
| Knowledge graph traversal | `< 20ms` |

100% Rust backend. No garbage collector. No cold starts. No "please wait while we spin up your instance."

---

## Who Is This For?

- **Professionals** who want a unified view of every relationship, conversation, and document in their business
- **Privacy advocates** who refuse to upload their life to someone else's cloud
- **Power users** who want AI that knows their actual context, not just the internet's context
- **Developers** who want to extend their assistant with MCP tools, custom integrations, and local models
- **Anyone** tired of their apps not talking to each other

## Hardware

JADA runs on modest hardware for core features, but really shines with GPU acceleration:

| Tier | Spec | Use Case |
|:---|:---|:---|
| **Minimum** | Modern CPU, 16GB RAM, SSD | Core features, cloud AI models |
| **Recommended** | NVIDIA GPU (RTX 3060+) | Local Whisper STT, face detection |
| **Power User** | Dual GPU setup | One for speech/small models, one for local LLM inference via vLLM |

---

<p align="center">
  <sub>Built with Rust. Powered by AI. Owned by You.</sub>
  <br><br>
  <a href="https://www.rust-lang.org/">
    <img src="https://img.shields.io/badge/Made_with-Rust-orange?style=for-the-badge&logo=rust&logoColor=white" alt="Made with Rust">
  </a>
  <a href="https://www.postgresql.org/">
    <img src="https://img.shields.io/badge/Data-PostgreSQL_18-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  </a>
  <a href="https://www.dragonflydb.io/">
    <img src="https://img.shields.io/badge/Cache-Dragonfly-00ADD8?style=for-the-badge" alt="Dragonfly">
  </a>
  <a href="https://www.docker.com/">
    <img src="https://img.shields.io/badge/Deploy-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  </a>
  <br><br>
  <b>Your AI assistant should work for <em>you</em>, not the other way around.</b>
  <br>
  <em>One system. All your data. Zero cloud dependencies.</em>
</p>
