# NovelPad Pro — Complete Engineering Architecture Blueprint (Phases 01–16)

## Phase 01 — Requirements & Constraints
- Target Users: Tamil & English novelists, serialized fiction authors, screenplay/non-fiction writers on Android 8.0+ (API 26–35).
- Hard Guarantees: Offline-first functionality, zero silent truncation, zero fabricated credentials, grapheme-safe Tamil Unicode handling, genuine DOCX/PDF/EPUB 3 export.

## Phase 02 — Software Architecture & Database Design
- **Pattern:** Clean Architecture + Reactive MVVM with explicit `AppContainer` Dependency Injection (eliminating KSP/Hilt annotation conflicts for reliable cloud builds).
- **Database:** Room SQLite (`novelpad_pro.db`) configured in Write-Ahead Logging (WAL) mode with 8 tables:
  1. `novels` (project metadata, cover accent, favorite/archive/lock/soft-delete flags)
  2. `folders` (nested hierarchical folder organization)
  3. `documents` (chapters & notes with UTF-8 content, lossless JSON rich-span map, cursor/scroll state, SHA-256 content hash)
  4. `documents_fts` (SQLite FTS4 virtual table bound via `contentEntity` for millisecond offline full-text search)
  5. `version_snapshots` (bounded per-document version history)
  6. `story_bible_entries` (12 dedicated planning categories excluded from manuscript exports)
  7. `writing_sessions` (daily word-delta tracking per novel for streaks & stats)
  8. `sync_queue` (offline-first incremental change queue for Google Drive)

## Phase 03 & 04 — UI/UX Design System & Screen Map
- Material Design 3 with 4 themes: Light (Soft Ivory `#FAF8F3`), Dark (Deep Charcoal `#14151A`), AMOLED (Pure Black `#000000`), and Reading (Warm Paper `#F4ECD8`) + 6 customizable accent palettes.
- 26 functional screens/modes wired into a single NavHost with bottom navigation and PIN/Biometric startup lock gate.

## Phase 06 — Long-Text Editor Engine Strategy
- Why native `AppCompatEditText` inside `AndroidView` instead of Compose `BasicTextField`?
  - Compose `BasicTextField` triggers expensive `TextLayoutResult` recompositions on 15,000+ word `AnnotatedString`s and has historically had IME composition edge cases with Indic scripts (Tamil உயிர்மெய் vowel reordering in Gboard).
  - Native `AppCompatEditText` uses Android's hardware-accelerated `DynamicLayout` + HarfBuzz Tamil text shaper, while background `Dispatchers.Default` coroutines run O(N) `TamilTextMetrics.analyze()` and debounced transactional Room writes.

## Phase 09 — Pure-Kotlin Standards-Compliant Export Architecture
- **DOCX:** Direct OOXML ZIP assembly (`[Content_Types].xml`, `_rels/.rels`, `word/document.xml`, `word/styles.xml`, `word/header1.xml`, `word/footer1.xml`) avoiding Apache POI Android compatibility crashes.
- **PDF:** Native Android `PdfDocument` + `StaticLayout.Builder` producing selectable UTF-8 vector text with HarfBuzz Tamil shaping, page margins, running headers/footers, page numbers, and optional bottom-right author logo.
- **EPUB 3:** Spec-compliant ZIP with uncompressed `STORED` `mimetype` first, `META-INF/container.xml`, `OEBPS/content.opf`, `OEBPS/nav.xhtml`, `OEBPS/styles.css`, and UTF-8 XHTML chapters.

## Phase 13–16 — Verification & Build Pipeline
- Automated JUnit 4 suite included (`TamilTextMetricsTest` with 30,000+ word Tamil/English stress test; `ExportFormatValidationTest` verifying DOCX OOXML & EPUB 3 structure and zero Tamil character loss).
- GitHub Actions CI (`.github/workflows/build-apk.yml`) automates unit testing and installable APK compilation using JDK 17 + Gradle 8.7.
