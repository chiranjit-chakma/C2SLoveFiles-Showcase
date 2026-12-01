# C2S · C2SLoveFiles

**A document workspace for conversion, PDF tools and offline processing.**

[Open the web app](https://c2slovefiles.web.app/) · [Product overview](docs/PRODUCT.md) · [Architecture](docs/ARCHITECTURE.md) · [Developer profile](https://github.com/chiranjit-chakma)

C2S brings mixed files into one workflow: upload, select, choose an operation, review the processing plan and download the results. It combines browser processing with a Windows desktop application and a local Python service for operations that require native document engines.

## Current release

The public application was refreshed in December 2026 with a warmer, document-focused identity: parchment surfaces, deep evergreen actions, bundled IBM Plex typography, a larger upload area, clearer mobile controls and simplified administration screens.

- **Live:** [c2slovefiles.web.app](https://c2slovefiles.web.app/)
- **Public availability:** browser-supported workflows run locally in the browser.
- **Not publicly deployed:** native Office, OCR, PDF/A and other server-dependent engines. The public site does not contain a FastAPI processing backend.

## Screenshots

| Workspace | Mobile |
|---|---|
| ![Desktop workspace](docs/screenshots/workspace-desktop.png) | ![Mobile workspace](docs/screenshots/workspace-mobile.png) |

| Tools library | Settings |
|---|---|
| ![Tools library](docs/screenshots/tools.png) | ![Settings](docs/screenshots/settings.png) |

| Convert + Merge results | Dark theme |
|---|---|
| ![Convert and merge results](docs/screenshots/convert-merge-results.png) | ![Dark theme](docs/screenshots/dark-theme.png) |

## What the project does

- Converts supported document, spreadsheet, presentation, image and text formats.
- Organizes, merges, splits, rotates and annotates PDFs, with previews and explicit processing options.
- Supports conversion followed by merging, merging by file type and custom groups of operations.
- Produces individual downloads and ZIP batches while reporting each operation's result.
- Provides camera scanning, responsive layouts, themes and an installable web interface.
- Uses local engines for supported advanced document, OCR and validation operations.

Supported outputs depend on the selected input, processing mode and available engine. The interface presents compatibility and limitations before execution.

## Engineering focus

| Area | Approach |
|---|---|
| Frontend | React, TypeScript and Vite |
| Browser document processing | PDF and Office libraries, PDFium and local file processing |
| Local service | Python and FastAPI with format-specific processors |
| Windows application | Electron and a packaged native processing engine |
| Testing | Vitest, Playwright, pytest and independent output parsing |
| Web hosting | Firebase Hosting and an installable web application |

The shared capability registry connects tool discovery, compatibility checks and execution planning. Tests inspect generated documents as well as interface behavior; a successful request alone is insufficient to establish a valid conversion.

## Verification highlights

- 1,023 frontend unit tests passing.
- All 123 declared local conversion routes exercised in a real browser with real fixtures and independent output checks.
- All 44 declared local processing routes exercised in a real browser.
- 251 backend tool/security tests passing, plus curated API, batch-limit and admin suites.
- Live production checks for image conversion, PDF merge, mixed Convert + Merge, failure isolation, installable manifest and accessibility (axe: zero reported violations at desktop and mobile).

These results describe the tested build and local engines. They do not establish a publicly deployed native processing service.

## Architecture at a glance

```mermaid
flowchart LR
  A[Files and camera input] --> B[Selection and processing plan]
  B --> C[Browser processing]
  B --> D[Windows or local native engine]
  C --> E[Validated outputs]
  D --> E
  E --> F[Individual downloads or ZIP]
```

## Current scope

The public website and local/desktop implementations represent different deployment surfaces. Browser-supported workflows can run locally in the browser. Native Office, OCR and validation workflows require the appropriate local or packaged engines. A public native processing backend and paid AI integrations are not claimed as available.

Document conversion can change layout or content representation, depending on the format and operation. Compatibility messages, output previews and validation support informed use; the project does not promise lossless conversion for every file.

## About this repository

This is a documentation-only showcase. Application source, configuration, private records, test fixtures and complete recovery archives are maintained separately in a private repository. This public repository is intended for a technical overview and portfolio review.

Created and maintained by [Chiranjit Chakma](https://github.com/chiranjit-chakma).
