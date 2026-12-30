# Copilot Instructions for Sherif Search

## Project Overview

Sherif Search is a **discontinued** Windows desktop application built in **Borland Delphi 7** (Object Pascal) around 2013–2014. It is preserved as a historical reference. The application automates web searches across six search engines to harvest and deduplicate URLs, and brute forces admin directory paths on target websites. It was designed as a penetration testing reconnaissance tool for educational purposes.

**Language:** Object Pascal (Borland Delphi 7) | **Status:** Discontinued | **Version:** 2.0

## Repository Structure

```
sherif-search/
├── .changes/unreleased/          # chlog changelog fragments
├── .github/
│   ├── CODEOWNERS                # Code owners for every path
│   ├── copilot-instructions.md   # This file
│   ├── skills/code-review/       # Repository code-review skill
│   └── workflows/                # PR checks, Claude review and mention
├── Imgs/
│   └── Icon.ico                  # Application icon (magnifying glass)
├── .gitignore                    # Generated pipelines block + Java/Maven template; does not exclude Delphi build output
├── AGENTS.md                     # Shared coding-agent guidance (companion to this file)
├── CHANGELOG.md                  # Release history (generated from chlog fragments)
├── CLAUDE.md                     # Imports AGENTS.md for Claude Code
├── Clear.bat                     # Cleans Delphi build artifacts (*.dcu, *.opt, *.dsm, etc.)
├── CONTRIBUTING.md               # Historical build information
├── LICENSE                       # GNU GPL v3.0
├── README.md                     # Project documentation
├── SS.dpr                        # Delphi project file — entry point, sets title "Sherif Search"
├── SS.res                        # Compiled resource file (application icon)
├── USS.dfm                       # Form definition (643×643, fixed border, custom icon)
└── USS.pas                       # Main unit (~1100 lines) with all application logic
```

### Key Source Files

- **`SS.dpr`** — The Delphi project file. Initializes the VCL application, sets the title, and creates `TForm1` from `USS.pas`.
- **`USS.pas`** — All application logic in a single unit. Key routines:
  - `CheckConexao` — internet connectivity check via `InternetGetConnectedState` (WinINet)
  - `CheckRButton` — detects which search engine radio button is active
  - `CheckUrl` — HTTP status code retrieval via `InternetOpenUrl` / `HttpQueryInfo`
  - `ThreadSearch` — threaded multi-engine search with engine-specific URL construction
  - `IPrsrAnchor` — `TIEParser` callback for extracting `<a href>` anchors from HTML
  - `btnscanClick` — admin directory brute-force scanner
  - `Concat` — Indy `TIdHTTP.Get` per admin path; classifies the HTTP status via `CheckUrl` only when the GET raises
  - `SaveListViewToFile` — binary serialisation of ListView data
  - String list CRUD handlers (Add / Modify / Remove / Clear / Save / Load)
- **`USS.dfm`** — Delphi Form Definition: describes all visual components, positions, and properties.
- **`Clear.bat`** — Deletes Delphi intermediate build artifacts from the project directory.

## Technology Stack

| Component         | Technology                                                                 |
|-------------------|----------------------------------------------------------------------------|
| Language          | Object Pascal                                                              |
| IDE               | Borland Delphi 7 (compatible: Embarcadero RAD Studio)                     |
| UI framework      | VCL (Visual Component Library)                                             |
| HTML parsing      | `TIEParser` — Internet Explorer COM-based HTML parser component           |
| HTTP client       | `TIdHTTP` (Indy) with 2-second read timeout                               |
| Network/HTTP      | WinINet API (`InternetGetConnectedState`, `InternetOpenUrl`, `HttpQueryInfo`) |
| Threading         | Windows API `CreateThread`                                                 |
| XP theming        | `TXPManifest` component                                                    |
| File I/O          | `TListBox.Items.SaveToFile` / `LoadFromFile`, `TFileStream` (ListView)    |

## Build Instructions

> **Prerequisite:** Borland Delphi 7 or a compatible Embarcadero RAD Studio installation on Windows with the `IEParser` and `Indy` component packages installed.

1. Open `SS.dpr` in Borland Delphi 7 (or compatible IDE).
2. Ensure the `IEParser` and `Indy` component packages are installed in the IDE.
3. Compile the project with **Ctrl+F9** (or Project → Compile).
4. Run `SS.exe` on a Windows machine with an internet connection.

### Cleaning Build Artifacts

Run `Clear.bat` to remove Delphi intermediate files (`*.dcu`, `*.opt`, `*.dsm`, `*.dsk`, `*.cfg`, `*.ddp`, `*.dof`, etc.) from the project directory.

## Architecture and Design Patterns

