# Swarm audit: the steps

Read the section of the step you are about to do, in full, from its `## ` heading to the next one.
`grep -n '^## [A-Z]' "$SKILL_DIR/steps.md"` lists the sections. `SKILL.md` is the map and holds the rules that
apply to every step, including: start every shell command with the env line.

## Step A. Ask

Ask only for what the user has not given. The command's arguments may already hold the plan and
the time budget. Ask the questions together, repeat the answers back in the fixed layout below,
and get a yes before step B.

Before you ask, find out two things with commands, so you only offer what this machine can do:

- The system: `uname -s`, and on Linux `grep -qi microsoft /proc/version && echo WSL`.
- The names, never the values, of key-like variables in the environment:
  `awk 'BEGIN{for (k in ENVIRON) print k}' | grep -iE 'KEY|TOKEN|SECRET|PASSWORD|CREDENTIAL'`.

### The questions

1. **The audit plan.** A file or pasted text that says what is in scope and what to check.
2. **The repos.** Each repo's folder on this machine and the branch to audit. Record the branch's
   commit now (`git -C <folder> rev-parse <branch>`); every step reads and runs that commit. Given
   only a link, ask for the folder, or offer a clean checkout under `targets/<repo>`.
3. **The time budget,** any length, for example `45m`, `1h`, `3h` or `overnight, 8h`. It covers
   reading and reproducing. Turn it into minutes. It is the only stop. Under 20 minutes, say that
   wrapping up alone takes 10 and ask for at least 20.
4. **Reproduce or not.** Default: P0 and P1 first, then P2 and P3 while time lasts. The user may
   choose read only (the run stops after step 4, and nothing is built or run) or name the
   priorities.
5. **Where commands run.** Ask only when the run reproduces. Give both choices, in these words:

   - **Sandboxed (recommended).** Claude Code's sandbox limits every shell command: it can write
     only inside this working folder and the temporary folder, and reach only localhost and the
     download hosts you allow. A command it refuses is handed to you to run yourself. It does not
     cover the file tools (Read, Write, Edit); your permission settings and the deny rules do. It
     needs macOS, Linux or WSL2, and a few lines in your settings that I will show you.
   - **Not sandboxed.** Shell commands run as you, with your access to your files and to the
     internet. Only the reproducers' written rules and your permission mode limit them, and written
     rules are not a guard. Choose this on a machine where that is acceptable: a virtual machine, a
     container, a spare or cloud machine with no credentials on it; or where the sandbox does not
     exist.

   On Windows outside WSL2 the sandbox does not exist: say so, and offer WSL2, not sandboxed, or
   read only. Whatever the user picks, step B checks what the machine really does.

### What the user may add

Do not ask for these one by one. Use what the user gave, otherwise the default, and show every
line in the read-back so the user can change one.

| Setting | Default |
| --- | --- |
| Build command, and one test command per area | Taken from the project's own documentation in step D |
| Build allowance: how long step D may take | 90 minutes |
| Heavy installs: a package or download over about 1 GB, such as torch, CUDA wheels or model weights | Skipped and noted. Findings that need them become needs investigation |
| Extra download hosts to allow | None |
| Hardware and services this machine has for the run: a GPU, a database, a cloud account | None assumed |
| Keys in the environment (the names you listed above) | Hidden from every command of the run. The user may name ones to keep, for example a key for a test account |
| Reuse of package caches already on this machine (step D copies them into `audit-runs/cache/`) | Yes, when present |
| Unattended | No. If the user wants it, read "An unattended run" at the end of this file now |

### Read back

Show exactly this, filled in, and ask "Go ahead?".

```
Audit:           <name>
Plan:            <file, or "pasted text, saved as $A/plan.md">
Repos:           <folder> · branch <branch> · commit <short sha>        (one line per repo)
Time budget:     <N> minutes for reading and reproducing
Build:           prepared first, outside the budget, at most <M> minutes · <command, or "from the project's docs">
Reproduce:       <P0 and P1 first, then P2 and P3 while time lasts | read only | the priorities named>
Commands run:    <sandboxed | not sandboxed | none, read only>
Models:          finders on Sonnet; verifiers, merges and reproducers on Opus
Agents:          up to 18 at once (8 readers, 10 reproducers) for the whole budget; this can use a large share of your usage
Heavy installs:  <skipped and noted | allowed>
Cache reuse:     <yes | no>
This machine has: <hardware and services, or "nothing special">
Keys hidden:     <the variable names, or "none found">  ·  kept: <names, or "none">
Unattended:      <no | yes, parts: ...>
```

If the budget is under 45 minutes and the run reproduces, add one line under the block: "With this
budget there may be little or no time to reproduce. Reading comes first; what is not run is
reported as needs investigation." Do not estimate the run and do not ask for more time.

If the user chose not sandboxed, add: "Commands will run with your own access to this machine and
the internet. The report will say so."

### Save

- Name the audit after the plan: lowercase words joined by dashes, for example `engine-pipes`.
  `$A` is `<working folder>/audit-runs/<name>`, as an absolute path.
- **If `$A/answers.md` already exists,** read it and the newest run's ledger before you ask
  anything. If that run has not reached step 8, tell the user where it stopped and ask one thing:
  continue it, or start a new run. Continue means: skip the questions, keep its answers, and go to
  the step in the ledger's "Step now". A new run keeps the builds and the cache, and step C makes
  the next run folder.
- Write `$A/answers.md`: the read-back block, each repo's full commit, and the clock time of the
  user's yes (`date`). Save a pasted plan as `$A/plan.md`.
