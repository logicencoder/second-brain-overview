# Logic Encoder Work Brain

![Logic Encoder Work Brain 3D knowledge graph with notes, sources and connections](assets/work-brain-3d-desktop.png)

> **About the screenshots:** the 3D graph is the real one. The workspace pages below come from a lab copy filled with invented projects, because the real notes are private. The app itself is fully working and in daily use on the owner's Linux server.

Logic Encoder Work Brain is a personal knowledge base for one developer who builds and runs many applications. It keeps project notes, source documents, reusable working methods (skills) and article drafts as Markdown files in Git, shows them as a 3D graph, finds them by keyword, and sends the matching notes to an AI model together with a question. It runs on the owner's own machine and has no public page.

## Tech stack

| Layer | Technologies |
|---|---|
| Knowledge store | Markdown files and JSON catalogs in a Git repository |
| Search | SQLite FTS5 with BM25 ranking and Porter stemming for the wiki, keyword matching for projects and skills |
| 3D graph | Node.js server, 3d-force-graph and three.js, built with esbuild |
| Workspace | Python standard-library web server, plain JavaScript page |
| AI models | Anthropic, OpenAI and OpenRouter APIs |
| Client access | Model Context Protocol (MCP) server over stdio and HTTP |

## The 3D graph

Every Markdown note becomes a point and every `[[wiki link]]` or relative Markdown link between two notes becomes a line. Points are coloured by store: work knowledge, projects, skills and workflows, source documents, and product and article drafts. The graph holds up to 3,000 notes and shows a warning when that limit is reached.

<img src="assets/work-brain-graph-sources.png" width="420" alt="Sources panel: Work knowledge 34, Projects 148, Skills and workflows 54, Source documents 263, Product and article drafts 2, with the switches Only what needs attention and Show all labels">

The Sources panel switches each store on or off; Shift-click shows one store alone. Dragging orbits the graph, scrolling zooms, and the `/` key jumps to the search box. Clicking a point opens the note with its connections, a Read note button that renders the Markdown, and Focus connections, which highlights only its neighbours.

Each note is checked when the graph is built. A note is flagged when it has not been touched for longer than its store's limit (90 days for work knowledge, projects and skills), when nothing links to it and it links to nothing, when it has fewer than 60 words, or when one of its links points at a page that does not exist; the broken links are listed by name. The switch Only what needs attention hides every note without a flag.

Play demo (key `D`) grows the graph from the central point through its real connections in 29 seconds. Cinema (key `C`) hides the panels and buttons, and Escape leaves it.

## Find

![Find view with a search for weather: projects, notes, methods and a website page in one result list, each with its kind and review state (lab copy, invented data)](assets/work-brain-find.png)

The Find view searches projects, skills and website pages. A result appears only when every word of the query occurs in it, and filters limit the list to projects, skills or website pages. Six starter cards run a ready-made search or open another view. A result opens in a dialog with the full note or skill.

The Map view draws one chosen project in the centre with up to eight related projects around it. A line means the two projects are documented as related or are a code repository and its public description page; it does not mean the code runs.

![Map view with one project in the centre, eight related projects around it and the list of documented relationships (lab copy, invented data)](assets/work-brain-map.png)

## A wiki with sources

Original documents are stored as sources and recorded with a SHA-256 hash, so a changed or missing source is reported. Summary pages are written in transactions: every page must name its sources, a page with a link to a page that does not exist is refused, and an edit made outside a transaction is reported. Each accepted change is appended to a history file. Wiki search ranks pages with BM25 and counts a word in the title six times more than a word in the body.

## Ask an AI

The Ask an AI view takes a question, searches the knowledge with its first 200 characters and builds a context packet of at most 18,000 characters: up to three imported notes, up to three wiki pages and up to eight search results, with reviewed project pages first. The packet goes to the model marked as background evidence, not as instructions. Anthropic, OpenAI and OpenRouter models can be chosen; the model `auto` picks a light, standard or heavy model from the task, and a task that builds or fixes a program never goes to the light one. The workspace accepts 20 questions per minute.

![Ask an AI view with a question about the next task and an answer that names its steps, what the notes do not know and its sources (lab copy, invented data)](assets/work-brain-ask.png)

With Anthropic models the assistant can call one tool that runs commands on a configured development machine over SSH, for up to 20 tool rounds per question. Only commands that start with an allowed prefix (read, search, git, build tools and a few file operations) are accepted.

## Keys and connections

The workspace opens only after an access token is entered and has a Lock button. A provider API key typed on the Connect apps page is kept in the server's memory until it is forgotten or the server stops. An OpenRouter key can be checked against OpenRouter after a separate confirmation, without sending any work notes. A read-only preview mode serves the same pages with all model calls switched off.

Claude, ChatGPT and other MCP clients can connect to the brain through its MCP server, which offers a search tool and a tool that reads one registered project, skill, wiki page or imported note by its exact ID. It does not read arbitrary file paths. Over HTTP it uses its own bearer token, separate from the workspace token.

## Notes and skills

The Notes & skills view imports 1 to 32 Markdown files at a time, up to 40 KB per file and 200 KB per import. An import is shown as a preview first and saved only after Accept import. Imported notes become searchable material, kept apart from the reviewed wiki. A Markdown skill folder can be switched on as a new skill for Claude Code and Codex; if a skill with that name already exists, nothing is overwritten.

## Health and settings

The Health & settings view runs these checks from buttons:

![Health and settings view with the running services, every service with a port, fourteen passed health checks and the skill packs (lab copy, invented data)](assets/work-brain-health.png)

- **Health checks**: instructions, wiki consistency, catalogs, skills and their links, skill packs, a scan for secrets, golden questions, the context budget, project relations, automatic skill choice, evaluations and the test suite.
- **Retrieval check**: 38 golden questions, each of which must still find its expected pages.
- **Freshness**: pages whose newest dated claim ("as of", "retrieved", "checked") is older than 45 days.
- **Skill packs**: six optional packs (Anthropic official skills, business strategy, development methodology, engineering stacks, marketing and growth, startup analysis) are switched on or off. An automatic choice ranks pack skills for a described task within the context budget and can be undone.
- **Skill tests**: each test prompt is answered without and with the skill, and the answers are graded. A blind mode hides which answer used the skill until the grades are in.
- **Services**: the brain's own services and every service with a port, with whether something is listening on it.

Backups contain the full Git history and the local files Git does not hold, each with a SHA-256 hash. A backup counts as good only after a drill restores it into an empty folder and the health checks pass there. Files that look like credentials are never put into a backup.

---

Private code: [second-brain](https://github.com/logicencoder/second-brain)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
