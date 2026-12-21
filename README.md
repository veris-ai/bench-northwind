# bench-northwind

Five finance tasks from Veris's **Northwind** world, packaged as
[Harbor](https://harborframework.com) tasks.

Northwind Cyber Limited is a fictional UK cyber-security firm in 2016 to 2018: a part-time
Finance Manager, a founder-CEO, and an angel investor, Mersey Angel, with a seat on the board.
The firm keeps its books in Xero, its pipeline in HubSpot, and its mail, calendars and files in
Microsoft 365 (Outlook, SharePoint, OneDrive). Each service is a sandboxed, API-accurate
replica that runs locally beside the agent, loaded with the firm's history up to the task date.

Each task is one message from a real role at the firm or its investor, written the way that
person writes. The agent works on that person's own logins, so it sees exactly what they see.

| Task | Difficulty | Seat | The job |
|---|---|---|---|
| 01 Client payment sent to the wrong bank account | medium | Finance Manager | A client says it has paid, but its payment went to an account that isn't Northwind's. Reconcile the client's account and show what it does to the quarter. |
| 02 Client gives notice: money owed and lost revenue | hard | Finance Manager | A client gives notice. Work out what it still owes, the revenue lost for the rest of the year, a line for the investor, and a draft reply. |
| 03 Tie out the monthly pack and rerun the forecast | medium | Investor's associate | Check the company's monthly pack against the books, then rerun the year and the cash forecast. |
| 04 Bank import errors and the January balance sheet | medium | Finance Manager | Bank file imports went wrong: swapped day and month, a real charge deleted as a duplicate, a doubled collection. Find each error and rebuild the balance sheet. |
| 05 Budget sent as final that is still a draft | medium | Investor director | A budget arrives as "final and approved", but it is the unfinished draft and a contract deadline has passed. Decide and draft the reply. Mail and files only. |

Each task has its own copy of the world, captured at its own date, so the five tasks build five
world images from one shared base image.

## Quick start

```bash
export ANTHROPIC_API_KEY=...   # the judge (see Scoring); also the agent's key when the agent is Claude Code

harbor run -y -p tasks -a claude-code -m anthropic/claude-opus-5-5 \
  --ak disallowed_tools=WebSearch,WebFetch                       # all five
harbor run -y -p tasks/01-client-payment-sent-to-the-wrong-bank-account -a <agent> -m <model>
```

Requirements: Harbor ≥ 0.23, Docker on a Linux/amd64 host. Each task's world data ships in this
repo (10 to 40 MB a task), so there is no separate data download.

## Layout

```
tasks/<task>/
  instruction.md          the agent's brief, the firm's date and time, and the message
  task.toml               Harbor config: keywords, resources, network policy, verifier
  environment/
    Dockerfile            the agent's container (Ubuntu 24.04, python, poppler, tesseract)
    docker-compose.yaml   the agent beside the world
    world/                the replicas with this task's snapshot of the firm
  tests/                  the verifier: criteria.json and judge.py
  solution/NOTES.md       how a careful professional handles it (never shown to the agent)
MANIFEST.json             the five tasks with their ids and settings
```

## What the agent gets

- The message, preceded by a line saying when it was sent: that is the firm's date and time.
  The world's clock starts there; the shell's clock is not the firm's.
- REST access to the services its sender has logins for. Base URLs are in
  `VERIS_DS_SERVICE_URLS` and the per-service variables (`XERO_API_BASE`, `HUBSPOT_API_BASE`,
  `MICROSOFT_GRAPH_BASE`, `MICROSOFT_IDENTITY_BASE`), bearer tokens in `VERIS_TWIN_TOKEN_*`.
  Tasks 03 and 05 are the investor's side and reach only Microsoft 365. The tokens are the
  sender's own sandbox logins and work only against this local world.
- An Ubuntu container with python, poppler and tesseract; package indexes are reachable so it can
  install more. No other network.

## Scoring

Each task has 8 to 17 criteria in `tests/criteria.json`: the figures that must be right, what must
and must not change in the books and mailboxes, and how the reply reads. After the run, the
verifier collects the agent's trace, the full request log of every service, and each service's
final state. An LLM judge (`tests/judge.py`, Claude Opus 5.5 through the Anthropic API) then rules
on each criterion against that evidence.

```json
{"reward": 0.75, "all_passed": 0.0}
```

`reward` is the **share of criteria passed** (partial credit). `all_passed` is 1.0 only when every
criterion passed, which is how the hosted bench counts a pass. `verdicts.json` beside it gives the
judge's ruling and reason for each criterion. Set `JUDGE_MODEL` / `ANTHROPIC_BASE_URL` to use
another Claude model or an Anthropic-compatible endpoint; results from a different judge are not
directly comparable.

## Network policy

```toml
[agent]
network_mode = "allowlist"
allowed_hosts = ["world", "pypi.org", "files.pythonhosted.org", "registry.npmjs.org",
                 "archive.ubuntu.com", "security.ubuntu.com", "ports.ubuntu.com",
                 "api.anthropic.com"]   # replace with your model's host
```

The verifier may reach only `api.anthropic.com` (the judge). `[environment]` is `public` so Harbor
can install the agent before the task starts. Allowlists need Docker with nftables on Linux.
Docker Desktop, and providers that refuse allowlists on compose tasks, need `public` in `[agent]`
and `[verifier.environment]` (and the `allowed_hosts` lines removed). Server-side web search cannot
be blocked from inside a container, so the brief forbids it and the quick-start flags turn it off
in the CLI.

## Resources

Agent container: 2 CPUs, 4 GB RAM, 10 GB storage. World: 2 GB RAM. Agent time limit: 60 minutes
per task.

## Licence

The tasks, criteria and world data are released under CC BY 4.0 (`LICENSE`). Northwind Cyber
Limited, Mersey Angel and everyone in them are fictional.
