# NovelPad Pro — Native Android Novel Writing & Book Publishing Studio

**Tagline:** Write. Organize. Create. Publish.

NovelPad Pro is a native Android application (Kotlin, Jetpack Compose, Material Design 3, Room SQLite + FTS4, Coroutines, DataStore, WorkManager, Android Keystore) engineered specifically for long Tamil and English novels, serialized manuscripts, Story Bibles, and offline book publishing.

## Core Architecture Highlights
- **Offline-First Storage:** Room SQLite in Write-Ahead Logging (WAL) mode with transactional saves, FTS4 + Unicode search, version snapshots, and soft-delete Recycle Bin.
- **Long-Text Editor Engine:** Native hardware-accelerated `AppCompatEditText` bridged cleanly into Compose (`AndroidView`) to comfortably handle 12,000–30,000+ words per chapter with zero Compose recomposition freezes and full Gboard Tamil IME / உயிர்மெய் grapheme fidelity.
- **4 Premium Themes:** Light (Soft Ivory), Dark (Deep Charcoal), AMOLED (Pure Black), and Reading (Warm Paper) + customizable accent palettes and Tamil/English UI switching.
- **Genuine Document Export Engine:**
  - Standards-compliant **DOCX** (OOXML ZIP package with Tamil UTF-8, cover page, chapters, page breaks, headers, footers, page numbers)
  - Selectable-text vector **PDF** (Android native HarfBuzz Tamil shaping via `StaticLayout` + `PdfDocument`, A4 / A5 / 6×9 paperback, optional bottom-right author logo)
  - Valid reflowable **EPUB 3** (uncompressed `mimetype`, `content.opf`, `nav.xhtml`, chapter XHTML)
  - **TXT**, **Markdown**, and **SHA-256 Verified ZIP Backups**
- **Privacy & Security:** Salted SHA-256 PIN stored in Android Keystore AES-256 `EncryptedSharedPreferences`, BiometricPrompt unlock, zero ads, zero tracking, zero hardcoded credentials.

## Building Your Installable APK (Zero Coding Required)
See `NovelPad_Pro_Build_Instructions.md` for the 5-minute **GitHub Actions Cloud APK Build** guide (no PC or Android Studio required).
