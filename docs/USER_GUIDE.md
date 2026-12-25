# TWAS Prompt Manager — Standalone Edition
### Complete User Guide

**File to open:** `index.html`
**Runs:** entirely offline, in your browser, from a single file — no install, no account, no server.

---

## 1. What you got

This is a full rebuild of the TWAS Prompt Manager C# desktop app as **one self-contained HTML file**. Every module from the original app — folder tree, prompt editor, Starred/Recent/Templates/Trash, AI Assistant, Settings, Help — has a working browser-native equivalent, plus a set of new features (Prompt QA linter, Snippets library, Test Playground, prompt Variables, version history with diff, a command palette, and an onboarding wizard).

Your data (folders, prompts, tags, snippets, settings, version history) is stored locally in your browser using **IndexedDB**. Nothing is uploaded anywhere. AI features are entirely optional and only activate once you add a provider key in Settings.

## 2. Opening the app

- **Locally:** double-click `index.html`. It opens in your default browser and works fully offline (AI calls need internet).
- **On Cloudflare Pages (or any static host):** upload `index.html`. No build step, no server code needed.
- Works in current versions of Chrome, Edge, and Firefox. Some advanced features (local folder sync, and the fastest ZIP decompression path) work best in Chrome/Edge, with graceful fallbacks everywhere else.

## 3. The five-minute tour

1. Open the **Prompts** view (left rail). A starter folder ("My Prompts") and a Welcome prompt are already there.
2. Click **+ New** (or `Ctrl+N`) to create your first prompt. Name it with `.md` for Markdown formatting or `.txt` for plain text.
3. Write in the editor. Use the toolbar for bold, italic, underline, code, lists, headings, quote blocks, `{{variables}}`, and role blocks.
4. Press `Ctrl+S` to save — this also stores a version snapshot you can restore or diff later.
5. Click **▤ Panel** to open the right-hand assistant panel: **Metadata**, **Variables**, **Quick QA**, and **Snippets**.
6. Optional: go to **Settings → AI Providers**, paste an API key, click **Test Connection**, then try **AI Prompt Lab**.

An onboarding wizard walks through this automatically the first time you open the app — skip it any time.

## 4. Left rail — every view

| Section | Views |
|---|---|
| Main | Dashboard, Prompts, Starred, Recent, Templates, Trash |
| Tools | AI Prompt Lab, Snippets, Prompt QA, Test Playground |
| System | Import / Export, Settings, Help, About |

- **Dashboard** — totals, tag breakdown, longest prompts, recently edited.
- **Prompts** — the folder tree + list + editor workspace.
- **Starred** — every prompt you've marked with ☆, across all folders.
- **Recent** — toggle between "recently modified" and "recently opened."
- **Templates** — prompts tagged `template` or stored under a `Templates` folder; clone one to start fast.
- **Trash** — soft-deleted prompts and folders; restore or delete forever, or empty the whole bin.
- **AI Prompt Lab** — Generator, Improver, Critic, Refine/Summarize/Extract, Compare Models, and a 5-item generation History.
- **Snippets** — a reusable block library (role statements, output-format instructions, QA checklists, translation briefs, terminology notes, JSON/Markdown output instructions) — fully editable.
- **Prompt QA** — a free, local, instant quality checklist (no AI key needed), plus a one-click **Improve with AI** hand-off.
- **Test Playground** — run the open prompt with sample input against a real provider and save results as test cases.
- **Import / Export** — bring files in, send your library out, reset the app.
- **Settings** — Storage, AI Providers, Model Catalog, Appearance (5 themes), Behavior.
- **Help** — the same guide you're reading now, built into the app with jump-to-section navigation.
- **About** — version and credit info.

## 5. The editor, in detail

- Line numbers, word wrap toggle, dirty/unsaved indicator, live word & token counts.
- **Edit / Split / Preview** modes for the Markdown renderer.
- Toolbar: Bold, Italic, Underline, inline code, code block, bullet list, numbered list, heading, quote, insert `{{variable}}`, insert System/User/Assistant block, Find & Replace (scoped to the open prompt), copy, and **Versions** (history + diff + restore).
- **RTL** button flips the editor and preview to right-to-left for Arabic content.
- A lightweight draft auto-saves every 20 seconds by default (configurable in Settings → Behavior); a full version snapshot is created only when you click **Save**.

## 6. Prompt Variables

Write `{{client_name}}`-style placeholders anywhere in a prompt. Open the **Variables** tab in the right panel to see every detected variable, fill in values, **Compile Prompt**, then **Copy** or **Run with AI**.

## 7. Search

