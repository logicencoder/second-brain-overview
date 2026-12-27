# Logic Encoder Work Brain

![Logic Encoder Work Brain 3D knowledge graph with notes, sources and connections](assets/work-brain-3d-desktop.png)

My work is spread over dozens of projects, notes and decisions. I took Andrej Karpathy's idea of a wiki that a language model looks after, and the 3D brain application from Nate Herk's AIS-OS, and built my own system on top of them, because I wanted to work more efficiently. It really does improve my daily work; I have checked that myself.

Logic Encoder Work Brain keeps my project notes, source documents, working methods I use again and again (skills) and article drafts in one place. They are plain Markdown files in Git. I can walk through them as a 3D graph, find them by a word, and when I ask an AI model something, the notes that belong to the question go along with it. It runs on my own machine and has no public page.

> **About the screenshots:** some of them come from a lab copy with invented projects, because my notes are private. The app itself is fully working and in daily use on my own Linux server.

## Tech stack

| Layer | Technologies |
|---|---|
| Knowledge store | Markdown files and JSON catalogs in a Git repository |
| Search | SQLite FTS5 with BM25 ranking and Porter stemming for the wiki, keyword matching for projects and skills |
| 3D graph | Node.js server, 3d-force-graph and three.js, built with esbuild |
| Workspace | Python, JavaScript |
| AI models | Anthropic, OpenAI and OpenRouter APIs |
| Client access | Model Context Protocol (MCP) |

## The 3D graph

Every note is a point in space, and every link between two notes is a line. The colour tells you where a note belongs: work knowledge, projects, skills and workflows, source documents, or product and article drafts. Up to 3,000 notes fit in, and the graph warns you when it is full.

<img src="assets/work-brain-graph-sources.png" width="420" alt="Sources panel: Work knowledge 34, Projects 148, Skills and workflows 54, Source documents 263, Product and article drafts 2, with the switches Only what needs attention and Show all labels">

In the Sources panel you switch each store on or off, and Shift-click leaves only one of them. Drag to turn the graph, scroll to zoom, press `/` to search. When you click a point, its note opens with everything it is connected to. Read note shows the text, and Focus connections lights up only its neighbours.

The graph also shows me where the knowledge is getting old or falling apart. A note gets a flag when nobody touched it for too long (90 days for work knowledge, projects and skills), when it stands alone with no links, when it has fewer than 60 words, or when it links to a page that does not exist. The broken links are listed by name. Switch on Only what needs attention and just the flagged ones stay.

And because it looks good, there is a demo: press `D` and the graph grows from its centre along its real connections in 29 seconds. `C` hides all the panels, Escape brings them back.

## Find

![Find view with a search for weather: projects, notes, methods and a website page in one result list, each with its kind and review state (lab copy, invented data)](assets/work-brain-find.png)

This is where I look when I know I have done something before and cannot remember where. Type a few words and you get the projects, skills and website pages that contain all of them. You can narrow the list to one kind, and six starter cards run a search that is already prepared or take you to another view. A result opens in a window with the whole note or skill.

The Map view answers another question: what belongs to this project? It puts the project in the middle and up to eight related ones around it. A line means that the two are documented as related, or that one is the code and the other its public description. It does not mean that the code is running.

![Map view with one project in the centre, eight related projects around it and the list of documented relationships (lab copy, invented data)](assets/work-brain-map.png)

## A wiki with sources

I do not want a wiki where nobody knows where a sentence came from. So the original documents are kept as sources, and I am told when one changes or disappears. Every summary page has to name its sources. A page that links to nowhere is refused, and an edit made behind the wiki's back is reported. Every accepted change is written into a history file.

## Ask an AI

You ask a question, and the workspace first collects what I already know about it. It puts together a packet of the notes, wiki pages and projects that fit the question, and the model gets it as background. You can choose models from Anthropic, OpenAI and OpenRouter, or leave it on `auto`: it picks a light, standard or heavy model by the task.

![Ask an AI view with a question about the next task and an answer that names its steps, what the notes do not know and its sources (lab copy, invented data)](assets/work-brain-ask.png)

## Connections

Claude, ChatGPT and other programs that speak MCP can connect to the brain too. They get two things: a search, and reading of one registered project, skill, wiki page or imported note.

## Notes and skills

You can bring in your own Markdown notes, 1 to 32 files at a time, up to 40 KB each and 200 KB together. First you see a preview, and nothing is saved until you press Accept import. After that the notes can be searched, but they stay separate from the reviewed wiki. A folder with a skill can be switched on for Claude Code and Codex, and if a skill of that name is already there, it is not overwritten.

## Health and settings

A knowledge base like this is only good while you can trust it, so there is a page of buttons that test it:

![Health and settings view with the running services, every service with a port, fourteen passed health checks and the skill packs (lab copy, invented data)](assets/work-brain-health.png)

- **Health checks** go through everything: instructions, the wiki, catalogs, skills and their links, skill packs, the golden questions, the context budget, project relations, automatic skill choice, evaluations and the test suite.
- **Retrieval check** asks 38 golden questions, and each must still find the pages it should.
- **Freshness** finds pages whose newest dated claim ("as of", "retrieved", "checked") is older than 45 days.
- **Skill packs** are six optional packs that you switch on or off: Anthropic official skills, business strategy, development methodology, engineering stacks, marketing and growth, and startup analysis. You can also describe a task and let it choose the skills that fit into the context budget, and take the choice back.
- **Skill tests** show whether a skill helps at all. The same task is answered without it and with it, and both answers are graded. In blind mode you do not know which is which until you have given the grades.
- **Services** lists the brain's own services and every service with a port, and whether it runs.

Backups hold the whole Git history and the local files that Git does not have. I count a backup as good only after a drill: it is restored into an empty folder and the health checks have to pass there.

---

Private code: [second-brain](https://github.com/logicencoder/second-brain)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