- Write `$A/env.sh`, the env file that every later command starts with:

  ```
  mkdir -p "<abs>/audit-runs/<name>" && cat > "<abs>/audit-runs/<name>/env.sh" <<'EOF'
  # swarm-audit env file. No secrets, ever. Use: . "<this file>" && <command>
  export A="<abs>/audit-runs/<name>"
  export SKILL_DIR="<absolute skill folder>"
  unset SSH_AUTH_SOCK <each key name listed above, except the ones the user keeps> 2>/dev/null || true
  export GIT_TERMINAL_PROMPT=0 GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null GH_CONFIG_DIR="$A/no-gh"
  EOF
  ```

  The `unset` line hides the user's keys from every command of the run; the `export` line keeps
  git and `gh` from using the user's stored logins. Later steps add lines to the file with
  `echo 'export NAME="value"' >> "$A/env.sh"`. Its last line must always succeed, because
  `. file && command` runs the command only if it does.
- From here on, ask the user nothing that step A did not settle, except where a later step says
  to.

## Step B. Check the machine

Find out, with commands, what this machine is and what it will let the run do, before any time is
spent. Write the results to `$A/machine.md`. Read "Sandbox and safety settings" in `reference.md`
first. In an unattended run, the table in "An unattended run" replaces any "ask the user" here.

### 1. Set up

- **Unpack the kit** into `$A/kit/` with the command at the top of `$SKILL_DIR/kit.md`. It must list
  ten files. Later steps copy from `$A/kit/`.
- **The `issue-draft` skill** must be installed (`.claude/skills/issue-draft/` in the project or in
  the home folder). If it is missing, stop and tell the user to install it. Add its folder to the
  env file as `ISSUE_DRAFT_DIR`.
- **The two agent types** (in a read-only run, `swarm-worker` only). If `swarm-worker` or `swarm-reproducer` is not among your agent types,
  or its file in `.claude/agents/` differs from the one in `$A/kit/` (`diff`), ask the user, then
  copy `$A/kit/swarm-worker.md` and `$A/kit/swarm-reproducer.md` into `.claude/agents/` with the
  Read and Write tools (the sandbox does not let a shell command write into `.claude/`). Claude
  Code usually picks up new agent files without a restart. If the type is still not offered, ask
  the user to restart Claude Code and run the skill again; step A's Save rule continues the run.

### 2. Record the machine

Run these and write what they print to `$A/machine.md`.

```
uname -srm
sw_vers 2>/dev/null || head -3 /etc/os-release 2>/dev/null
grep -qi microsoft /proc/version 2>/dev/null && echo "WSL"
getconf _NPROCESSORS_ONLN
sysctl -n hw.memsize 2>/dev/null || grep MemTotal /proc/meminfo
df -h . | tail -1
git --version; python3 --version; claude --version 2>/dev/null
pwd
```

- A space in the working folder's path: make a short symlink without one and use it everywhere.
- Free disk under 20 GB in a run that builds from source: tell the user the number. If they are
  present, ask whether to go on. Unattended: go on and note it.

### 3. Deny rules, in every run

Read `.claude/settings.json`, `.claude/settings.local.json` and `~/.claude/settings.json` and look
for the deny rules in `reference.md`. They keep every agent's Read tool away from `.env` files and
credential folders, and readers have a Read tool even though they have no shell. If one is missing,
show the block and ask the user to add it or to go on without it. You cannot edit settings files.
Record the answer.

### 4. The command mode, in a run that reproduces

Run the four probes in `reference.md` and write their output to `$A/machine.md`. Then:

| The user chose | The probes say | What you do |
| --- | --- | --- |
| Sandboxed | Sandbox active | Check the settings block is complete. Name anything missing to the user. Go on |
| Sandboxed | Not active | Stop. Show the settings block, or tell the user to turn it on with `/sandbox`, then restart Claude Code and run the skill again. If they would rather not, offer not sandboxed or read only, and record the new choice |
| Not sandboxed | Not active | Say once: "Commands run with your own access. Nothing but the reproducers' rules and your permission mode limits them." Offer the optional deny rules in `reference.md`. Go on |
| Not sandboxed | Sandbox active | Tell the user the sandbox is on, and treat the run as sandboxed. It is the safer of the two |
| Either | Probe 4 (localhost) failed | Reproducers cannot start a server. Show the `allowLocalBinding` line. If it still fails, say so in `REPRO-NOTES.md`; findings that need a server will come back COULD NOT RUN |

**One settings edit, not two.** In a sandboxed run, make a first list of hosts now, so the block
you show already holds them: with a `find` by name, see which of the "Declared in" files of
"Usual files, hosts and cache variables" in `reference.md` exist in the repos, and take their usual
hosts from that table. Step D completes the list and names only the hosts still missing.

**Permission prompts.** Tell the user, in both modes: you and the reproducers write files with the
Write and Edit tools, which the sandbox does not cover, so each may prompt unless their permission
mode accepts edits. They can add the allow rule in `reference.md` for the `audit-runs` folder. A
prompt that nobody answers holds up the worker that asked, and the clock keeps running.

On Linux and WSL2 the sandbox needs `bubblewrap` and `socat`. If `command -v bwrap` or
`command -v socat` prints nothing, give the user the install command for their system; you do not
run `sudo`.

Write one line at the top of `$A/machine.md`: `Commands run: sandboxed` or `Commands run: not
sandboxed`, with the time; in a read-only run, `Commands run: none, read only`. Every later step
reads that line, never the user's first answer.

