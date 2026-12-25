# TWAS Prompt Manager

A free, offline prompt library for translators, reviewers and prompt engineers. It is one HTML file: no install, no account and no server.

![TWAS Prompt Manager editor](docs/screenshot.png)

## Start

1. Download `index.html`.
2. Double-click it. It opens in Chrome, Edge or Firefox.

## What it does

- Organises prompts in folders, with tags, stars, templates and trash
- Edits Markdown and plain text, with live preview, version history and diff
- Supports right-to-left text, and search that treats Arabic letter variants (أ/إ/آ/ا, ى/ي, ة/ه) as the same
- Fills in `{{variables}}` and compiles the final prompt
- Checks prompt quality locally, with no AI key needed
- Keeps a library of reusable snippets, including translation briefs and an Arabic QA checklist
- Imports and exports TXT, MD, JSON and ZIP
- Optionally connects to Gemini, OpenAI, OpenRouter, Azure OpenAI or any OpenAI-compatible endpoint, using your own key

See the [user guide](docs/USER_GUIDE.md) for details.

## Privacy

Prompts are stored in your own browser (IndexedDB). There is no analytics or tracking. Text leaves your computer only when you run an AI feature, and it goes to the provider you chose.

API keys can be kept for the session only, encrypted with a passphrase, or saved as plain text in the browser. Use one of the first two on a shared computer. Library exports and settings backups do not contain saved keys.

## Contributing

Bug reports, ideas, translations and pull requests are welcome. The whole app is in `index.html`, with no build step: edit it, open it in a browser and test. Please keep it dependency-free.

## Licence

Copyright (C) 2026 Sameh Ragab. Released under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only).

The TWAS name and logo are not covered by this licence. If you publish a modified version, please use a different name and logo. Other TWAS products are separate and are not part of this repository.
