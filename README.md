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
Set up   A Ask -> B Check the machine -> C Prepare the audit -> D Prepare the build
Audit    1 Find -> 2 Deduplicate -> 3 Verify -> 4 Merge -> 5 Hand out -> 6 Reproduce -> 7 Check -> 8 Report
```

**Setting up** is not counted against your time budget.

- **A. Ask.** The plan, the repos, the time budget, whether to reproduce, and whether shell
  commands run inside Claude Code's sandbox. It repeats your answers back and waits for a yes.
- **B. Check the machine.** It records the system, checks the safety settings, and finds out with
  four small probes whether the sandbox is really on.
- **C. Prepare the audit.** It turns the plan into the files every agent reads.
- **D. Prepare the build.** It lists every download the project needs and the hosts they come
  from, points all package caches into `audit-runs/cache/`, builds the commit once, and warms it
  up so nothing is left to install later. This step has its own limit, 90 minutes by default, and
  is done once per commit.

**The audit** runs inside your time budget, which starts when the build is ready.

1. **Find.** Finder agents each read about 3,000 lines and report problems, quoting the code. A
   second pass looks at how the parts fit together.
2. **Deduplicate.** The lead session checks every quoted line exists and joins repeats.
3. **Verify.** One agent per finding sees only the claim and tries to prove it wrong by reading
   the code.
4. **Merge.** Findings that one fix would solve are grouped.
5. **Hand out** and 6. **Reproduce.** Reproducer agents run each finding on the prepared build,
   with a normal input as a control. A download that is not on the dependency list is reported as
   a finding.
7. **Check** and 8. **Report.** Every draft is checked with commands, including that each quoted
   log line is in the raw log, and everything goes into one report.

Finders, verifiers and merges can only read files: they have no shell and no web access.
Reproducers have a shell, because they build and run code.

## What is in the folders

```
swarm-audit/
  SKILL.md        the map: the flow, the rules for every step, and what to read when (about 130 lines)
  steps.md        the detail of every step, one section each
  reference.md    time, sandbox and safety settings, dependencies, RocketRide notes
  kit.md          the agent definitions, worker tasks and templates, unpacked by one command
issue-draft/
  SKILL.md        the issue format, and how to write, check and collect drafts
```

## Install

1. Copy both folders, `swarm-audit` (four files) and `issue-draft` (one file), into
   `.claude/skills/` in the project you run Claude Code from. To have them in every project, use
   `~/.claude/skills/` instead.
2. Restart Claude Code.
3. Run `/swarm-audit`. On the first run it asks to create two agent files in `.claude/agents/`.
4. Add the safety settings it shows to `.claude/settings.json`.

## Safety settings

The skill shows you these blocks and checks them. The best place for them is
`.claude/settings.local.json` in the folder you run the audit from: it applies to that project
only, and you can remove them after the run.

**Deny rules, for every run.** They keep every agent's Read tool away from `.env` files and the
usual credential folders, and stop the usual form of a push.

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)", "Read(./.env.*)", "Read(**/.env)", "Read(**/.env.*)",
      "Read(~/.ssh/**)", "Read(~/.aws/**)", "Read(~/.config/gh/**)", "Read(~/.config/gcloud/**)",
      "Read(~/.azure/**)", "Read(~/.kube/**)", "Read(~/.gnupg/**)", "Read(~/.docker/config.json)",
      "Read(~/.netrc)", "Read(~/.npmrc)", "Read(~/.git-credentials)",
      "Bash(git push *)", "Bash(gh *)"
    ]
  }
}
```

