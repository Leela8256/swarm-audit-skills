# Swarm audit skills for Claude Code

Two Claude Code skills that audit a section of code with a swarm of agents and write what they
find as GitHub issue drafts.

| Skill | What it does |
| --- | --- |
| `swarm-audit` | Runs the audit: many agents read the code, a second agent tries to disprove each problem, and the ones that hold up are run for real on your machine |
| `issue-draft` | Writes each finding as a GitHub issue draft in a fixed bug report format. `swarm-audit` needs it, and it also works on its own |

Nothing is posted to GitHub. The skills write local files, and you decide what to file.

## How an audit runs

```
Ask -> Prepare -> Find -> Deduplicate -> Verify -> Merge -> Build -> Reproduce -> Check -> Report
```

1. **Find.** Finder agents each read about 3,000 lines and report problems, quoting the code. A
   second pass looks at how the parts fit together.
2. **Deduplicate.** The lead session checks every quoted line exists and joins repeats.
3. **Verify.** One agent per finding sees only the claim and tries to prove it wrong by reading
   the code.
4. **Merge.** Findings that one fix would solve are grouped.
5. **Build and reproduce.** The code is built once, and reproducer agents run each finding with a
   normal input as a control.
6. **Check and report.** Every draft is checked with commands, including that each quoted log line
   is in the raw log, and everything goes into one report.

Finders, verifiers and merges can only read files: they have no shell and no web access.
Reproducers have a shell, because they build and run code.

## Install

1. Copy both folders, `swarm-audit` and `issue-draft`, into `.claude/skills/` in the project you
   run Claude Code from. To have them in every project, use `~/.claude/skills/` instead.
2. Restart Claude Code.
3. Run `/swarm-audit`. On the first run it asks to create two agent files in `.claude/agents/`,
   then asks you to restart once.
4. Add the safety settings it shows to `.claude/settings.json`:

   ```json
   {
     "permissions": { "deny": ["Read(./.env)", "Read(./.env.*)", "Read(~/.ssh/**)", "Read(~/.aws/**)"] },
     "sandbox": {
       "enabled": true,
       "allowUnsandboxedCommands": false,
       "failIfUnavailable": true,
       "network": {
         "allowedDomains": [
           "registry.npmjs.org", "codeload.github.com", "objects.githubusercontent.com",
           "release-assets.githubusercontent.com", "pypi.org", "files.pythonhosted.org",
           "repo.maven.apache.org"
         ]
       }
     }
   }
   ```

   - The **deny rules** stop every agent reading `.env` files and keys.
   - The **sandbox** keeps shell commands off the internet, except the listed hosts, and inside
     the working folder. Only the reproducers and the build run shell commands.
   - **allowedDomains** are the hosts the build downloads from. The list above is what the
     RocketRide build needs; add any host your build log reports as refused.
   - **failIfUnavailable** makes Claude Code stop instead of running unprotected where the sandbox
     does not exist.
   - **Windows:** the sandbox exists on macOS and Linux only. Run Claude Code inside WSL2.

The skill checks these settings at the start of every run: the deny rules always, and the sandbox
when you ask it to reproduce findings. If one is missing, it shows the block and asks whether to
add it or go on without it. Without the sandbox you can still run read only. In an unattended run
with the sandbox off, it skips reproduction and says so in the report.

You need:
- Claude Code with access to the Opus and Sonnet models;
- a written audit plan;
- a local clone of each repo, on the branch to audit;
- the project's build tools, if you want findings reproduced.

## What it asks

1. **The audit plan:** a file or pasted text saying what is in scope and what to check. The better
   the plan, the better the audit.
2. **The repos:** the folder of each repo on your machine, and the branch to audit.
3. **A time budget,** for example `1h` or `3h`. The run stops when time is up and reports what it
   finished.
4. **Reproduce or not:** by default it runs the P0 and P1 findings for real; or choose read only.

You can answer in one go:

```
/swarm-audit plans/my-section.md 2h
Repo: ~/code/my-repo, branch feat/my-branch
Reproduce: P0 and P1 only
```

## Results

Everything goes into `audit-runs/<name>/runs/run-001/`:

- `report.md`, read this first: a summary table, what running the code showed, and every issue
  draft. A finding that was verified by reading but could not be run is marked
  `NEEDS INVESTIGATION` with the reason, and its draft holds the steps to run;
- `issues/<id>.md`: one draft per finding;
- `summary.md` and `ledger.md`: the full record of the run.

Each reproducer's harness and raw logs are kept in `<name>-repro/`, so anyone can rerun a finding.

Each draft starts with an audit record for the team (verdict, priority, whether it is private),
followed by the GitHub issue itself: Title, Labels, Description, Steps to Reproduce, Expected vs
Actual Behavior, Severity, Platform, Version / Environment, Screenshots / Logs.

## Before you start

- **Start small,** for example a few thousand lines read only. Rough guide: about 6,000 lines
  takes 30 to 45 minutes read only, or 1.5 to 2 hours with P0 and P1 reproduced.
- **Cost.** It reports time, not money, so watch the cost on large scopes.
- **If the build fails,** the run goes on: findings an interpreter can run are still reproduced,
  the rest become `NEEDS INVESTIGATION: build failed` drafts, and the report names what failed. If
  you are at the keyboard it asks first whether you want to fix the build yourself.
- **The branch moves.** The skill records the branch's commit when the run starts and audits only
  that commit; the report names it. If the branch is changing fast, audit a quieter one or re-run
  on a later commit.
- **Agents can be wrong.** Read every P0 and P1 before filing it, and check whether an issue
  already exists.
- **Private findings** must not go into a public tracker. Use a private security advisory.
- **Could not run** is not the same as false. Findings that need a browser, production services or
  special hardware often cannot be reproduced on a laptop.
- **Your code is sent to Anthropic's servers,** as in any Claude Code session.
