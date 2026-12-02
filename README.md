# MeCoE — Media Compression Engine

> **Status:** Planning phase. No product code yet.
> **Owner:** [Prashant Bairagi](https://www.prashantbairagi.tech)
> **Repository:** [PrashantOmBairagi/MeCoe---Media-Compression-Engine](https://github.com/PrashantOmBairagi/MeCoe---Media-Compression-Engine)

MeCoE is a planned free, offline, desktop application for reclaiming space from large image libraries **without losing the photos, metadata, or trust**.

**One-line pitch:**

> Point MeCoE at a folder. It shows you what can be safely compressed or removed, proves the quality, and lets you undo everything.

---

## Why this exists

Most tools do one of two jobs:

- compress images, or
- find duplicate photos.

MeCoE is designed as a single **space-reclamation workbench**:

1. Scan a folder tree.
2. Show a per-file plan with expected savings and quality impact.
3. Compress safely and verify every output.
4. Find exact and similar photos.
5. Review before anything is removed.
6. Quarantine instead of deleting.
7. Undo and audit every change.

The core promise is not "the smallest file at any cost." It is:

> **Reclaim space without losing what matters.**

---

## Planned path

| Phase | Outcome |
|---|---|
| **v1.0 Compressor** | Folder-first JPEG/PNG compression with plan preview, metadata preservation, verification, reports, and undo |
| **v2.0 Cleaner** | Exact + near-duplicate detection with review-first quarantine and restore |
| **v3.0 Intelligent Optimizer** | Optional, on-device, explainable ML for policy selection, quality prediction, semantic similarity, and best-shot ranking |
| **Alpha → Beta → Production** | External validation, scale hardening, signed installer, support, and release discipline |

Each version goes through its own alpha/beta/production gates. Shipping v1 early is safer than waiting for v3.

---

## Confirmed direction

- **Core:** pure Java, no Spring in the domain/application layers.
- **JDK:** Java 25 LTS.
- **Platform:** Windows 10/11 x64 for v1.
- **Build:** Maven multi-module + Maven Wrapper.
- **Interface:** CLI first, then JavaFX.
- **Formats:** JPEG/JPG and PNG in v1; WebP read-only; native codecs only behind an optional plugin boundary.
- **Output safety:** every compression writes to a **new output folder**; originals are never modified.
- **Architecture:** modular monolith with ports/adapters and a bounded pipeline:
  `Discover → Probe → Plan → Encode → Verify → Commit → Report`.
- **Persistence:** JSON/JSONL in v1; embedded H2 catalog in v2.
- **Privacy:** offline by default; no accounts, uploads, telemetry, or hidden network calls.
- **License:** to be decided before distribution.

The first milestone is deliberately small: inspect and compress **one** JPEG/PNG, with and without metadata, then verify it. Folder scanning and batching come after that.

---

## Non-goals

- Video compression.
- RAW development.
- A full photo organizer/DAM.
- Cloud sync or accounts.
- Auto-deleting photos based on AI confidence.
- Beating ImageMagick/mozjpeg/libavif at raw compression ratio.

---

## Planning documents

The detailed research, technical report, project plan, decision records, and AI collaboration rules are kept **locally** during planning and are not published in this repository yet.

---

## License

TBD. Do not distribute until the license is finalized.
