# Gabe Acosta

**Forward Deployed Engineer, Applied AI.** I put AI agents to work inside real businesses, then control what they're allowed to do. Las Vegas. English and Spanish.

[Resume](RESUME.md) · [Case studies](CASE_STUDIES.md) · [LinkedIn](https://www.linkedin.com/in/gabriel-acosta-a47b7a3a0) · [Email](mailto:genticai0910@gmail.com)

## Results

| | Before | After |
|---|---|---|
| Real estate leads contacted per week | about 40 | **100+** |
| First contact with a hot lead | 2 hours or more | **under 15 minutes** |
| AI agent setups that repeated an action after a crash | 12 of 12 | **0 of 12** with Veynit |

The lead figures were reported by the operator. [How that system worked](DEPLOYMENTS/01-real-estate-lead-operations.md)

## What I'm building

- **[Veynit](https://veynit.com)** controls what AI agents can do and proves what they did. Private preview.
- **[Ceinit](https://ceinit.io)** is an AI operator that recommends business actions but can't authorize its own. Pre-launch.

## See it work

**[Veynit crash test](https://veynit.com):** a refund is approved, then the agent crashes and retries. The site shows the animation and the recorded results.

**LeadFlow** catches a message written to trick the AI into a good score. [Watch with sound, 57 seconds](https://raw.githubusercontent.com/gabeacosta/leadflow-python-automation/main/docs/videos/leadflow-demo.mp4)

[![LeadFlow scoring a lead, catching a prompt injection, and waiting for human approval](https://github.com/gabeacosta/leadflow-python-automation/raw/main/docs/images/leadflow-demo.gif)](https://github.com/gabeacosta/leadflow-python-automation)

## Run something in one minute

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/gabeacosta/ai-portfolio?quickstart=1)

The button opens the demo in your browser and runs it for you. You need a GitHub account, and it uses your own Codespaces time.

This demo breaks an agent runtime on purpose, then checks the evidence. To run it on your own machine you need Python 3.11+ and nothing else: no API keys, no installs.

```bash
git clone https://github.com/gabeacosta/ai-portfolio.git
cd ai-portfolio/specimens/agent-runtime-wind-tunnel
python3 -m wind_tunnel demo
python3 -m wind_tunnel tamper
```

The demo checks six runs, including two where the evidence is wrong on purpose and has to be caught. The second command alters a saved record and shows that it gets rejected.

![A fixed workload goes through two setups, faults are injected, and a separate check verifies the evidence](docs/images/wind-tunnel.svg)

## Code

| Project | What it shows | Tests |
|---|---|---|
| [LeadFlow](https://github.com/gabeacosta/leadflow-python-automation) | Lead scoring that catches a prompt injection the AI model falls for. Includes a 57-second video. | [![tests](https://github.com/gabeacosta/leadflow-python-automation/actions/workflows/tests.yml/badge.svg)](https://github.com/gabeacosta/leadflow-python-automation/actions) |
| [governed-mcp-spine](https://github.com/gabeacosta/governed-mcp-spine) | Write limits, signed requests and a tamper-evident audit log for AI agents | [![tests](https://github.com/gabeacosta/governed-mcp-spine/actions/workflows/ci.yml/badge.svg)](https://github.com/gabeacosta/governed-mcp-spine/actions) |
| [clue-runtime](https://github.com/gabeacosta/clue-runtime) | Health checks that can't hide a dead database | [![tests](https://github.com/gabeacosta/clue-runtime/actions/workflows/ci.yml/badge.svg)](https://github.com/gabeacosta/clue-runtime/actions) |
| [agentreceipts](https://github.com/gabeacosta/agentreceipts) | Signed local records of what an AI agent did | [![tests](https://github.com/gabeacosta/agentreceipts/actions/workflows/tests.yml/badge.svg)](https://github.com/gabeacosta/agentreceipts/actions) |
| [agentic-crm-os](https://github.com/gabeacosta/agentic-crm-os) | PostgreSQL lead tracking that stays correct when two updates collide | [![tests](https://github.com/gabeacosta/agentic-crm-os/actions/workflows/tests.yml/badge.svg)](https://github.com/gabeacosta/agentic-crm-os/actions) |
| [VoxMaestro](https://github.com/gabeacosta/voxmaestro) | Voice agent conversation control with human handoff. Alpha. | [![CI](https://github.com/gabeacosta/voxmaestro/actions/workflows/ci.yml/badge.svg)](https://github.com/gabeacosta/voxmaestro/actions) |

## Problems I found and fixed

- **A health check said "ok" for six days while the database was down.** I rebuilt it to report what it depends on. [Code](https://github.com/gabeacosta/clue-runtime)
- **An audit log restarted its chain every day,** so a deleted day would have gone unnoticed. Now it carries over. [Write-up](DEPLOYMENTS/02-governed-agent-execution.md)
- **My own security tool had a default password.** I forged an approval to prove it, removed the default and added 34 tests. [Fix](https://github.com/gabeacosta/governed-mcp-spine#secrets-fail-closed)

More in the [field notes](FIELD-NOTES/production-incidents.md).

## Before engineering

I ran a car dealership's full P&L, managed retail teams, and kept FEMA disaster recovery records to federal standards. I start with how the business runs, then pick the technology. [How I work](HOW_I_WORK.md)

## For technical reviewers

The [review guide](APPLY.md) shows what you can run yourself, what is a reported result, and what stays private. The [portfolio audit](docs/PORTFOLIO_AUDIT.md) lists each check.