### 5. Tools

- `git` and `python3` must exist. Without `python3`, the checks in steps 2, 3 and 7 use shell
  tools only.
- The build's own tools are checked in step D, from the project's documentation.
- Pick the port range for reproducers: 50 ports per task, starting at 42000. Check the first block
  is free: `lsof -nP -iTCP:42000-42049 -sTCP:LISTEN 2>/dev/null || ss -ltn 2>/dev/null | grep -E ':420[0-4][0-9] '`
  prints nothing. If it prints, move the start up by 1000 and check again.

### 6. A long run

For a budget over two hours, tell the user once: keep the machine awake and on power, because a
sleeping machine stops the run while the deadline keeps moving. On macOS they can run
`caffeinate -i` in another terminal. You do not change the machine's power settings.

### 7. Tell the user

One short block: the machine, the command mode the probes showed, the deny rules, free disk, and
anything they must do before step D. In a read-only run, do items 1, 2 and 3 and write the
`Commands run:` line.

## Step C. Prepare the audit

Turn the plan into the files every worker reads. Nothing here runs the code under audit.

1. **Check the repos first.** Each is at the agreed commit (`git -C <repo> rev-parse HEAD`), and
   no file in scope has uncommitted changes (`git -C <repo> status --short -- <paths>`). If a repo
   is on another commit, do not check it out over the user's work: make a clean checkout of the
   audited commit under `targets/<repo>`, say so, and use that folder everywhere below: in
   `pack.md`, in `files.txt` and as each reader's repo folder. Stop if a file in scope has
   uncommitted changes.
2. **Write `$A/pack.md`** from `$A/kit/pack.md` (copy it with `cp`, then fill it). Its ten numbered
   sections are cited by the tasks, so keep the numbers: 1 the plan; 2 each repo's folder and
   commit; 3 in scope; 4 out of scope; 5 untrusted input; 6 what is not a finding; 7 the priority
   rubric; 8 checks per area; 9 the area map; 10 dependencies, filled in by step D. Use the plan's
   rubric if it has one, otherwise the default in the template. If `pack.md` exists from an earlier
   run and the plan or a commit has changed, keep the old one as `pack.before-run-NNN.md` and write
   a new one.
3. **Keep the plan's known problems out of `pack.md`.** Put them in the ledger's "Known problems"
   table when item 6 has made it; a finder that is told a problem is not an independent check of
   it.
4. **Write `$A/files.txt` with a command:** every source file in scope with its line count, in the
   order the plan lists its areas. If the plan gives no order, put the code that takes untrusted
   input (section 5) and the entry points first. This order is the reading order, so when time runs
   out the most important code has been read.
