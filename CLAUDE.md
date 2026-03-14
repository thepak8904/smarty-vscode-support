# CLAUDE.md — Smarty VSCode Support Extension

This file provides AI assistants with a comprehensive overview of the codebase, development workflows, and conventions to follow when working on this project.

---

## Project Overview

**Smarty VSCode Support** is a Visual Studio Code extension that provides rich IDE features for [Smarty template](https://smarty.net) files (`.tpl`). It supports both `{...}` and `{{...}}` Smarty delimiters and implements the [Language Server Protocol (LSP)](https://microsoft.github.io/language-server-protocol/) to power its features.

- **Extension ID**: `aswinkumar863.smarty-template-support`
- **Min VSCode Version**: 1.43.0
- **Current Version**: 2.0.0
- **Platforms**: Desktop (Node.js) and Web (browser)

---

## Architecture

The project follows the standard VSCode LSP client-server architecture, split into two npm workspaces:

```
client/   ← VSCode Extension Host (UI, decorations, formatting)
server/   ← Language Server (completions, folding, diagnostics, etc.)
```

### Client (`client/src/`)

Runs in the VSCode Extension Host. Responsible for:
- Activating the extension (`extension.ts`)
- Creating and starting the language client (`client.ts`)
- Registering document providers (formatter, links, hover)
- Managing decorations/highlighting (`language/decoration.ts`)
- Reading and managing extension settings (`configuration.ts`)

### Server (`server/src/`)

Runs as a separate Node.js process (or browser worker). Responsible for:
- Handling all LSP requests (`htmlServer.ts`)
- Managing multiple language modes for embedded content (`modes/languageModes.ts`)
- Detecting embedded HTML/CSS/JS regions within `.tpl` files (`modes/embeddedSupport.ts`)
- Providing completions, validation, folding, semantic tokens, formatting

### Dual-Platform Support

Both client and server build for two targets:
- **Node.js** (desktop VSCode): `*/dist/node/`
- **Browser** (web VSCode, vscode.dev): `*/dist/browser/`

Webpack configs handle the split: `extension.webpack.config.js` (Node) and `extension-browser.webpack.config.js` (browser).

---

## Directory Structure

```
smarty-vscode-support/
├── client/
│   ├── src/
│   │   ├── extension.ts            # Entry point: activate/deactivate
│   │   ├── client.ts               # LSP client factory
│   │   ├── configuration.ts        # Settings reader (exports CONFIG)
│   │   ├── constants.ts            # LANGUAGE_ID, command names
│   │   ├── interfaces.ts           # Shared TypeScript interfaces
│   │   ├── utils.ts                # Utility functions
│   │   └── language/
│   │       ├── formatter.ts        # Document formatting (delegates to beautify)
│   │       ├── decoration.ts       # Tag highlight decoration
│   │       ├── hover.ts            # Hover documentation provider
│   │       ├── documentLink.ts     # {include} navigation links
│   │       ├── beautify.ts         # BeautifySmarty class
│   │       └── configuration.ts   # Language config provider
│   ├── package.json
│   └── tsconfig.json
│
├── server/
│   ├── src/
│   │   ├── htmlServer.ts           # Main LSP server (~300 LOC)
│   │   ├── customData.ts           # Custom HTML data providers
│   │   ├── languageModelCache.ts   # Parsed model caching
│   │   ├── requests.ts             # File system request types
│   │   ├── node/
│   │   │   ├── htmlServerMain.ts   # Node.js server entry point
│   │   │   └── nodeFs.ts           # Node.js fs provider
│   │   ├── browser/
│   │   │   └── htmlServerMain.ts   # Browser server entry point
│   │   ├── modes/
│   │   │   ├── languageModes.ts    # LanguageMode interface + mode factory
│   │   │   ├── embeddedSupport.ts  # Mixed-language region detection
│   │   │   ├── htmlMode.ts         # HTML language mode
│   │   │   ├── cssMode.ts          # CSS language mode
│   │   │   ├── javascriptMode.ts   # JS/TS language mode
│   │   │   ├── formatting.ts       # Formatting orchestration
│   │   │   ├── htmlFolding.ts      # Folding range provider
│   │   │   ├── semanticTokens.ts   # Semantic token provider
│   │   │   └── selectionRanges.ts  # Selection range provider
│   │   ├── utils/
│   │   │   ├── validation.ts       # Diagnostic generation
│   │   │   ├── documentContext.ts  # Document context helpers
│   │   │   ├── strings.ts          # String utilities
│   │   │   ├── arrays.ts           # Array utilities
│   │   │   ├── positions.ts        # Position utilities
│   │   │   └── runner.ts           # Error handling wrapper
│   │   └── test/                   # Mocha unit tests
│   │       ├── *.test.ts
│   │       └── fixtures/           # Input/expected test fixtures
│   ├── package.json
│   └── tsconfig.json
│
├── syntaxes/
│   └── smarty.tmLanguage.json      # TextMate grammar for syntax highlighting
├── snippets/
│   └── snippets.json               # Code snippets for Smarty constructs
├── language-configuration.json     # Bracket pairs, comment syntax, auto-closing
├── package.json                    # Root workspace + extension manifest
├── tsconfig.json                   # Root TS config (project references)
├── tslint.json                     # TSLint rules
├── extension.webpack.config.js     # Webpack for Node.js
└── extension-browser.webpack.config.js  # Webpack for browser
```

---

## Development Setup

### Prerequisites
- Node.js (v14+)
- npm
- VSCode (for running/debugging the extension)

### Install Dependencies

```bash
npm install
# postinstall automatically installs client/ and server/ dependencies
```

### Build

```bash
# Development build (unminified, with source maps)
npm run compile

# Watch mode (rebuilds on changes)
npm run watch

# Production build (minified)
npm run package

# Browser/web build
npm run compile-web
npm run watch-web
npm run package-web
```

Output goes to:
- `client/dist/node/` and `client/dist/browser/`
- `server/dist/node/` and `server/dist/browser/`

### Running & Debugging in VSCode

Use `.vscode/launch.json` configurations:
- **Launch Client** — Starts the extension in a new Extension Development Host window
- **Attach to Server** — Attaches debugger to language server on port 6009
- **Client + Server** — Compound config for full-stack debugging
- **Language Server E2E Test** — Runs E2E tests

The "Launch Client" config runs the `npm: watch` task as a pre-launch task.

---

## Testing

### Server Unit Tests (Mocha)

Tests live in `server/src/test/`. They test the server-side logic directly without VSCode.

```bash
# Compile tests
npm run test-compile

# Run all tests
npm test
# (runs ./scripts/e2e.sh)
```

**Test files:**
| File | Tests |
|------|-------|
| `formatting.test.ts` | Document formatting |
| `completions.test.ts` | Auto-completion |
| `folding.test.ts` | Code folding |
| `embedded.test.ts` | Embedded language detection |
| `semanticTokens.test.ts` | Semantic tokens |
| `selectionRanges.test.ts` | Selection ranges |
| `rename.test.ts` | Symbol renaming |
| `words.test.ts` | Word detection |
| `documentContext.test.ts` | Document context |

**Fixtures**: Test inputs are in `server/src/test/fixtures/inputs/` and expected outputs in `server/src/test/fixtures/expected/`.

When adding new server features, add corresponding tests in `server/src/test/` and fixture files as needed.

---

## Key Conventions

### TypeScript

- **Target**: ES6 / CommonJS modules
- **Strict mode** is not explicitly enabled; follow existing patterns
- TypeScript is compiled via Webpack (using `ts-loader`), not `tsc` directly for output
- `tsc` is only used for type-checking and test compilation (`test-compile`)
- TSLint (`tslint.json`) is used for linting — run manually if needed

### Extension Settings

All user-facing settings are declared in `package.json` under `contributes.configuration`. When adding new settings:
1. Declare them in `package.json` (`contributes.configuration.properties`)
2. Read them in `client/src/configuration.ts` (add to the `CONFIG` export)
3. Use `CONFIG.settingName` throughout client code

### Language ID

The extension registers files with language ID `smarty`. This constant is defined in `client/src/constants.ts` as `LANGUAGE_ID`.

Always use `LANGUAGE_ID` rather than the raw string `'smarty'` in client code.

### Adding Language Features

**Client-side feature** (decorations, document links, formatting):
1. Add a new file in `client/src/language/`
2. Register the provider in `client/src/extension.ts`

**Server-side feature** (completions, diagnostics, hover, folding):
1. Implement the feature in `server/src/modes/` or `server/src/htmlServer.ts`
2. Wire it up in `htmlServer.ts` (the main request handler)
3. Add tests in `server/src/test/`

### Embedded Language Support

The server handles `.tpl` files as mixed-language documents. `modes/embeddedSupport.ts` detects regions of HTML, CSS, and JavaScript embedded in Smarty templates and routes requests to the appropriate language mode. When adding features that need to work across embedded regions, understand `EmbeddedRegion` and `LanguageModes` in `embeddedSupport.ts` and `languageModes.ts`.

### Smarty Delimiters

The extension supports both `{...}` and `{{...}}` delimiter styles. This is configurable via `smarty.highlight.leftDelimiter` and `smarty.highlight.rightDelimiter` settings. Delimiter-sensitive logic (especially in `decoration.ts` and the TextMate grammar) must account for both styles.

### Snippets and Grammar

- **TextMate grammar** (`syntaxes/smarty.tmLanguage.json`): Defines token types for syntax highlighting. Modify this for new Smarty syntax support.
- **Snippets** (`snippets/snippets.json`): Tab-completion snippets. Add new Smarty constructs here following existing patterns.
- **Language config** (`language-configuration.json`): Bracket pairs, comment tokens (`{* *}`), and auto-closing rules.

---

## Extension Manifest (`package.json`)

The root `package.json` is the extension manifest. Key sections:
- `activationEvents`: Extension activates on `onLanguage:smarty`
- `contributes.languages`: Registers `.tpl` extension with `smarty` language ID
- `contributes.grammars`: Points to TextMate grammar
- `contributes.snippets`: Points to snippets file
- `contributes.configuration`: All user-configurable settings
- `contributes.commands`: Registered commands (e.g., highlight toggle)

When adding a new VSCode command, register it in both `package.json` (`contributes.commands`) and `client/src/extension.ts`.

---

## Publishing

```bash
# Build both platforms for release
npm run vscode:prepublish

# Package as .vsix
vsce package

# Publish to marketplace
vsce publish
```

The `.vscodeignore` file excludes source files, node_modules, webpack configs, and source maps from the published package.

---

## Common Pitfalls

- **Don't edit `*/dist/` files** — they are generated by Webpack. Always edit source files in `*/src/`.
- **Run `npm install` at the root**, not inside `client/` or `server/` separately. The `postinstall` script handles workspace installs.
- **Browser vs Node targets**: Features using Node.js APIs (like `fs`) must be restricted to Node builds. The browser entry points (`*/browser/htmlServerMain.ts`) must not use Node-only modules.
- **TSLint not ESLint**: The project uses TSLint (not ESLint). Check `tslint.json` before adding new lint rules.
- **LanguageModelCache**: The server caches parsed document models. If you change how documents are parsed, ensure the cache is invalidated appropriately in `languageModelCache.ts`.