**The sandbox, if you choose to run sandboxed.**

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "autoAllowBashIfSandboxed": true,
    "network": {
      "allowedDomains": [
        "registry.npmjs.org", "codeload.github.com", "objects.githubusercontent.com",
        "release-assets.githubusercontent.com", "pypi.org", "files.pythonhosted.org",
        "repo.maven.apache.org"
      ],
      "allowLocalBinding": true
    },
    "filesystem": {
      "denyRead": ["~/.ssh", "~/.aws", "~/.config/gh", "~/.config/gcloud", "~/.azure", "~/.kube", "~/.gnupg", "~/.netrc", "~/.git-credentials"]
    }
  }
}
```

- **allowedDomains** are the hosts on the dependency list. The list above is what the RocketRide
  build needs; the skill works out the list for your project and names any host that is missing.
- **allowLocalBinding** lets the software under test listen on a local port on macOS.
- **autoAllowBashIfSandboxed** lets sandboxed commands run without a prompt each.
- **failIfUnavailable** makes Claude Code stop instead of running unprotected where the sandbox
  does not exist.
- **Linux and WSL2** need `bubblewrap` and `socat` installed. **Windows:** the sandbox exists only
  inside WSL2.

**Optional,** so file writes in the run's folders do not prompt:
`{ "permissions": { "allow": ["Edit(./audit-runs/**)"] } }`.

**Your keys.** The skill lists the names (never the values) of key-like variables in your
environment and hides them from every command of the run, so the code under test cannot make real
calls with them. You can name ones to keep. It also turns off git's stored logins for the run's
commands. This lowers the risk; it does not remove every credential from a machine, which is one
more reason to prefer the sandbox or a machine without credentials.

## Sandboxed or not: your choice

The skill asks, and then checks what your machine really does.

| | Sandboxed (recommended) | Not sandboxed |
| --- | --- | --- |
| Shell commands can write | Only inside the working folder | Anywhere you can |
| Shell commands can reach | Localhost and the allowed hosts | The whole internet |
| A command that is refused | Is handed to you to run | Does not happen |
| A download from a host you did not allow | Is blocked and reported | Goes through; reported only if a log shows it |
| What limits the reproducers | The operating system | Their written rules and your permission mode |

Choose not sandboxed only where that is acceptable: a virtual machine, a container, a spare or
cloud machine with no credentials on it, or where the sandbox does not exist. Read only needs
neither: nothing is built or run. The report always says which mode was used.

## You need

- Claude Code with access to the Opus and Sonnet models;
- a written audit plan;
- a local clone of each repo, on the branch to audit;
- the project's build tools, if you want findings reproduced.

## What it asks

1. **The audit plan:** a file or pasted text saying what is in scope and what to check. The better
   the plan, the better the audit.
2. **The repos:** the folder of each repo on your machine, and the branch to audit.
3. **A time budget,** for example `1h` or `3h`, for reading and reproducing. The run stops when
   time is up and reports what it finished.
4. **Reproduce or not:** by default it runs the P0 and P1 findings for real; or choose read only.
5. **Where commands run:** sandboxed or not sandboxed. Asked only when it reproduces.

You can also say, without being asked: the build command, how long the build may take, whether
large installs such as torch are allowed, extra download hosts, which keys to keep, and what
hardware or services the machine has. Otherwise it uses defaults and shows them before it starts.

You can answer in one go:

```
/swarm-audit plans/my-section.md 2h
Repo: ~/code/my-repo, branch feat/my-branch
Reproduce: P0 and P1 only
Commands: sandboxed
```

## How time is handled

- Setting up and the build are outside the budget and reported separately.
- The lead reads the clock with a command and follows fixed marks: at 75 percent no new finders,
  at 80 percent no new reproducers, at 90 percent (or 10 minutes before the end) it wraps up, at
  100 percent the report is written and every agent is stopped.
- If reading is slow, at 40 and 60 percent it starts reproducing what is verified so far, so
  reproduction is not left without time.
- Each reproducer gets a hand-in time and stops itself.
- A reproducer needs about 20 minutes before wrap-up to be worth starting, so budgets under 45
  minutes are in practice read only.
- The report says how the time was spent and what time cut: code not read, findings not verified,
  findings not run.

## Results

Everything goes into `audit-runs/<name>/runs/run-001/`:

- `report.md`, read this first: a summary table, what running the code showed, and every issue
  draft. A finding that was verified by reading but could not be run is marked
  `NEEDS INVESTIGATION` with the reason, and its draft holds the steps to run;
- `issues/<id>.md`: one draft per finding;
- `summary.md` and `ledger.md`: the full record of the run.

Each reproducer's harness and raw logs are kept in `repro/evidence/`, so anyone can rerun a
finding. The build is kept in `audit-runs/<name>/builds/` and the package cache in
`audit-runs/cache/`; the report gives their size and the command that removes them.

Each draft starts with an audit record for the team (verdict, priority, whether it is private),
followed by the GitHub issue itself: Title, Labels, Description, Steps to Reproduce, Expected vs
Actual Behavior, Severity, Platform, Version / Environment, Screenshots / Logs.

## Before you start

- **Start small,** for example a few thousand lines read only.
- **Cost.** Up to 18 agents run at once for the whole budget (finders on Sonnet, the rest on
  Opus). It reports time, not money, so watch your usage on large scopes and long budgets.
- **The build takes time.** RocketRide's engine builds in about 7 minutes with a warm cache and
  about 50 minutes from scratch, plus package downloads. That time is outside the budget and is
  spent once per commit. The skill copies package caches you already have into its own cache
  folder to shorten it.
- **If the build fails,** the run goes on: findings an interpreter can run are still reproduced,
  the rest become `NEEDS INVESTIGATION: build failed` drafts, and the report names what failed. If
  you are at the keyboard it asks first whether you want to fix the build yourself.
- **Keep the machine awake** on a long run. A sleeping laptop stops the run while the deadline
  keeps moving.
- **The branch moves.** The skill records the branch's commit when the run starts and audits only
  that commit; the report names it.
- **Agents can be wrong.** Read every P0 and P1 before filing it, and check whether an issue
  already exists.
- **Private findings** must not go into a public tracker. Use a private security advisory.
- **Could not run** is not the same as false. Findings that need a browser, production services or
  special hardware often cannot be reproduced on a laptop.
- **Your code is sent to Anthropic's servers,** as in any Claude Code session.