- **Single-form, single-unit architecture** — all logic lives in `USS.pas` / `TForm1`. There are no separate data layers, service classes, or unit tests.
- **Event-driven VCL** — UI behaviour is driven by Delphi component event handlers (e.g. `btnpesquisarClick`, `btnscanClick`, radio button `OnClick`).
- **Threaded search via `CreateThread`** — search operations run on a background Windows thread to keep the UI responsive; a cancel button sets a shared flag to abort.
- **Callback-based HTML parsing** — `TIEParser` fires an `OnAnchor` event (`IPrsrAnchor`) for each `<a>` tag found; the callback appends deduplicated URLs to the result list.
- **Engine-specific URL construction** — each radio button maps to a hardcoded URL template for Google, Yahoo, Bing, Baidu, Lycos, or Amfibi.

## Features

### Multi-Engine Search (Search Tab)
- Six search engine backends with engine-specific URL and parameter handling.
- Domain and language filter dropdowns; page-range spin edits.
- Batch search over multiple query strings with URL deduplication and engine-domain filtering.
- Optional subdomain stripping (trim to base domain).

### Admin Directory Scanner (Admin Tab)
- Brute forces a configurable wordlist of admin paths against a target URL.
- Detects HTTP 200–206 (accessible), 300–307 (redirect), 401 (auth required), 404 (not found).
- Results displayed in a `TListView` with URL and status columns; progress bars track progress.

### String List Management
- Right-click context menus on list boxes for Add / Modify / Remove / Clear / Load / Save.
- Persists lists to plain-text files.

## CI/CD Pipeline

There is **no automated build or deployment pipeline**. The project is discontinued and compiled manually in the Delphi IDE on Windows. Three GitHub Actions workflows call shared reusable workflows in `rios0rios0/pipelines`: `.github/workflows/checks.yaml` runs the `code-check > quality:basic-checks` gate (rebase status and the changelog rule) on pull requests, while `.github/workflows/claude-review.yaml` and `.github/workflows/claude-mention.yaml` provide automated code review and `@claude` mention responses and need the `CLAUDE_CODE_OAUTH_TOKEN` secret.

## Development Workflow

Since this project is discontinued, the typical workflow for any historical reference or archival changes is:

1. Edit `.pas` or `.dfm` files directly in Borland Delphi 7.
2. Compile and test manually on a Windows machine.
3. Run `Clear.bat` to remove build artifacts before committing.
4. Do **not** commit compiled artifacts (`*.exe`, `*.dcu`, `*.opt`, etc.); `.gitignore` does not exclude them.

## Coding Conventions

- **Object Pascal style** — match the existing style of `USS.pas` rather than general Delphi naming rules: component names keep their short type prefixes and original casing (`btnpesquisar`, `BBtnCancel1`, `MniOpen`, `Rb1`), and handlers are named after them (`btnpesquisarClick`).
- **Encoding** — `USS.pas` is Windows-1252, not UTF-8; a UTF-8 rewrite corrupts every accented Portuguese literal. `USS.dfm` is ASCII and escapes non-ASCII as `#nnn`; keep that form.
- **Single-unit design** — all form logic stays in `USS.pas`; avoid splitting into multiple units unless absolutely necessary.
- **Portuguese identifiers** — many variable names and UI labels are in Portuguese (e.g. `btnpesquisar`, `grpmecanismo`, `lblpaginainicial`). Preserve this convention for consistency.
- **No external dependencies beyond Delphi 7 standard library, IEParser, and Indy** — do not introduce new component packages.

## Common Tasks

| Task                          | How to do it                                                      |
|-------------------------------|-------------------------------------------------------------------|
| Build the project             | Open `SS.dpr` in Delphi 7, press **Ctrl+F9**                     |
| Clean build artifacts         | Run `Clear.bat` in the project root                              |
| Add a new search engine       | Add an `Rb<N>` radio button in `USS.dfm` (with an `OnClick` that sets filter visibility) and a matching `case Op` branch in `ThreadSearch`; `CheckRButton` needs no change |
| Add new admin paths           | Add entries to the admin path list box at runtime via right-click |
| Open a result in browser      | Right-click a URL in the results list and choose open (`MniOpenClick`) |

## Troubleshooting

- **"IEParser component not found"** — install the `TIEParser` package in the Delphi IDE component palette.
- **"Indy components not found"** — install the Indy 9/10 component package compatible with Delphi 7.
- **No results returned** — the target search engine may have changed its HTML structure since 2013. The URL construction and anchor extraction are hardcoded for the engines' layouts at that time.
- **Admin scan hangs** — check internet connectivity; `CheckConexao` validates the network before operations begin.

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
