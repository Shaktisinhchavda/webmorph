# WebMorph

**Load a website, click an element, describe the change in plain English, and watch it apply live.**

WebMorph is a visual web editor. A headless browser fetches the page, an injected script makes every element selectable, and an LLM (Gemini, or a local Ollama model) turns your instruction into a small JSON style patch that is applied to the element in place.

**[Watch the demo on Loom](https://www.loom.com/share/1d670064aac8491b9cfa64da4ff12e0c)**

## Why it's interesting

- **Patches, not HTML rewrites.** The model returns `{"style": "...", "text": "...", "attrs": {...}}` instead of a rewritten element. The frontend applies each field separately: `el.style.setProperty()` for CSS, a `TreeWalker` for text nodes, `setAttribute()` for attributes. SVG paths and nested children are never regenerated, so they cannot be corrupted by the model, and the output stays a few hundred tokens.
- **Prompt trimming before the model sees anything.** SVG path data longer than 30 characters is replaced with `d="..."`, `data-*` attributes are dropped, class lists are cut to five classes, and the element HTML is capped at 1,500 characters. Only non-default computed styles are sent.
- **Click resolution that matches intent.** Clicking an SVG `path` bubbles up to the `<svg>`, and then to its parent button or link if there is one. Clicking a tiny or empty element walks up to three ancestors to find a meaningful one.
- **A sandboxed copy of the page.** Playwright renders the page (network idle plus a 1 s settle), the backend strips the site's own `<script>` and `<noscript>` tags, injects a `<base href>` so relative assets still load, and inlines `inject.js`, which tags nodes and talks to the editor over `postMessage`.
- **Two providers, one code path.** If `GEMINI_API_KEY` is set, Gemini is called with `responseMimeType: application/json` and retried with exponential backoff (1 s, 2 s) on 429/503. Otherwise the same prompt goes to Ollama. A tolerant parser strips code fences and extracts the first JSON object if the model adds prose.

## Architecture

```mermaid
flowchart LR
    subgraph FE["Frontend: Next.js :3000"]
        UI["Editor page<br/>Inspector, Prompt, History"] <-->|postMessage| IF["iframe (srcDoc)<br/>inject.js"]
        UI --- ST[(Zustand store<br/>selection + history)]
    end
    subgraph BE["Backend: FastAPI :8000"]
        AN["POST /analyze"] --> PW["Playwright<br/>Chromium, headless"]
        MO["POST /modify"] --> LLM{"GEMINI_API_KEY set?"}
        LLM -->|yes| GM["Gemini REST API"]
        LLM -->|no| OL["Ollama /api/chat"]
    end
    UI -->|"/api/backend/analyze (Next.js rewrite)"| AN
    UI -->|"direct call to :8000/modify"| MO
    PW -->|"HTML with scripts stripped,<br/>base href + inject.js"| UI
    MO -->|"JSON patch"| UI
```

Flow: paste a URL, the backend returns prepared HTML, the editor renders it in an iframe, you click an element, `inject.js` sends its metadata (outer HTML, key computed styles, box model, accessibility info, parent context), you type an instruction, `/modify` returns a patch, and the editor posts it back into the iframe.

## Features

- Hover highlighting and click-to-select, with an inspector showing box model, accessibility info, computed styles and raw HTML
- `Shift+Click` to add elements to a selection set (instructions currently apply to the most recently selected element)
- Undo, redo (`Ctrl+Z` / `Ctrl+Y`) and regenerate the last instruction
- "Copy Diff" exports the change log to the clipboard
- Built-in demo page at `http://localhost:3000/demo.html` for testing without loading external sites

## Quickstart

### Prerequisites

- Node.js 18+
- Python 3.10+
- A Gemini API key from [aistudio.google.com](https://aistudio.google.com/apikey), or [Ollama](https://ollama.com/) for fully local use

### 1. Backend

The backend reads configuration from environment variables only (it does not load a `.env` file), so export them in the shell that runs uvicorn.

```bash
cd backend
export GEMINI_API_KEY="your-key-here"
export GEMINI_MODEL="gemini-2.0-flash"    # optional

# with uv
uv run --with-requirements requirements.txt uvicorn main:app --reload --port 8000

# or with pip
pip install -r requirements.txt
playwright install chromium
uvicorn main:app --reload --port 8000
```

<details>
<summary><strong>PowerShell (Windows)</strong></summary>

```powershell
cd backend
$env:GEMINI_API_KEY="your-key-here"
$env:GEMINI_MODEL="gemini-2.0-flash"
uv run --with-requirements requirements.txt uvicorn main:app --reload --port 8000
```

On Windows the backend forces the Proactor event loop and runs Playwright's sync API in a thread pool, which avoids the `NotImplementedError` Playwright otherwise hits under `uvicorn --reload`.
</details>

<details>
<summary><strong>Local only, with Ollama</strong></summary>

If `GEMINI_API_KEY` is not set, every request goes to Ollama:

```bash
ollama pull qwen2.5:7b
ollama serve
cd backend
uv run --with-requirements requirements.txt uvicorn main:app --reload --port 8000
```
</details>

If you use the `uv run` path, Playwright's browser binaries still need to be installed once (`uv run --with playwright playwright install chromium`).

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The backend's CORS policy allows only `http://localhost:3000`.

### Environment variables

| Variable | Default | Purpose |
|----------|---------|---------|
| `GEMINI_API_KEY` | unset | Enables Gemini. When unset, Ollama is used |
| `GEMINI_MODEL` | `gemini-2.0-flash` | Gemini model name |
| `OLLAMA_BASE_URL` | `http://localhost:11434` | Ollama endpoint |
| `OLLAMA_MODEL` | `qwen2.5:7b` | Ollama model |

## Project structure

```
webmorph/
├── backend/
│   ├── main.py               # FastAPI: /health, /analyze, /modify, /ws
│   ├── services/
│   │   ├── browser.py        # Playwright fetch + HTML preparation
│   │   └── llm.py            # prompt, Gemini/Ollama calls, patch parsing
│   ├── models/schemas.py     # request/response models
│   └── requirements.txt
└── frontend/
    ├── public/
    │   ├── inject.js         # in-iframe engine: ids, selection, metadata, patch apply
    │   └── demo.html
    └── src/
        ├── app/              # landing page and /editor workspace
        ├── components/       # Toolbar, WebsiteRenderer, OverlayLayer, InspectorPanel,
        │                     # PromptEditor, HistoryControls
        ├── store/useEditorStore.js
        └── lib/api.js        # REST client (ws.js exists but is not wired in yet)
```

## Limitations

- **Edits are not persisted.** Changes live in the iframe copy only; there is no save or export of the modified page yet. "Copy Diff" exports a text change log.
- **Scripts are removed.** The editor shows a static snapshot, so pages that build their UI entirely in client-side JavaScript after load may render incompletely. Pages that block headless Chromium will fail to load.
- **Undo restores a snapshot.** Undo swaps the element back to the outer HTML captured at selection time. Because SVG path data is shortened in that snapshot, undoing a change on an element that contains a complex SVG can blank the icon.
- **Multi-select is visual only.** A batch instruction across several selected elements is not implemented yet.
- **Single-user, local tool.** The backend fetches any URL it is given, and the Gemini key is passed as a query parameter by the REST call. Do not expose the backend publicly as-is.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js 16, React 19, Zustand, Tailwind CSS 4 |
| Backend | FastAPI, Playwright (Chromium), HTTPX, Pydantic |
| AI | Google Gemini (REST) or Ollama (local) |
| Messaging | REST, `postMessage` between editor and iframe |

## License

MIT
