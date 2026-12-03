# Titles and abstracts

*[ATLAS Week, February 2027](https://indico.cern.ch/event/1750653/) · AI/ML session · twelve 1-minute contributions, max three slides
each · Giordon Stark (University of Chicago); 11 is joint with Gordon Watts and Christian Ohm,
12 with Fengping Hu, Rob Gardner and Ilija Vukotic. 1–7 and 10–12 go under "AI/ML common tools / infrastructure — Agentic tools"; 8–9 go under
"AI/ML in analysis".*

Each abstract is written to stand on its own. Numbers come from the repositories as of
2026-12-01 (versions, tool counts) and from the live UChicago AF gateway's tool list.

---

## 1. af-mcp-platform: one credential-brokering MCP gateway for an analysis facility, with a skill for building new MCP servers

Slides: [`af-mcp-platform.html`](af-mcp-platform.html) · 1m

af-mcp-platform puts an analysis facility's services behind one MCP endpoint, so any
MCP-capable agent (Claude Code, Codex, Cursor and others) can use Rucio, AMI, HTCondor,
ServiceX, JupyterHub, ATLAS documentation search and the user's own files, about 200 tools in
all. The gateway checks who is calling, uses the facility groups they already have to decide
which tools they may use, and gives each backend a short-lived credential of the user's own
(an IAM token, VOMS proxy, Kerberos ticket or HTCondor token), so the agent never holds one.
Every call is audited and rate-limited, and adding a service is a configuration change. It
runs in production at the UChicago ATLAS Analysis Facility. It also ships a skill,
af-mcp-builder, that starts a new MCP server from a working reference and audits it against
the platform's design guide.

## 2. rucio-mcp: Rucio data management as tools an agent can use with your own grid identity

Slides: [`rucio-mcp.html`](rucio-mcp.html) · 1m

rucio-mcp is an MCP server that lets an LLM agent work with Rucio: 45 tools for finding DIDs,
checking replicas, quotas and RSE usage, and managing replication rules, with ATLAS naming
conventions built into the tool descriptions. Its responses are written for the model:
paginated results say how to fetch more, errors name the tool that fixes them, and a stuck
rule points at the RSE to check. It runs locally with your own proxy or token, or as a shared
HTTP service where each call uses the caller's own credential, and one flag turns off every
rule write. It is on PyPI and conda-forge, has presets for ATLAS, CMS, DUNE and ESCAPE, and
runs in production behind the UChicago AF MCP gateway.

## 3. ami-mcp: AMI metadata and PMG cross-sections for agents, through one query tool and the AMI query language

Slides: [`ami-mcp.html`](ami-mcp.html) · 1m

ami-mcp gives LLM agents read-only access to AMI and the PMG cross-section database, so an
agent can find MC samples, read their provenance and AMI tags, look up cross-sections and
filter efficiencies, and check PMG hashtag classifications. Instead of wrapping every AMI
command, it has 13 tools built around one general query tool, and it ships the AMI query
language and ATLAS naming conventions as MCP resources, so the model writes its own queries;
an allowlist limits which AMI commands it can run. Building it taught us that the model copies
documentation examples word for word, so the docs must be correct, and that trimming the
output made the answers better. It runs locally with your VOMS proxy, or behind the UChicago
AF MCP gateway with a fresh proxy for every call.

## 4. af-jupyterhub-mcp: an agent that starts your Jupyter server and works inside your notebook

Slides: [`af-jupyterhub-mcp.html`](af-jupyterhub-mcp.html) · 1m

af-jupyterhub-mcp lets an agent start, stop and delete a user's JupyterHub servers on the
UChicago Analysis Facility, choosing the image, site, CPU, memory and GPU, and then work
inside them: run code, edit notebook cells, get plots back as images, and drive the open
JupyterLab tab. It has 76 tools (7 for servers, 17 for notebooks, 52 for the JupyterLab UI),
each marked read-only, mutating or destructive. Everything goes through JupyterHub with the
user's own hub token, so no tool takes a username, the hub enforces ownership, and servers at
remote sites work the same as local ones. In a recorded session, one prompt produced a
notebook with a fitted Z peak in under four minutes. It runs behind the UChicago AF MCP
gateway.

## 5. af-filesystem-mcp: read-only agent access to your own files, with the kernel as the security boundary

Slides: [`af-filesystem-mcp.html`](af-filesystem-mcp.html) · 1m

af-filesystem-mcp lets an agent list, read, stat and grep a user's own home and data
directories on an analysis facility, so it can look at analysis outputs and HTCondor logs
without anyone copying paths around. It has four tools and no write code at all. Each call
runs in a short-lived helper process as the caller's own Unix user, so the kernel and the NFS
server enforce permissions; path checks that refuse symlinks are a second layer. Limits on
bytes, matches, time and concurrency per call mean one runaway grep slows down only that
user, not the shared filesystem. It runs behind the UChicago AF MCP gateway, which supplies
the user's identity.

## 6. The USATLAS marketplace: installable skills that teach an agent ATLAS software and how our analysis facilities work

Slides: [`marketplace.html`](marketplace.html) · 1m

The USATLAS marketplace is a plugin collection for Claude Code, Cursor and Codex that gives an
agent ATLAS knowledge as versioned, reviewable skills. Four plugins hold 51 skills and 5
subagents: the ATLAS software and analysis stack (Rucio, AMI, PanDA, pyhf, TRExFitter,
TopCPToolkit, ServiceX, Scikit-HEP and more), how the UChicago and BNL analysis facilities
work, and general HEP Python tooling. Installing the UChicago plugin also connects the agent
to the facility's MCP gateway. Every skill is checked in CI against the agentskills.io
specification, and adding one is a pull request with a single markdown file.

## 7. Session replays: real agent sessions on the analysis facility, shared as scrollable pages with commentary

Slides: [`claude-session-replays.html`](claude-session-replays.html) · 1m

Session replays turn a recorded Claude Code session into a web page: the prompt, every tool
call with what went in and what came back, the agent's own messages, and commentary from the
person who ran it, with long waits on compute fast-forwarded. They show newcomers how an agent
actually used facility tools, and they keep a reproducible record of what it did. A skill does
the work: it captures the session, masks credentials and personal details, helps write the
commentary and builds the page, and a leak scan blocks publishing until a person has checked
every hit. Two replays from the UChicago AF are public: a Z→ee fit in a notebook from one
prompt in under four minutes, and a 32 GB TTree-to-RNTuple conversion run on HTCondor.

---

# AI/ML in analysis

## 8. Z→ee in one prompt: an agent builds and runs a tutorial notebook on the analysis facility in under four minutes

Slides: [`zee-one-prompt.html`](zee-one-prompt.html) · 1m

From a single prompt, Claude Code (Sonnet, run headless) built a tutorial notebook on the
UChicago ATLAS Analysis Facility's JupyterHub that plots the Z→ee invariant mass from 10,000
events of a Run 3 PHYSLITE sample. Through the facility's MCP gateway it started a notebook
server, used AMI to choose the sample and its cross-section, searched ATLAS documentation for an
electron selection to cite, used Rucio to find which version of the sample has a copy at the
facility, streamed it through XCache with uproot, and fitted the peak at 91.01 ± 0.08 GeV. Every
step is a saved notebook cell with an explanation, written for a new student. It took 3 minutes
22 seconds, 45 gateway calls and $0.55 of model time. The full session is public as a replay,
including the agent's own account of what helped and what got in its way.

## 9. An agent team writes the missing Rivet routine for HMBS-2024-66 and checks it against the paper's cutflows

Slides: [`hmbs-2024-66-rivet.html`](hmbs-2024-66-rivet.html) · 1m

The Run 2 disappearing-track search (HMBS-2024-66) has no Rivet routine. We gave one prompt to
a Claude Code lead agent, which ran a team of agents (documentation, samples, Rivet developer
and an independent validator) on the UChicago ATLAS Analysis Facility through its MCP gateway.
The team wrote the routine and ran it in about 2,100 HTCondor jobs, reading 1.1 million official
EVNT events. The goal was to reproduce every signal-region cutflow row for three signal points
within 10%, with no tuning to the target. After 3.6 days, 51 of 74 rows are within 10% and 58
within 15%. Each remaining miss is documented. On the way, the team tried to sign off too early,
and review between agents caught a real bug in its lifetime sampling. The result is a traceable
first draft for analysis preservation, not yet ready to submit.

## 10. servicex-mcp: an agent asks ServiceX for just the columns it needs, with your own ServiceX token

Slides: [`servicex-mcp.html`](servicex-mcp.html) · 1m

servicex-mcp lets an agent use ServiceX: it finds cached datasets, picks a code generator from
the ones the server offers, submits a transform on a Rucio dataset, file list or XRootD paths,
and follows it to completion, with output as Parquet, ROOT or RNTuple. It wraps the ServiceX
Python client in ten tools, three of them marked destructive, and a read-only mode turns all
writes off. Submitting returns at once with a request ID, so the agent polls instead of waiting
on a long job. Like rucio-mcp and ami-mcp, every listing is bounded and every error names the
tool to call next. It runs locally with your own ServiceX config, as a shared HTTP service where
each user brings their own token, or behind the UChicago AF MCP gateway, where the credential
broker supplies the caller's ServiceX token on every call. Version 0.3.1 is on PyPI.

## 11. indico-mcp: meetings, talks, slides and minutes from any Indico instance, as tools for any agent

Slides: [`indico-mcp.html`](indico-mcp.html) · 1m · Giordon Stark, Gordon Watts, Christian Ohm

indico-mcp gives an agent Indico: find a meeting series, pull every contribution in it with one
call, list and fetch the slides, read the minutes, and search and book rooms. It works with any
Indico instance, several at once. It can be used in three ways: with no token for public events,
locally with your own Indico personal token, or as a shared HTTP server, for example behind an
MCP gateway, where each request carries the caller's own token and is checked against Indico.
Tests cover each mode, so changes can't quietly widen or break access. Protected attachments are
flagged so the agent asks before reading them, downloads stay on the configured instance, and a
read-only flag hides room booking. It isn't ATLAS-specific: LEGEND-1000 is exploring it too. It
installs with uvx, pixi or from conda-forge, and is MIT licensed.

## 12. Shannon and Elwood: AI agents that help operate the analysis facility, and an agent service for its users

Slides: [`shannon-ops-agents.html`](shannon-ops-agents.html) · 1m · Giordon Stark, Fengping Hu, Rob Gardner, Ilija Vukotic

Shannon runs the AI agents that help us operate the UChicago analysis facility and the IRIS-HEP
SSL clusters. Every day, agents for HTCondor, NFS, Kubernetes and ServiceX check their systems
read-only and post one short report to the admins' Slack channel, with the details in a thread.
Each runs in its own sandbox with the network closed by default, and the audit trail stays on the
host. When the HTCondor agent finds users whose jobs are held for a reason they can fix, it drafts
them an email but cannot send it: an admin approves it in the thread, and only then does a
separate agent send it. The operator can steer how those emails read by telling the agent in
Slack; the instruction is stored word for word and the next run follows it. Each agent is written
down as a contract that the runtime configuration is generated from, with CI checking for drift,
so the agents are not tied to one harness. Elwood is the user-facing half: a secure, multi-tenant
agent service that users can just come in and use, with the model supplied and a knowledge MCP
built on a knowledge base of operations runbooks written for both people and agents. Agents
for grid-wide ATLAS distributed computing operations are covered separately by AEGIS (Ilija
Vukotic).
