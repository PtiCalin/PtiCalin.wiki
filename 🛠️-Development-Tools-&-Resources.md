> _A curated list of tools, platforms, and extensions that power my creative and development workflow._

From local AI models to terminal tools, this page documents the full stack that supports the **VaultOS ecosystem**, my plugin dev process, and my vault automation scripts.

---

## 💻 Local Development Environment

| Tool | Purpose |
|------|---------|
| **VS Code** | Main IDE — used for writing plugins, scripts, and Markdown. Configured with custom snippets, themes, and keyboard workflows. |
| **Obsidian** | My core PKM and plugin runtime. VaultOS lives here and is integrated with my custom setup. |
| **Ollama** | Local AI model runner (e.g., LLaVA, Mistral) used for image captioning and summary tools. |
| **Python (3.11+)** | Backend language for AI tools like `vault_image-description` and vault automation scripts. |
| **Node.js + npm** | Required for Obsidian plugin builds — especially those scaffolded using the VaultOS template. |
| **TypeScript** | Core language for VaultOS and all front-end plugin development. |
| **Git + GitHub CLI** | Used for repo management, issue creation, GitHub Actions workflows, and publishing. |

---

## 📦 Plugin & Script Tooling

| Tool | Description |
|------|-------------|
| `tsconfig.json` | Customized for strict mode, ES2020 support, and clean plugin output. |
| `rollup.config.js` | Used to bundle Obsidian plugins. Auto-generated via VaultOS plugin template. |
| `package.json` | Plugin setup and dependency manager for VaultOS subplugins. |
| `vault-like-structure.sh` | CLI utility to scaffold new vaults with structured folders. |
| `vault-sorter.py` | Sorts notes automatically using frontmatter metadata. |
| `plugin-scaffold.ts` | Script that generates plugin boilerplate files and folder structure. (TBD) |

---

## 🧪 AI & Experimental Resources

| Tool | Use |
|------|-----|
| **OpenAI GPT** (ChatGPT+) | Support for scripting, debug, linting and plugin logic. |
| **LLaVA / Mistral via Ollama** | Local models used in `vault_image-description` for image captioning. |
| **Midjourney** | Visual generation for projects like Vault Map, Plugin Banners, etc. |
| **Python scripts + JSON parsing** | Data extraction and transformation for vault metadata, logs, and summaries. |

---

## 🧰 Recommended Extensions

| Extension | Purpose |
|-----------|---------|
| **Obsidian Templater** | Dynamic template injection, date-based logic, and content generators. |
| **Dataview** | Transforms vault notes into structured databases and queryable dashboards. |
| **Commander** | Custom command palette used for smart plugin actions. |
| **BRAT** (Beta Plugin Loader) | Used to load in-development VaultOS plugins during testing. |
| **Make.md** | Alternative to standard Obsidian layout — used for visual testing in some modules. |

---

## 🔗 Online Platforms & APIs

| Resource | Usage |
|----------|-------|
| [GitHub](https://github.com/PtiCalin) | Hosting for all public-facing plugins, CLI tools, and gists. |
| [Gists](https://gist.github.com/PtiCalin) | Experimental and mini CLI scripts. |
| [npm](https://www.npmjs.com/) | Package manager used for plugin dependency tracking and publishing. |

