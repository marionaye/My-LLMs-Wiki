# LLM Wiki starter: Codex + OpenClaw + CLI + Obsidian

This repository is a plain-Markdown knowledge base designed around Karpathy's `raw -> wiki -> schema` pattern.

- **Obsidian** = human-facing vault
- **Codex CLI** = main wiki maintainer
- **OpenClaw** = inbox / remote capture / optional chat front-end
- **Git + CLI** = versioning and automation

## Folder roles

- `raw/` — immutable source-of-truth files and notes
- `inbox/` — captured links, thoughts, and source stubs waiting for ingest
- `wiki/` — LLM-maintained pages
- `templates/` — page templates
- `.agents/skills/` — Codex skills
- `skills/` — OpenClaw skills
- `scripts/` — helper scripts
- `index.md` — content index
- `log.md` — append-only activity log
- `AGENTS.md` — workflow rules for the agent(s)

## 0. Open this folder in Obsidian

Open this directory as an Obsidian vault. Obsidian watches plain Markdown files in a local folder and refreshes when external tools change them.

## 1. Initialize Git

```bash
git init
git add .
git commit -m "chore: initialize wiki pipeline"
```

## 2. Install Codex CLI

Official install:

```bash
npm i -g @openai/codex
codex
```

Sign in when prompted.

## 3. Install OpenClaw

Official install:

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw onboard --install-daemon
openclaw gateway status
openclaw dashboard
```

## 4. Point OpenClaw at this repository

Create a dedicated agent whose workspace is this repo:

```bash
openclaw agents add wiki --workspace "$HOME/wiki-vault" --non-interactive
```

Replace `"$HOME/wiki-vault"` with your real path.

Then test a direct CLI message:

```bash
openclaw agent --agent wiki -m "Read AGENTS.md and summarize your role in one paragraph."
```

If you want phone/chat access later, connect a channel such as Telegram or WhatsApp after the gateway works.

## 5. First capture

Create an inbox note from the CLI:

```bash
python3 scripts/new_capture.py \
  --title "Karpathy LLM Wiki gist" \
  --url "https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f" \
  --kind article \
  --tags llm,wiki,workflow
```

That creates a file in `inbox/`.

## 6. First ingest with Codex

Run Codex from the repo root:

```bash
codex
```

Then use one of these prompts:

```text
Use the ingest-source skill on the newest file in inbox/. Process exactly one source. Move durable knowledge into wiki/, update index.md and log.md, and leave raw/ immutable.
```

```text
Read AGENTS.md and ingest inbox/2026-04-05-*.md into the wiki. Create or update relevant entity, concept, source, and synthesis pages. Then summarize what changed.
```

## 7. Query the wiki

Examples:

```text
Use the query-wiki skill. Answer: What is the core difference between LLM Wiki and classic RAG? Save the answer as a page in wiki/queries/ if it is non-trivial.
```

```text
Use the query-wiki skill. Compare pages that mention Obsidian, Codex, and OpenClaw. Identify conflicts or missing links.
```

## 8. Lint the wiki

Run the script first:

```bash
python3 scripts/check_wiki.py
```

Then ask Codex:

```text
Use the lint-wiki skill. Review the report from scripts/check_wiki.py, fix safe issues, propose unsafe ones, update index.md if needed, and append a lint entry to log.md.
```

## 9. Git checkpoint habit

After each ingest or maintenance session:

```bash
bash scripts/git_checkpoint.sh "ingest: karpathy llm wiki gist"
```

## Recommended working split

### Use OpenClaw for

- capturing links from phone/chat
- quick triage
- queueing work into `inbox/`
- light questions against the repo

### Use Codex for

- ingesting sources into the wiki
- cross-linking pages
- structural edits
- contradiction checks
- turning good answers into durable pages

### Use Obsidian for

- browsing and reading the wiki
- manual edits
- graph / backlinks / local navigation
- spotting bad page structure quickly

## Scaling rule

Do not start with embeddings or a vector database. Use `index.md`, filenames, links, and simple search until the wiki is obviously too large for that.
