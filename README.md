<div align="center">

<a href="#run-it"><picture><source media="(max-width: 640px)" srcset=".github/assets/banner-mobile.svg"><img src=".github/assets/banner.svg" width="100%" alt="AutoFlow AI: draw a multi-agent workflow, run it, then export it as LangGraph code"></picture></a>

<a href="#run-it"><img src=".github/assets/btn-run.svg" width="160" alt="Run it"></a>
<a href="#features"><img src=".github/assets/btn-features.svg" width="160" alt="Features"></a>
<a href="#shortcuts"><img src=".github/assets/btn-shortcuts.svg" width="160" alt="Shortcuts"></a>

A visual editor for AI workflows. Connect triggers, agents, logic and actions on a canvas, watch the data move through them, and take the result away as real code.

<img src="https://img.shields.io/badge/React%2018-161F2D?style=flat-square&logo=react&logoColor=DCE9F7" height="24" alt="React 18"> <img src="https://img.shields.io/badge/Vite%206-161F2D?style=flat-square&logo=vite&logoColor=DCE9F7" height="24" alt="Vite 6"> <img src="https://img.shields.io/badge/LangGraph%20export-161F2D?style=flat-square&logo=langgraph&logoColor=DCE9F7" height="24" alt="LangGraph export"> <img src="https://img.shields.io/badge/JavaScript-161F2D?style=flat-square&logo=javascript&logoColor=DCE9F7" height="24" alt="JavaScript">

</div>

<div align="center">

<img src=".github/assets/demo.webp" width="880" alt="A workflow running in AutoFlow: a demo request is researched, an email is written, then saved to the CRM and sent">

</div>

## How it works

<div align="center">

<a href="#how-it-works"><picture><source media="(max-width: 640px)" srcset=".github/assets/flow-mobile.svg"><img src=".github/assets/flow.svg" width="100%" alt="Draw the workflow, check it for cycles and missing links, run it, debug it, then export it"></picture></a>

</div>

<div align="center">

<img src=".github/assets/numbers-1.svg" width="410" alt="20 node types in four categories. 0 servers needed, because it runs in your browser.">

</div>

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/vedumeena01/aiflow.git
cd aiflow
npm install
npm run dev
```

Open http://localhost:5173. Workflows start in **simulation mode**, so you can run everything without an API key. For live answers, switch to live mode and add your own key for Google Gemini, OpenAI, Groq or another supported provider in the settings.

> [!NOTE]
> Live mode calls the provider directly from your browser. That is fine on your own machine, but don't host it publicly with a key inside.

## Features

| Part | What you can do |
| :-- | :-- |
| **Canvas** | Drag nodes, wire them up, pan, zoom, use the minimap, undo and redo |
| **Nodes** | 4 triggers, 7 agents, 5 logic nodes and 4 actions, including webhooks, RabbitMQ, RAG, routers and human approval |
| **Checks** | Cycles are found with Kahn's algorithm before a run, and the nodes in the loop are marked red |
| **Retry loop** | A loop node scores an answer and retries until it passes or runs out of tries |
| **Debugging** | Set breakpoints, step node by node and inspect each payload |
| **Chat** | Talk to the workflow and see which nodes answered |
| **Export** | Python for LangGraph, TypeScript, or a folder with Docker files |

Three templates are included to start from: a self-correcting agent loop, customer support triage and lead research.

## Shortcuts

| Keys | Action |
| :-- | :-- |
| <kbd>Ctrl</kbd> + <kbd>K</kbd> | Search nodes and commands |
| <kbd>Ctrl</kbd> + <kbd>Z</kbd> / <kbd>Ctrl</kbd> + <kbd>Y</kbd> | Undo and redo |
| <kbd>Ctrl</kbd> + <kbd>S</kbd> | Save |
| <kbd>Ctrl</kbd> + scroll | Zoom |
| <kbd>F10</kbd> | Debugger: next step |
| <kbd>F5</kbd> | Debugger: run to the end |
| <kbd>Esc</kbd> | Debugger: stop |

On a Mac, use <kbd>⌘</kbd> instead of <kbd>Ctrl</kbd>.

<details>
<summary><b>Project layout</b></summary>
<br>

```
src/
├── App.jsx           state and workflow execution
├── components/       canvas, node cards, inspector, console, chat, export
├── services/         model calls, safety check, deploy files
├── utils/            code generation, graph validation
├── data/             node definitions and templates
└── index.css         design system
```

</details>

## Tests

```bash
npm test
```

## License

MIT License © 2026 Vedprakash Meena. See [LICENSE](LICENSE).

<div align="center">

<a href="https://github.com/vedumeena01"><img src=".github/assets/footer.svg" width="100%" alt="More projects by Vedprakash Meena"></a>

Built by [Vedprakash Meena](https://github.com/vedumeena01) &nbsp;·&nbsp; [Portfolio](https://vedumeena01.github.io) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/vedprakash-meena-58a427309)

</div>
