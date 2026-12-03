# Agentic tools at the UChicago ATLAS Analysis Facility: ATLAS Week AI contributions

Twelve 1-minute contributions (at most three slides each) by Giordon Stark (University of
Chicago) for the **ATLAS Week AI/ML session, February 2027**, under "AI/ML common tools /
infrastructure — Agentic tools" and "AI/ML in analysis" (the two marked below). indico-mcp is
joint with Gordon Watts and Christian Ohm; Shannon/Elwood with Fengping Hu, Rob Gardner
and Ilija Vukotic.

**▶ View the decks:** https://kratsg.github.io/2027-02-atlas-week-ai/

**Agenda / call for contributions:** https://indico.cern.ch/event/1750653/

| Deck | Contribution |
|------|--------------|
| [`af-mcp-platform.html`](af-mcp-platform.html) | The credential-brokering MCP gateway, plus the `af-mcp-builder` skill |
| [`rucio-mcp.html`](rucio-mcp.html) | Rucio as agent tools |
| [`ami-mcp.html`](ami-mcp.html) | AMI and PMG cross-sections as agent tools |
| [`af-jupyterhub-mcp.html`](af-jupyterhub-mcp.html) | Jupyter servers and notebooks driven by an agent |
| [`af-filesystem-mcp.html`](af-filesystem-mcp.html) | Read-only access to your own files |
| [`marketplace.html`](marketplace.html) | The USATLAS skills marketplace |
| [`claude-session-replays.html`](claude-session-replays.html) | Recorded agent sessions as scrollable pages |
| [`servicex-mcp.html`](servicex-mcp.html) | ServiceX transforms as agent tools |
| [`indico-mcp.html`](indico-mcp.html) | Indico meetings, material and rooms as agent tools (with Gordon Watts, Christian Ohm) |
| [`shannon-ops-agents.html`](shannon-ops-agents.html) | Shannon ops agents and the Elwood user-facing agent service (with Fengping Hu, Rob Gardner, Ilija Vukotic) |
| [`zee-one-prompt.html`](zee-one-prompt.html) | *AI/ML in analysis:* Z→ee tutorial notebook from one prompt |
| [`hmbs-2024-66-rivet.html`](hmbs-2024-66-rivet.html) | *AI/ML in analysis:* an agent team writes a Rivet routine for HMBS-2024-66 |

Titles and abstracts for submission: [`title-abstract.md`](title-abstract.md).

## What's here

| Path | What it is |
|------|------------|
| `*.html` (except `index.html`) | One deck per contribution (reveal.js 6.0.1 from CDN, no build step) |
| `index.html` | Landing page listing the decks |
| `styles.css` | UChicago-maroon theme shared by all decks (CSS variables, `pt` font sizing) |
| `title-abstract.md` | Title and abstract for each contribution |
| `images/` | Screenshots of the live portal and session-replay pages (taken 2026-12-01), the Z→ee fit from the replayed run, and the HMBS cutflow-ratio plot |
| `.agents/skills/` | The `revealjs` build skill used to author the decks |
| `.github/workflows/deploy.yml` | Publishes to GitHub Pages on push to `main`, with a PDF per deck |

## View it

- **Online:** the GitHub Pages link above; each deck also has a `<deck>.pdf` there.
- **Locally:** open any deck in a browser (needs network for the CDN).
- **Speaker notes:** press **`S`**.

## Edit it

```bash
# Node deps for the skill scripts (gitignored)
(cd .agents/skills/revealjs && npm install)

# flag any slide whose content exceeds 1280×720
node .agents/skills/revealjs/scripts/check-overflow.js rucio-mcp.html

# screenshot every slide of a deck
.agents/skills/revealjs/node_modules/.bin/decktape reveal "rucio-mcp.html?export" \
  output.pdf --screenshots --screenshots-directory "screenshots/rucio-mcp"
```

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`. One-time setup: repo **Settings →
Pages → Source: GitHub Actions**.

## Credits

Slides AI-assisted by Claude (Anthropic). Facts come from the project repositories:
[maniaclab/af-mcp-platform](https://github.com/maniaclab/af-mcp-platform),
[kratsg/rucio-mcp](https://github.com/kratsg/rucio-mcp),
[kratsg/ami-mcp](https://github.com/kratsg/ami-mcp),
[maniaclab/af-jupyterhub-mcp](https://github.com/maniaclab/af-jupyterhub-mcp),
[maniaclab/af-filesystem-mcp](https://github.com/maniaclab/af-filesystem-mcp),
[usatlas/marketplace](https://github.com/usatlas/marketplace),
[kratsg/claude-session-replays](https://github.com/kratsg/claude-session-replays),
[maniaclab/servicex-mcp](https://github.com/maniaclab/servicex-mcp),
[cohm/indico-mcp](https://github.com/cohm/indico-mcp),
[maniaclab/shannon](https://github.com/maniaclab/shannon).