The top search box filters whatever list you're viewing. Click **⚙ Modes** for:
- **Smart** (all words, any order), **Exact phrase**, **Whole word**, or **Regex** (invalid patterns just return zero results, never a crash).
- Scope: everything, filename only, tags only, content only, or folder path only.
- Case sensitivity toggle and Arabic/English normalization (treats أ/إ/آ/ا, ى/ي, ة/ه as equivalent).

## 8. AI setup

Go to **Settings → AI Providers**. Supported: **Gemini**, **OpenAI/ChatGPT**, **OpenRouter**, **Azure OpenAI**, and any **Custom OpenAI-compatible endpoint**. For each:

1. Paste the API key.
2. Pick a model from the catalog, or type a custom model id.
3. Choose a **key storage mode** (see security section below).
4. Click **Test Connection**.
5. Mark one provider **Use as default**.

**Azure** needs an Endpoint URL and Deployment Name. **Vertex AI** is intentionally limited to a proxy-endpoint field — a static HTML page cannot safely hold a Google service-account key, so direct Vertex calls are not offered; point it at a small proxy you control if you need Vertex.

The **Model Catalog** (Settings → Model Catalog) is fully editable: add custom models, hide/unhide, edit labels and tiers, reset to defaults, or export/import the catalog as JSON.

### API key safety — three modes, your choice

| Mode | Where it lives | Best for |
|---|---|---|
| Session only | Memory only, gone when you close the tab | Shared or public machines |
| Remember locally | Plain text in this browser's IndexedDB | Your own private device |
| Encrypted local vault | AES-GCM encrypted, protected by a passphrase (WebCrypto + PBKDF2), never stored or transmitted | Extra protection on a shared device |

Keys are only ever sent directly to the provider's official endpoint — never anywhere else.

## 9. Import & Export

- **Import:** drag files onto the drop zone or click it. Accepts `.txt`, `.md`, `.json`, `.twaspm` (full library pack), and `.zip` bundles (including ones compressed with normal DEFLATE compression, decoded using your browser's native decompression when available).
- **Export:** selected prompts (single file or ZIP), the whole library as a readable `.twaspm` JSON file, the whole library as a portable `.twaspm.zip`, or a Settings backup JSON.
- **Reset App** (Import/Export → Reset) permanently erases local data after a confirmation — export a backup first.

## 10. Themes

Settings → Appearance: **TWAS Midnight** (default dark glass + gold), **UN Blue**, **Gold Executive**, **Light Professional**, and **High Contrast** for accessibility. Switch any time — nothing is lost.

## 11. Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+N` | New prompt |
| `Ctrl+D` | Duplicate prompt |
| `Ctrl+S` | Save prompt |
| `Delete` | Move selected item to Trash |
| `F2` | Rename selected prompt |
| `Ctrl+F` | Focus search |
| `Ctrl+K` | Command palette |
| `Ctrl+Shift+E` | Export library |
| `Ctrl+Shift+I` | Import library |
| `F1` | Open Help |
| `Esc` | Close modal / palette |

## 12. Browser limitations (handled honestly)

| Desktop feature | Browser equivalent |
|---|---|
| FileSystemWatcher | Internal library auto-refresh + optional folder-sync refresh |
| Windows Recycle Bin | In-app Trash with restore / permanent delete |
| Native file dialogs | Browser file picker + drag-and-drop |
| AvalonEdit | Custom line-numbered textarea + Markdown preview |
| Real folder root on disk | IndexedDB library + optional File System Access API folder connection (Chrome/Edge only; falls back to Import/Export elsewhere) |

## 13. Troubleshooting

- **Library disappeared:** you may be in a private/incognito window, or cleared site data. Restore from your latest export.
- **AI request fails:** check the exact message — missing key, wrong endpoint, wrong model, rate limit, or CORS block are all reported in plain language, with raw details in a collapsible "Technical details" panel.
- **Regex search returns nothing:** the pattern is likely invalid — fix the regex syntax.
- **Imported ZIP found nothing:** it must contain `.txt`, `.md`, `.json`, or `.twaspm` files; anything else inside is skipped and reported in the import summary.

## 14. Notes on this build

- No React/Vue/Angular, no build tools, no external CDNs, no external CSS/JS/image files — everything is inline in the one HTML file, as required.
- The ZIP reader/writer and the encrypted vault are implemented directly with browser-native APIs (`CompressionStream`/`DecompressionStream`, `crypto.subtle`) rather than any third-party library.
- The logo and all icons are inline SVG (vector), so there is no embedded PNG dependency.

Enjoy the workspace — and remember, everything here is yours: exportable, portable, and never locked in.
