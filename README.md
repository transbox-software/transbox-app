# Transbox

**A Windows desktop translation toolbox for translators and localization teams.**

[Website](https://www.transbox.top) · [Documentation](https://www.transbox.top/docs) · [Download](https://www.transbox.top/download) · [Releases](https://github.com/transbox-software/transbox-app/releases)

Transbox brings quick, everyday translation and a full CAT-style workflow into one desktop application. Work with a single sentence, a screenshot, an entire document, or a software project's multilingual resources; reuse translation memories and term bases; and let machine translation and an AI assistant help you finish the job. Transbox currently supports Windows 10 and Windows 11.

## Features

### Project translation

- Manage multilingual files as projects, with localization formats including JSON, YAML, PO, Properties, ARB, Android XML, iOS Strings, stringsdict, SRT and XLSX
- Handle documents such as DOCX, XLSX, PPTX, HTML, Markdown, TXT and XML, as well as XLIFF bilingual files
- Edit segment by segment with translation memory matches, term matches, machine translation and an AI assistant in the same editor
- Pre-translate, run batch operations, perform QA checks and export deliverable files

### Quick translation

- **Text translation** — type or paste text with automatic source-language detection; results are cached locally for repeated requests
- **Selection translation** — select text in any application and press a hotkey (Alt+C by default); choose a floating window, follow-along display, or silent mode that inserts the translation at the cursor with Alt+V
- **Screenshot translation** — capture an area with Alt+Z, recognize text with local OCR and translate it immediately
- **Image translation** — turn a JPG or PNG into a translated image, saved next to the original without overwriting it
- **Image analysis** — local OCR, LaMa-based text removal, segment translation and layout editing for image localization
- **History** — search past translations by source text, target text, language pair and engine, with usage statistics

### Translation memories and term bases

- Store, import and export translation memories locally; supported formats include TMX, SDLTM and XLSX for import, and TMX or Excel for export
- Split, merge, deduplicate and full-text search translation memories
- Manage and search terminology, and recognize terms in text against your local term bases
- Build clean sentence pairs from existing source and target files with smart alignment

### AI assistant

- Built-in platform models are ready to use without your own API key; you can also connect any OpenAI-compatible endpoint with a custom key
- Keep multiple conversations with per-session model selection, system prompts and optional conversation history
- Ask about terminology or hard-to-translate passages, polish machine translations, or get help directly inside the project editor

### File utilities

- Split and merge PDF files
- Convert between two-column XLSX and XLIFF bilingual files
- Count words and estimate repetition, translation-memory match rate and new words
- Extract text from images with OCR and check existing bilingual content with QA reports
- Detect incremental changes between file versions and review term usage

### Offline work and plugins

OCR engines, image removal, dictionaries, alignment vectors and the offline translation model are installed as separate plugins. Plugins are versioned independently from the app and can be installed from the official release, from a local ZIP, updated or removed in **Settings → Plugins**. The offline translation model runs locally without an internet connection or credit consumption.

## Getting started

1. Download the latest Windows installer from the [Releases](https://github.com/transbox-software/transbox-app/releases) page or the [download page](https://www.transbox.top/download).
2. Run the installer and follow the setup wizard.
3. On first launch, check the interface language, default target language and translation engines in **Settings**.

For guides on each feature, see the [documentation](https://www.transbox.top/docs).