5. **Copy the tasks,** unchanged, with a command:

   ```
   mkdir -p "$A/tasks"
   cp "$A/kit/finder.md" "$A/kit/verifier.md" "$A/kit/merge.md" "$A/kit/reproducer.md" "$A/tasks/"
   { cat "$A/kit/issue-additions.md"; echo; awk '/^```$/{ if(on){exit} getline; if($0 ~ /^# Issue draft format/){on=1; print}; next } on{print}' "$ISSUE_DRAFT_DIR/SKILL.md"; } > "$A/tasks/issue-format.md"
   grep -c '^### Steps to Reproduce' "$A/tasks/issue-format.md"
   ```

   `issue-format.md` is the audit's additions followed by the "Issue draft format" block of the
   `issue-draft` skill, taken out by the `awk` line. Where they differ, the additions win, as their
   first line says. The last command must print `1`; if it prints `0`, the block was not found:
   stop and tell the user their `issue-draft` skill is not the version this skill expects.
6. **Create the run folder:** the next free `$A/runs/run-NNN/`, with `slices/`, `findings/`,
   `claims/`, `verdicts/`, `merges/`, `issues/`, `checks/`, and `ledger.md` copied from
   `$A/kit/ledger.md`.
   Add `RUN` and `R` (`$RUN/repro`) to the env file. Fill the ledger's run state from
   `$A/answers.md`, the first line of `$A/machine.md`, and the paths in the env file.
7. **Record the time** setting up took so far (from the user's yes in `answers.md` to now), in the
   ledger.

Then: a run that reproduces goes to step D, and no finder starts before step D ends. A read-only
run starts the clock now ("Time" in `reference.md`) and goes to step 1.

## Step D. Prepare the build

Make the code under audit runnable once, before the audit clock starts, so the time budget is
spent on reading and reproducing and not on compiling and downloading. Done once per commit and
reused by every later run. Read "Dependencies and the environment" in `reference.md` first, and
"Project notes: RocketRide repos" there for a RocketRide repo.

This step has its own clock: the **build allowance** from `$A/answers.md` (90 minutes by default).
Record when it starts. With several repos, do items 5 to 9 for each one; one allowance covers them
all. Every command here obeys the command mode in `$A/machine.md`: in a sandboxed run, a refused
command is handled as "When a command is refused" in `reference.md` says, and never retried
another way.

A foreground command stops after two minutes unless you set the Bash tool's `timeout` (at most ten
minutes). Run anything longer in the background (`run_in_background`), with `timeout` set to its
maximum (7200000) and its output in a log file; without it a background command can be stopped
after 30 minutes. Record the id of every background command in the ledger. A build that would
take over two hours cannot be prepared by this skill: go on with no build, or the user builds it
and you reuse it (item 5).

### 1. Find the commands

Use the build command and test commands the user gave. Otherwise read the project's own
documentation, in this order: `README`, `CONTRIBUTING`, the docs folder, the CI workflow files,
then `Makefile` or the scripts in `package.json`. You may read these; they are not the code under
audit. Record each command and where you found it in section 10 of `pack.md`. If nothing documents
a build: ask the user if they are present, otherwise go on with no build.

### 2. Write the dependency list

Follow "Collect the list, with commands" in `reference.md`: collect the dependency files of the
in-scope areas, add the build's own downloads, search for run-time downloads, and list the
hardware and services the software needs. Write it all as section 10 of `pack.md`, "Dependencies",
with the host each download comes from and a status for each row. This list is written before
anything is built, because it decides which hosts must be reachable.

### 3. Check the hosts

For each host in the list, from inside the command mode the run uses:

```
curl -sS -m 10 -o /dev/null -I https://<host> && echo "<host> ok" || echo "<host> REFUSED"
```

- **Sandboxed:** a refused host is missing from `allowedDomains`, or the machine is offline. Give
  the user the full list of missing hosts in one message, as the JSON line to add. Wait for them if
  they are present, then check again. If the check still fails after they changed the setting, ask
  them to restart Claude Code and run the skill again; step A's Save rule continues from here.
- **Not sandboxed:** a refused host means the machine cannot reach it. Tell the user.
- A host that cannot be reached is recorded in section 10. What needs it will fail, and is
  reported as not run. It never stops the run.
- A host first seen later, in a build log or a refusal, joins the list the same way.
- If Claude Code asks whether to allow a host that is not on the list, the answer is the user's.
  A host they allow joins the list. Never suggest allowing a host just to get past an error.

### 4. Add the cache variables to the env file

Follow "The env file" in `reference.md`. The variables point every package store and run-time
download at `audit-runs/cache/`, through environment variables only, never a tool's global
configuration. The env file holds no secret.

If cache reuse is on in `answers.md`, copy the caches the machine already has into
`audit-runs/cache/` now, as "Reusing caches the machine already has" in `reference.md` says. A warm
cache can turn a 50-minute build into a few minutes.

### 5. Reuse a build if there is one

`B` is `$A/builds/<repo>-<short commit>`; add it to the env file. With several repos, add one
variable for each, `B_<repo>` with every character that is not a letter, digit or underscore
replaced by `_`, and start each command that uses a build with `B="$B_<that repo>" &&`. A task
uses the build of its finding's repo, from the area map. If `$B/BUILD.md`
says `green`, and `git -C "$B/clone" rev-parse HEAD` is the audited commit, and
`git -C "$B/clone" status --short` prints nothing, and the built program is still there, and
`BUILD.md` names the same system and architecture as `$A/machine.md`: skip items 6 and 7 and go to
item 8.

### 6. Clone

```
mkdir -p "$B/build-logs"
git clone --template= <the repo folder from step C> "$B/clone" && git -C "$B/clone" checkout --detach <commit>
```

A full clone, never a linked worktree: build tools write into the tree. The empty template keeps
git from writing sample hooks, which the sandbox protects. Submodules and large files are fetched
here if the project uses them (`git submodule update --init`, `git lfs pull`), from the hosts in
the dependency list.

### 7. Build

Run the documented build, from source, in the background:

```
. "<abs>/env.sh" && L="$B/build-logs/attempt-<n>.log" && { ( export PATH="$AUDIT_CACHE/build-venv/bin:$PATH" && cd "$B/clone" && <build command> ) > "$L" 2>&1; echo "exit=$?" >> "$L"; }
```

The log is done when its last line is `exit=<status>`. A background command that ended with no
`exit=` line was cut off, not finished.

Start a timer for what is left of the build allowance, also in the background:
`sleep <seconds>; echo "BUILD ALLOWANCE OVER"`. You are woken by whichever ends first. When the
build ends first, stop the timer (TaskStop with its id).

Build tools the project needs and the machine lacks go into a private virtual environment,
`$AUDIT_CACHE/build-venv`, which is on `PATH` for the build command only, never into the system.

When the build fails, read the end of the log and fix one cause at a time, up to three attempts,
each with its own log. Start another attempt only if the allowance left is longer than the last
attempt took, unless the fix lets the build go on from where it stopped.

| The log shows | Cause | What you do |
| --- | --- | --- |
| `Could not resolve host`, a proxy `403`, `ENOTFOUND`, `ETIMEDOUT` | A host that is not allowed or not reachable | Add it to the dependency list and name it to the user (item 3) |
| `Operation not permitted`, `EPERM`, `EACCES` or `Read-only file system` on a path outside the working folder | A tool writes to its usual place in the home folder | Find that tool's cache or home variable, add it to the env file, build again |
| The same on a path under `.git/hooks/` or `.claude/` | A path the sandbox protects | Give the user the exact command to run |
| `command not found`, a missing Python module | A missing build tool | A Python tool goes into the build venv. For a system package, give the user the install command; you do not run `sudo` |
| `No space left on device` | Disk full | Stop the build and tell the user the sizes (`du -sh "$AUDIT_CACHE" "$B"`) |
| A compiler or test error in the project's own code | The commit does not build on this machine | Not yours to fix. Go to no build at once (ask first if the user is present). The report states it |
| A heavy install starting, with heavy installs set to skipped | A package or download over about 1 GB | Stop it if the build can go on without it, and note it. Otherwise ask the user |

When the build is still not green after three attempts, or the allowance is over:

- If the user is present, show the last error and ask once: fix it themselves and build again, give
  more time (add it to the allowance and start the timer again), or go on with no build.
- Otherwise go on with **no build**: reproducers get only findings that an interpreter can run
  against the source, and every finding that needs the built program gets a needs investigation
  draft with reason `build failed` (step 5).
- Stop the build: TaskStop on its background command, then `[ -n "$B" ] && pkill -f -- "$B/clone"`.
  Keep every log.

### 8. Warm up

Do this on a reused build too. The warm-up counts against the build allowance: when that is over,
ask the user if present, otherwise record what was not warmed up and go on.

1. Start the built program once, the way its documentation says. A program that keeps running
   (a server) is started in the background; wait for its ready line or its port, then stop it.
2. Run one existing test file per in-scope area, chosen from the plan. Never a whole package or the
   full suite: one file. Before running it, look at what it would install; skip a test that would
   pull a heavy install when those are set to skipped, and note it.
3. Fetch the run-time downloads the dependency list names (token tables, small models), with the
   cache variables set.
4. Start the program a second time and run the same test files again. This time nothing may be
   installed or downloaded. If something is, its cache variable is missing from the env file: fix
   it and repeat.
5. If the software needs settings to start, give it dummy values in the env file. Take the names,
   never the values, from the project's example file:
   `sed -n 's/^\([A-Za-z_][A-Za-z0-9_]*\)=.*/\1/p' "$B/clone/.env.example"`. Never read a real `.env`. If a
   deny rule refuses that command, ask the user for the names. If the software needs a real
   service or key to start at all, record that under "Hardware and services" in section 10.
6. Note for the reproducers: how the software loads its source, what it installed by itself, how to
   run one test, and how a crash differs from an ordinary failure (exit status, signal).

**With no build,** still warm up against the source: make one shared virtual environment in the
cache from the in-scope requirements (heavy installs skipped), import one module per area with the
interpreter, and record those commands and which modules need compiled code and so cannot run.
Reproducers then install nothing inside the time budget.

A warm-up test that fails for a reason of its own is not a build failure. Record it; it may be a
finding the readers also report.

### 9. Record and start the clock

Write `$B/BUILD.md`: the repo and commit; the system and architecture; the build command and where
it came from; each attempt and its result; what the warm-up ran and installed; the time this step
took; the size of the build and of the cache (`du -sh`); and the state on the first line, one of:

- `green`: the dependency list is written, the built program starts, and the warm-up ran.
- `no build: <reason>`: the run goes on with interpreter-only reproduction.

Put the state and the time in the ledger. Check the allowance timer is stopped.

Last, still before the clock starts, **write `$R/REPRO-NOTES.md`** from `$A/kit/repro-notes.md`,
only with commands you ran in this step and what they printed, and copy `$A/tasks/reproducer.md`
and `$A/tasks/issue-format.md` into `$R/tasks/`. For a RocketRide repo, put in what applies from
the project notes. With no build, the notes hold the interpreter commands from the warm-up and
which modules cannot run. Reproducers read this file first, so writing it now keeps it out of
the time budget.

Then start the audit clock ("Time" in `reference.md`) and go to step 1.

## Steps 1 to 4. Read

Readers only read. Start each one with the Agent tool, `subagent_type: swarm-worker`: finders on
the agent's own model, verifiers and merges with `model: "opus"`. Use this prompt:

> Task id: `<id>`. Audit folder: `<$A>`. Repo folder: `<repo>`. Read `pack.md` and
> `tasks/<finder|verifier|merge>.md` in the audit folder and do that task for `runs/<run>/<input>`.

The input is `slices/<id>.txt` for a finder, `claims/<id>.md` for a verifier, and
`merge-input-<pass>.md` for a merge. Save a merge's answer to `merges/<task id>.md`. A finder's prompt adds: "Aim: `<the pass's aim>`. You may
report any real problem, not only ones that match the aim."

Read the clock before every batch ("Time" in `reference.md`). Add each task to the ledger's task
table when you queue it, and its agent id when you start it.

### Step 1. Find

With a command, walk `files.txt` in its order into `slices/<id>.txt`, closing a slice near 3,000
lines and splitting a larger file into line ranges. Start finders in slice order, so the code the
plan puts first is read first.

Run two passes. Finders never see earlier findings.

- **Pass 1** aims at problems inside the code: logic, error handling, leaked resources.
- **Pass 2** aims at problems between parts: lifecycle, concurrency, state, what one part assumes
  of another. Cut its slices to start halfway through the pass 1 slices, with the files pass 1 did
  not fully review first. It starts when every pass 1 finder is done.

Queue every known problem from the plan as a pass 1 verifier at the start, with a claim card you
write from the plan's words. Save each finder's answer to `findings/<task id>.md` at once.

### Step 2. Deduplicate

For each finding as it arrives:

1. **Check its quote.** Write each quoted line to its own file, `$RUN/checks/<id>-<n>.txt`, with
   the Write tool, never into a command, and run
   `grep -nF -f "$RUN/checks/<id>-<n>.txt" "<repo folder>/<path>"`. The line is at the line number
   the finding names: good. Found once elsewhere in the file: fix the line number. No quote of the
   finding is found: mark it `citation_invalid`. It never becomes an issue; the report counts it.
2. **Look for a duplicate.** A duplicate has the same faulty behaviour, the same trigger and the
   same defect. Nearby lines are only a hint. If unsure, keep both. Add a duplicate to the existing
   row as "also found by".
3. **Anything else gets a row** with status `to verify`, and a claim card `claims/<id>.md` that
   holds the claim, location, trigger and harm only: not the finder's evidence, priority or name.
   Queue its verifier at once, ordered by the finder's priority.

### Step 3. Verify

Save each answer to `verdicts/<id>.md` and check its quotes the same way as in step 2. Set the
status from the first row that fits:

| The verifier says | Status |
| --- | --- |
| "Intended or known: yes", with a quote that checks out. This row wins over the others | `by design`: not reproduced, and listed in the report's Not filed table with the quote |
| A no to one of the first three, with counter-evidence whose quotes check out | `refuted` |
| Yes to all of the first three | `verified with code` |
| Unsure, and no "no" | `needs investigation` |
| No answer, or evidence that does not check out | Start it once more, then `incomplete` |

- "Intended or known: unsure" changes nothing; it is carried into the draft.
- If the verifier refutes the claim but confirms a smaller part, add a row `<id>b` with status
  `to verify`, write its claim card from the verifier's "Claim as the evidence supports it", and
  queue one verifier for it.
- A reader stopped by the model's safety safeguards is not restarted: its task is
  `stopped: safeguards`. A finding whose verifier was stopped gets the status
  `stopped: safeguards` too. It stays out of steps 4 to 6, so it is never handed to another worker,
  and it gets a needs investigation draft written from its claim card, with the reason
  `stopped by safeguards`.
- The verifier's "Private" line is the finding's Private value from here on. You do not decide it.
- From here on, a finding's priority is the verifier's, not the finder's.

### Step 4. Merge

Per pass, write `merge-input-<pass>.md` with that pass's `verified with code` and
`needs investigation` rows (id, claim, location, the verifier's "Claim as the evidence supports
it"), and start one merge. Mark the others in each group as merged into the kept one, and keep
every distinct trigger and path in the kept row.

- **Pass 2's input** also holds the rows already kept by earlier merges, so a repeat is not
  reproduced twice.
- **An interim merge** runs at the 40 percent mark, and again at the 60 percent mark, in a run that
  reproduces, if the pass 1 merge has not started and at least one finding is verified and not yet
  in a merge. Its input, `merge-input-interim-<mark>.md`, is what is verified so far. Each later
  merge's input holds the rows earlier merges kept.
- **In every merge, a finding already given to a reproducer stays kept.** If a group holds two such
  findings, keep both and record them as related. A finding merged into one that is already
  running, with a trigger that finding's card lacks, gets its own reproducer task if the 80 mark
  has not passed.

### Needs investigation drafts

A finding that was verified by reading but not run still gets a draft, so the engineer has the
steps to run. Steps 5 to 7 and the wrap-up use this section too. Assemble the draft with a script
from the verdict file, in the format of `$A/tasks/issue-format.md` (the variant of the format that
fits the finding's repo), adding nothing of your own, and save it to `$RUN/issues/<id>.md`:

- **Audit record:** Number: the next free one. Source: the finding id. Audit title: the verifier's
  Title. Audit label and Recommended: the verifier's priority. Verdict
  `NEEDS INVESTIGATION: <reason>`, with the reason one of `read only`, `not chosen` (outside the
  priorities the user asked to run), `build failed`, `needs <hardware or service>`,
  `stopped by safeguards`, `out of time`, `incomplete` (its reproducer gave no usable answer).
  Private: the verifier's. File in: from the area map. Action `hold`.
- **Severity:** the verifier's priority, in the format's exact option text.
- **From the verifier:** Title and Description from its Title, What is wrong and Why it matters.
  Why this severity: its Reason. Steps to Reproduce from its How to run it, under the format's rule
  for a finding nobody has run. Screenshots / Logs hold its quotes, labelled "Code, not a log".
- **Fixed text for the rest:** Labels `bug` plus the area label. Expected: the control from How to
  run it. Actual: "Not run yet; the verifier's reason: <Reason>". Suggested fix: "Not assessed".
  Stubs and limits: "Not run." Platform: all ticked. Version / Environment: "<repo> at <commit>,
  not run", from `pack.md`.

Step 7 runs check 1 on these drafts and skips checks 2 to 5.

### Read only

In a read-only run the reason is always `read only`, also at the wrap-up mark. Write a draft for
every kept finding, and for verified findings whose merge did not run, unmerged. Go to step 8.

## Steps 5 to 7. Reproduce

Reproducers run the real code. They obey the command mode on the first line of `$A/machine.md`,
and in both modes the same written rules. Read the clock before every batch ("Time" in
`reference.md`): no new reproducer after the 80 mark (`T80` in `clock.env`). Findings that are not run get a draft as "Needs investigation drafts" above says.

### Step 5. Hand out

Item 2 is done once, before the first reproducer. Items 1 and 3 are done after each merge. A
finding with the status `stopped: safeguards` is never chosen.

1. **Choose what to run:** the kept `verified with code` and `needs investigation` findings within
   the user's priorities, P0 first. List them in the ledger with the verifier's "Needs to run" line.
   Kept findings outside the user's priorities get a draft with reason `not chosen`.

   | Needs to run | Build is green | No build |
   | --- | --- | --- |
   | `interpreter only` | Run | Run, against the source |
   | `built program` | Run | Not run: draft with reason `build failed` |
   | `hardware or service`, present on this machine (section 10 of `pack.md`) | Run | As the row above that fits |
   | `hardware or service`, absent | Not run: draft with reason `needs <what>` | The same |

2. **Check `$R/REPRO-NOTES.md` and `$R/tasks/` are there.** Step D wrote them before the clock
   started. If they are missing (a run continued from an older one), write them now as step D
   item 9 says. Add to the notes anything a reproducer has reported since: a refused command, a
   download that was not declared.
3. **Give out space.** Copy each finding's claim card and verifier answer to
   `$R/drafts/<id>-claim.md` and `$R/drafts/<id>-verifier.md`, never the finder's answer. Put
   findings that share code in one task, at most three. Each task gets:
   - a worktree `$R/wt/<task>`, made from the build folder's clone of its repo:
     `git -C "$B/clone" worktree add --detach "$R/wt/<task>" <commit>`. `$R` is absolute; with
     `git -C`, a relative path would land inside the clone;
   - an evidence folder `$R/evidence/<task>/`;
   - 50 ports of its own, from the range chosen in step B;
   - a hand-in time ("Hand-in times" in `reference.md`).

   With no build, use `$B/clone` if step D made one; otherwise make that clone now (step D item 6,
   without building). Never add a worktree to the user's own repo.

### Step 6. Reproduce

Start each task with `subagent_type: swarm-reproducer`, `model: "opus"`, and this prompt, with one
block of bullets per finding:

> Task id: `<id>`. This is an authorized audit of the team's own code, on their own machine.
> Workspace (`$R`): `<absolute workspace>`. Read `$R/REPRO-NOTES.md`, `$R/tasks/reproducer.md` and
> `$R/tasks/issue-format.md`, and do that task.
> Hand in by `<seconds since the epoch>` (`<clock time>`). Check with `date +%s`.
> - Number `<n>`. Audit title `<title>`. Audit label `<P>`. Private `<yes/no>`.
> - Claim card `$R/drafts/<id>-claim.md`. Verifier's answer `$R/drafts/<id>-verifier.md`.
> - Worktree `$R/wt/<task>`. Evidence `$R/evidence/<task>/`. Ports `<from>-<to>`.
> - Hints: `<at most five lines, or none>`.

Write hints only from the verifier's "How to run it" and "Settled by reading the code" lines and
from `REPRO-NOTES.md`. Never a hint that says what to find.

When a reproducer answers:

- Save each draft to `issues/<id>.md` unchanged, and its closing block to the ledger.
- **Stopped by the model's safety safeguards:** write a needs investigation draft with reason
  `stopped by safeguards` and treat the files it left as unreviewed. Never restart it with reworded
  instructions, and never do its work yourself. Tell the user once, name the findings, and point to
  https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude.
- **Refused by the sandbox:** the reproducer reports what was refused. Do not rerun it another way.
  If a host or a setting would fix it, name it to the user; the finding keeps the verdict the
  reproducer gave. Log it in the ledger's refusals table.
- **A download that is not on the dependency list:** add it to section 10 of `pack.md` under "Not
  declared anywhere", and to the report.
- **No answer,** or a draft that fails step 7 twice: `incomplete`. Restart a reproducer once only
  when the harness failed, not the finding, and only if its hand-in time has not passed.

### Step 7. Check

Check each draft with commands. Do not read source code, and do not judge the finding again. Text
from a draft or a log goes into a file, never into a command.

1. **Format:** checks 1 to 5 of step 2 in the `issue-draft` skill, and the Verdict is one of the
   allowed words. For every draft.
2. **Logs:** every line in the logs code block is in a log the closing block names. Write the
   block's lines, without empty ones, to `$RUN/checks/<id>-log.txt` with the Write tool, then
   `cat <the named logs> > "$RUN/checks/<id>-all.log" && grep -Fxv -f "$RUN/checks/<id>-all.log" "$RUN/checks/<id>-log.txt"`
   must print nothing: it prints each quoted line that is not, whole, in a log. For REPRODUCED,
   PARTLY REPRODUCED and NOT REPRODUCED the block has at least one line, and each named log exists
   and ends with an exit status. For COULD NOT RUN and
   `NEEDS INVESTIGATION: out of time` the block may be "_No response_", and a log of a run that was
   stopped need not end with an exit status.
3. **Commands:** for REPRODUCED, PARTLY REPRODUCED and NOT REPRODUCED, the script in the last step
   of Steps to Reproduce exists in the evidence folder.
4. **Commits:** every commit the draft names exists (`git -C "$B/clone" cat-file -e <sha>`, or the
   repo folder from step C when there is no build folder).
5. **Clean-up:** nothing of this task still runs (`pgrep -fl -- "$R/(wt|evidence)/<task>"` prints
   nothing), and this task's ports are free. Other tasks' processes are not this draft's fault.

On a failure, send the reproducer one message (SendMessage) that names what failed, and save its
corrected draft. A second failure is `incomplete`. Change nothing in a draft yourself. After the
wrap-up mark there is no second round: a draft that fails is `incomplete`, and the report says
which check it failed.

## Step 8. Report

Report what was found as it is. Do not search for existing issues; the engineer who files does.
Add no facts of your own: every sentence about a finding comes from a draft or the ledger.

### 1. `report.md`, in the run folder

Follow step 3 of the `issue-draft` skill, with the drafts and their audit records unchanged, and
add these parts. Where the order below differs from that skill's, this order wins.

- **Opening:** how many findings were verified by reading and how many were run, at which commit,
  and one line: "Commands ran sandboxed" or "Commands ran not sandboxed, by the user's choice".
- **Result,** before the Summary: one row per verdict with its count and issue numbers, and
  `NEEDS INVESTIGATION` split by reason.
- **Summary** columns: number, title, audit label, verdict, recommended, area, private, action.
  Sort by recommended label, then verdict (reproduced before partly), then number.
- **What running changed:** only what running showed that reading did not, most important first: a
  priority that moved and why, a claim that is wider or narrower than the audit said, a trigger
  nobody can reach, a new bug found on the way.
- **How the issues were run:** the commit; the build, or why there was none; the time table from
  "Time" in `reference.md`; the command mode and what it means (for not sandboxed, the sentences
  under "Not sandboxed: what to tell the user" in `reference.md`); the hosts that were allowed;
  heavy installs skipped; downloads that were not declared; commands that were refused; stubs and
  limits shared by every issue; the size of the build folder and the cache, and the command that
  removes them.
- **The drafts:** reproduced and partly reproduced first, then the needs investigation drafts
  grouped by reason, then could not run, then not reproduced.
- **Incomplete:** findings whose worker gave no usable answer, each with its claim, the stage it
  stopped at, and the check it failed if a draft was rejected.
- **Found, not verified:** findings that time cut before a verifier read them, P0 and P1 claims
  first, each with the finder's claim, location and label, and marked "unchecked claim".
- **Not filed:** `by design` findings with their quotes, and `refuted` findings that the finder
  first labelled P0 or P1, with the verifier's reason.

### 2. `summary.md`

In the run folder. Findings by status, with the count of `citation_invalid`. Verdicts by priority. Refuted findings first labelled P0 or P1, with the
verifier's reason. The plan's known problems and their status. Safeguard stops and findings not
run. Coverage: slices and lines read, files fully, partly and not reviewed, and slices time cut.
Workers started, finished and stopped, by kind. The time table.

### 3. Leave the machine as you found it

- No file in scope changed in the user's repos (`git -C <repo> status --short -- <paths>`).
- If a build folder exists, its clone is clean (`git -C "$B/clone" status --short`).
- Nothing from the run still runs: `pgrep -fl -- "audit-runs/<name>/(builds|runs)/"` prints
  nothing, and both timers are stopped. If something still runs, stop it as "Stopping a worker or
  a timer" in `reference.md` says, and record it.

### 4. Tell the user

What was reproduced, what was not run and why, what they need to decide, and where `report.md` is.
Say what the words mean:

- `verified with code`: a second worker read the code and could not disprove it.
- `REPRODUCED`: one reproducer ran it with a control and saw it. It can still be wrong. Its harness
  and logs are kept, and every quoted log line was checked against the raw log.
- `by design`: a comment, docstring or commit says the behaviour is intended.
- `NEEDS INVESTIGATION`: not run. The draft says why and how to run it.
- A safeguard stop means not run, not false.

Say also: reproductions may use stubs or shortened timers, named in each draft; the code that
agents read and run is sent to Anthropic's servers, as in any Claude Code session; how the time
was spent, including what time cut; and that settings added for this run (the sandbox block, the
allow rule) can be removed now if the user does not want them for other work.

### 5. Post nothing

The engineer files the issues. A private issue never goes to a public tracker, and a report that
holds one stays a local file.

## An unattended run

The user says the run is unattended and gives the parts to audit. You ask everything in step A,
get one yes, and then ask nothing more until the end.

### In step A, also ask

- The parts, in order. Each part is a slice of the plan with its own scope.
- One total time budget for all parts.

Add to the read-back: the parts in order, and each part's share of the budget. Share the budget by
the lines in scope of each part (count them with a command), with at least 20 minutes a part. If
the budget is under 20 minutes a part, say so and ask the user to join parts or give more time.
Time a part does not use passes to the next one.

**Before the user leaves,** check that nothing will stop to ask: the permission mode or the allow
rules must cover the Write and Edit tools in `audit-runs/`, and, in a run that is not sandboxed,
the reproducers' shell commands. A prompt that nobody answers holds the run until someone answers
it, while the deadline keeps moving. If the settings do not cover this, say so and do not start
unattended.

### How it runs

- Steps B and D run once, first, for all parts together. Step D's time is outside the budget, as
  always, and its allowance still applies.
- Step C: items 1, 2, 3 and 5 once; items 4, 6 and 7 for each part. So each part has its own
  `files.txt` (kept in its run folder), run folder, ledger and `clock.env`, made from that part's
  share of the budget.
- Each part reproduces its own findings inside its own clock.
- Reread `SKILL.md` and the step's section before each part.
- Keep `$A/progress.md`: the parts done with their time, the part in progress, and the totals
  against the budget.

### Where a step would wait for the user

Take the cautious choice, record it in the ledger, and say it in the report.

| What happens | What you do |
| --- | --- |
| The user chose sandboxed, and the probes say the sandbox is not active | Read only. Nothing is built or run |
| The user chose not sandboxed in step A | Run as chosen. It was their decision, made before the run |
| A deny rule is missing | Go on, and say so in the report |
| A host is refused | Go on. What needs it is recorded as not run |
| A command is refused by the sandbox | Record it and go on. Never retry it another way |
| A heavy install would start | Skip it and note it, unless the user allowed heavy installs |
| The build fails three times, its allowance is over, or the commit does not build | Go on with no build |
| Free disk is low | Go on and note it. Stop a build that fills the disk |
| A file outside scope changed | Go on |
| A file in scope changed | Stop that part, write what is in, go to the next part |
| A step fails three times | Go to the next part |

### The end

Write nothing outside the audit folder, the cache folder and the workspace. Stop when the parts are
done or the time is up: check the drafts that are in, write the report, and write what is left to
`progress.md`.
