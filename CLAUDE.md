# CLAUDE.md — working on this repo

Twelve **lightning contributions** (1 minute, **at most three slides each**) by Giordon Stark
(University of Chicago) for the ATLAS Week AI/ML session, February 2027, "AI/ML common tools /
infrastructure — Agentic tools" (decks 1–7, 10–12) and "AI/ML in analysis" (decks 8–9). Public; auto-deploys to GitHub Pages
(https://kratsg.github.io/2027-02-atlas-week-ai/). Read `README.md` for the overview and
`title-abstract.md` for the submitted titles/abstracts.

Infrastructure copied from `kratsg/2026-10-19-cern-kbna` (theme, revealjs skill, deploy
workflow); the facts come from the project repos under `~` and the fact sheets summarized
in the per-deck header comments.

## The decks

One standalone reveal.js file per contribution, all sharing `styles.css` and `images/`:

| File | Slides (section ids) |
|------|----------------------|
| `af-mcp-platform.html` | `platform` (gateway + credentials), `connect` (connect + portal), `builder` (af-mcp-builder skill + status) |
| `rucio-mcp.html` | `rucio`, `pedagogy` (verbatim hint/recovery strings), `run` (auth modes + status) |
| `ami-mcp.html` | `ami`, `lessons`, `run` |
| `af-jupyterhub-mcp.html` | `jhub`, `zee` (replay screenshot), `policy` |
| `af-filesystem-mcp.html` | `fs` (security model), `use` (limits), `why` |
| `marketplace.html` | `marketplace`, `install`, `contribute` |
| `claude-session-replays.html` | `replays`, `stories`, `make` |
| `zee-one-prompt.html` (analysis) | `zee` (prompt + fit), `chain` (services + cost), `candid` |
| `hmbs-2024-66-rivet.html` (analysis) | `team`, `result` (cutflow ratio plot), `lessons` |
| `servicex-mcp.html` | `servicex` (workflow), `design` (verbatim recovery strings), `run` (run modes + status) |
| `indico-mcp.html` | `indico`, `modes` (three access modes + tests), `status` |
| `shannon-ops-agents.html` | `shannon` (agents + daily reports), `approve` (draft/approve email, operator playbook), `elwood` (Shannon contracts vs the Elwood user-facing agent service) |

`index.html` is the landing page (not a deck). If you add or rename a deck, update
`index.html`, `README.md`, `title-abstract.md` and the `DECKS` list in `deploy.yml`.

## Format rules for these contributions

- **Three slides maximum per deck.** No separate title slide: slide 1 carries the kicker
  (venue), the descriptive title and real content, like the session's other submissions.
- Every URL shown on a slide is a link (`target="_blank" rel="noopener"`), except inside
  terminal/code blocks. Check links resolve after changing them.
- Every slide ends with a byline footer: `Giordon Stark (University of Chicago) · <link>`
  (indico-mcp also names Gordon Watts and Christian Ohm; Shannon names Fengping Hu, Rob
  Gardner and Ilija Vukotic).
- Slide 1 kicker is `ATLAS Week · AI session · Agentic tools`, with "ATLAS Week" linked to the
  agenda (https://indico.cern.ch/event/1750653/) (or `· AI/ML in analysis` for decks 8–9). Slides 2–3 have **no kicker**
  (no filler kickers).
- Layout components (in `styles.css`, "LIGHTNING CONTRIBUTIONS"): `.lt-grid`, `.feat`
  (`.hero`, `.teal`), `.term`, `.steps`, `.frame`, `.band`, `.status-col`, `.stats-row`, `.dg`.

## Content rules

- **Evidence-backed only.** Every number traces to the project repo (version, tool counts) or
  the live gateway tool list. Known traps: af-jupyterhub-mcp is *not* the older
  af-jupyterlab-mcp in `mcp-design-talk.md`; af-filesystem-mcp reads default to 64 KiB (not
  1 MiB); ami-mcp has 13 tools (not 11); the repo docs never mention CILogon.
- Z→ee: use the 2026-11-15 replayed run (`~/mcp-demo/zee/capture/stream.jsonl`: Gaussian fit
  91.01 ± 0.08 GeV, 3 min 22 s, 45 calls, $0.55). The gist's notebook is an earlier run
  (Voigt fit 90.97 GeV); don't mix the two.
- servicex-mcp: 10 tools in the repo; the live gateway lists 9 (no `servicex_list_transforms`).
- indico-mcp is presented as its February state (feature complete, on PyPI and conda-forge);
  the multi-user HTTP mode was upstream PRs #9/#10 at the time of writing.
- Shannon (maniaclab/shannon) is private today; the team (Fengping Hu) confirmed it will be made
  public, so it is linked. Elwood is the user-facing half (per Fengping): a secure, multi-tenant
  agent service with the model supplied and a knowledge MCP; the maniaclab/elwood repo holds its
  knowledge base, is private with an internal-use license: describe it, never link it. Neither
  deck may show hostnames, Slack ids or channel names, user names or email addresses from them.
  AEGIS (maniaclab/AEGIS, public) is Ilija Vukotic's separate ADC-ops talk; Shannon points to
  it rather than covering grid-wide operations.
- HMBS-2024-66: this repo is public, so no internal-note content, names, usernames or internal
  URLs. af_usage totals are left out because their 7-day window began before the run.
- Illustrative prompts are labelled as illustrative; tool names in them are real.
- **Voice:** Giordon's, plain and direct. Prose uses commas/colons/periods, not em-dashes.
- **No rhetorical counting**, no filler kickers, terse card text.
- Every slide has `<aside class="notes">`, first person, straight apostrophes.
- Font sizes in `pt`. Theme: UChicago Maroon `#800000`, teal `#1F6F78`.

## The edit → verify loop

1. Edit the deck / `styles.css`.
2. `node .agents/skills/revealjs/scripts/check-overflow.js <deck>.html` → **no overflow**.
3. Screenshot with decktape and look at every changed slide; watch for titles that wrap onto
   a single orphan word and for ragged `<pre>`/`.term` wraps.

## Commits & deploy

- Commit/push to `main`. Conventional Commits. End messages with
  `Assisted-by: Claude (Anthropic)`.
- Keep the `id="buildstamp"` element with the `dev` default in every page; `deploy.yml`
  rewrites it.
- Verify the Pages run is green after pushing.
