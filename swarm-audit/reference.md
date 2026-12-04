# Swarm audit: reference

Four sections: Time; Sandbox and safety settings; Dependencies and the environment; Project notes:
RocketRide repos. `SKILL.md` says which section to read before which step. Read a section in full,
from its `## ` heading to the next one (`grep -n '^## [A-Z]' "$SKILL_DIR/reference.md"`).

## Time

The time budget is the only stop. You cannot feel time pass, so every time decision comes from a
command, never from a guess.

### Three clocks

| Clock | Covers | Limit | Recorded in |
| --- | --- | --- | --- |
| Setting up | Steps A, B and C | None | The ledger |
| The build | Step D | The build allowance, 90 minutes by default | `BUILD.md` and the ledger |
| The audit | Steps 1 to 8 | The time budget | `$RUN/clock.env` and the ledger |

The report gives all three, so the user sees what the build cost apart from the audit.

### Starting the audit clock

Start it when step D ends, green or with no build. In a read-only run, when step C ends. Never
earlier, and never start it again in the same run.

```
MIN=<budget in minutes>; S=$(date +%s); E=$((S+MIN*60)); W=$((MIN*6)); [ "$W" -lt 600 ] && W=600; T90=$((E-W))
m(){ t=$((S+MIN*$1)); [ "$t" -gt "$T90" ] && t=$T90; echo "$t"; }
T80=$(m 48); X=$((T90-1200)); [ "$X" -lt "$T80" ] && T80=$X
{ echo "START=$S"; echo "T40=$(m 24)"; echo "T60=$(m 36)"; echo "T75=$(m 45)"; echo "T80=$T80"; echo "T90=$T90"; echo "END=$E"; } > "$RUN/clock.env"
```

`T90` is the **wrap-up mark**: 90 percent of the budget, or 10 minutes before the end if that is
earlier. No other mark is later than it. `T80` is 80 percent, or 20 minutes before the wrap-up
mark if that is earlier, because a reproducer started later could not finish. In a budget under 45
minutes `T80` can fall at or before the start: then no reproducer runs, as step A told the user.

Then start two timers as background commands, with the Bash tool's `timeout` at its maximum
(7200000), and write their ids in the ledger. Each wakes you
when it ends, even if no worker has come back:

```
. "$RUN/clock.env"; D=$((T90-$(date +%s))); if [ "$D" -gt 6600 ]; then sleep 6600; echo "TIMER RELAY: start the wrap-up timer again"; else [ "$D" -gt 0 ] && sleep "$D"; echo "MARK: wrap up now"; fi
. "$RUN/clock.env"; D=$((END-$(date +%s))); if [ "$D" -gt 6600 ]; then sleep 6600; echo "TIMER RELAY: start the end timer again"; else [ "$D" -gt 0 ] && sleep "$D"; echo "MARK: the report is due"; fi
```

A background command may be stopped after two hours, so a timer never sleeps longer than 110
minutes: on "TIMER RELAY", start the same timer again. A timer that ends without printing `MARK`
or `TIMER RELAY` was cut off: read the clock and start it again.

Write the start, the wrap-up mark and the end as clock times in the ledger
(`date -r "$END" '+%H:%M'` on macOS, `date -d "@$END" '+%H:%M'` on Linux), and tell the user when
the run will end.

### Reading the clock

Before every batch of workers, and whenever you are woken:

```
. "$RUN/clock.env"; N=$(date +%s); echo "used $(( (N-START)*100/(END-START) ))%, $(( (END-N)/60 )) min left"; for k in T40 T60 T75 T80 T90 END; do eval v=\$$k; if [ "$N" -ge "$v" ]; then echo "$k passed"; else echo "$k in $(( (v-N)/60 )) min"; fi; done
```

Log each mark in the ledger's time log when you first see it passed, with what you did.

### The marks

| Mark | What changes |
| --- | --- |
| **40 and 60 percent** | In a run that reproduces: if the pass 1 merge has not started and at least one finding is verified and not yet in a merge, run an **interim merge** now and hand its findings to reproducers (steps 4 and 5). Reading goes on. This keeps reproduction from being starved when reading takes long |
| **75 percent** | No new finders. Finders not started are `skipped: out of time`; their slices show as not read in the coverage table |
| **80** (`T80`) | No new reproducers. `T80` is 80 percent, or 20 minutes before the wrap-up mark if that is earlier |
| **Wrap-up** (`T90`) | No new workers of any kind. Do the "At the wrap-up mark" list below |
| **100 percent** | The deadline. The report is written. Stop every worker still running and mark its task `stopped: out of time` |

If everything is done before the budget is used, write the report and stop. Do not invent work to
fill the time.

### Hand-in times

A reproducer has a shell, so it can read the clock and stop itself. Give each one a hand-in time in
its prompt, as seconds since the epoch and as a clock time. It is 45 minutes a finding, and never
later than five minutes before the wrap-up mark:

```
. "$RUN/clock.env"; H=$(( $(date +%s) + 45*60*<findings in the task> )); C=$((T90-300)); [ "$H" -gt "$C" ] && H=$C; echo "$H"
```

At its hand-in time a reproducer returns what it has: a verdict it can stand behind, or
`NEEDS INVESTIGATION: out of time` with what it tried. Readers have no shell and get no hand-in
time; they are short, and you stop waiting for them at the marks.

### Stopping a worker or a timer

Stop it with TaskStop and the id you recorded in the ledger when you started it. For a reproducer,
then stop what it left running and check its ports:
`[ -n "$R" ] && pkill -f -- "$R/(wt|evidence)/<task>"`, and the port check from step B on its
range. Keep the pattern's brackets as written: they keep the command from matching itself. Treat the
files a stopped worker left as unreviewed.

### At the wrap-up mark

1. Start nothing more. Mark queued tasks `skipped: out of time`.
2. Stop at once every reproducer still running; their hand-in time passed five minutes ago. Mark
   each `stopped: out of time`.
3. Do step 7 for the drafts that are in. There is no second round now.
4. Write a needs investigation draft (steps 1 to 4, "Needs investigation drafts") for each finding
   that was verified but has no draft: reason `out of time` if it was to be run, `incomplete` if
   its reproducer gave no usable answer, `not chosen` if it was outside the user's priorities,
   `read only` in a read-only run. Findings whose merge did not run are drafted unmerged.
5. A reader's answer that arrives before you write the report is used. A finding that was found but
   never verified gets the status `not verified: out of time` and is listed in the report under
   "Found, not verified", P0 and P1 claims first; it gets no draft.
6. Write the report (step 8). If the end arrives first, write it at once with what is in, and list
   what was cut.

### What counts against the budget

- **Waiting for the user** counts, unless the user says to add the time back. Log any wait over
  five minutes in the ledger, and say in the report how much of the budget was spent waiting.
- **A usage or rate limit** that stops workers counts too, and is not a failed attempt. Do not
  start everything again into the limit: start one background `sleep 600`; when it wakes you, start
  one stopped worker. If it runs, start the rest. If not, sleep again. If the wrap-up mark comes
  first, wrap up with what is in and say so.
- **After a summary of the conversation,** read `clock.env` first. If the wrap-up mark has passed,
  go straight to "At the wrap-up mark".
- **After Claude Code was restarted,** the timers and every worker are gone. Start both timers
  again from `clock.env`. Mark every task that was `running` as lost and start it again; this is
  not a failed attempt, but a task is restarted this way only once in a run.
- Never move the deadline yourself. If the user gives more time during the run, add it: rewrite
  `clock.env` with the same `START` and the new total, stop and restart the two timers, and log it.

### What the report says about time

A table in `summary.md` and in the report's "How the issues were run":

| | Minutes |
| --- | --- |
| Setting up (A to C) | |
| The build (D), against its allowance | |
| The audit, against the budget | |
| Of which waiting for the user or a limit | |

and, under it: workers started, finished and stopped by kind; and everything time cut, by kind:
slices not read, findings not verified, findings not run.

## Sandbox and safety settings

### What limits what

| Guard | What it covers | In which mode |
| --- | --- | --- |
| **Tool list** | Finders, verifiers and merges have only Read, Grep and Glob. They cannot run a command, write a file or reach the web | Always |
| **Deny rules** | Stop the Read tool of every agent opening `.env` files and the credential folders listed below. In a shell they cover plain commands such as `cat`, but not a script that opens the file itself. They do not cover secrets kept anywhere else | Always |
| **Sandbox** | The operating system limits every shell command, of the lead and of every reproducer: writes only inside the working folder and the temporary folder, network only to localhost and the allowed hosts. It does not cover the Read, Write and Edit tools | Sandboxed only |
| **Env file** | Hides the key variables found in the user's environment from every command of the run | Always |
| **Reproducer rules** | The written rules in `tasks/reproducer.md`. Instructions, not a guard | Always. The only limit on shell commands when not sandboxed |
| **Permission mode** | Claude Code's own prompts and allow or deny rules | Always, as the user has set it |

The sandbox is Claude Code's own (Seatbelt on macOS, bubblewrap on Linux and WSL2). It does not
exist on Windows outside WSL2, or on WSL1.

### The two modes

| | Sandboxed | Not sandboxed |
| --- | --- | --- |
| Shell commands can write | The working folder, the temporary folder | Anywhere the user can |
| Shell commands can reach | Localhost and the hosts in `allowedDomains` | The whole internet |
| A refused command | Is given to the user to run, as written. Never retried another way | Does not happen |
| A download from a host that is not allowed | Is refused, so it is seen and reported as a finding | Goes through. It is seen only if a log shows it; say so in the report |
| A download nobody declared, from a host that is allowed (a package index) | Goes through, in both modes. It is seen only if a log shows it, or with a tool's offline switch | The same |
| Permission prompts | Sandboxed commands can run without a prompt (`autoAllowBashIfSandboxed`). Write and Edit still follow the permission mode | Each new kind of command may prompt in the lead's session, unless the user's mode or allow rules approve it |
| Caches, builds, evidence | Inside the working folder | Inside the working folder, by the env file. A tool with no cache variable may still write to the home folder; the report lists what is known |
| The report says | "Commands ran sandboxed" | "Commands ran not sandboxed, by the user's choice" |

Everything else in the skill is the same in both modes: the same folders, the same env file, the
same reproducer rules, the same checks.

### Settings blocks

You cannot edit settings files. Show the block the run needs and let the user add it. The best
place is `.claude/settings.local.json` in this working folder: it applies to this project only, so
the user's other work is not affected, and it is easy to remove after the run.

**Deny rules, for every run:**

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

The two `Bash` rules stop the usual form of a push and of the `gh` tool, in this project, while
the rules are there. The skill never needs either.

**Sandbox, for a sandboxed run:**

```json
{
  "sandbox": {
    "enabled": true,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "autoAllowBashIfSandboxed": true,
    "network": {
      "allowedDomains": ["<each host in the dependency list>"],
      "allowLocalBinding": true
    },
    "filesystem": {
      "denyRead": ["~/.ssh", "~/.aws", "~/.config/gh", "~/.config/gcloud", "~/.azure", "~/.kube", "~/.gnupg", "~/.netrc", "~/.git-credentials"]
    }
  }
}
```

- If the file already has a `sandbox` entry, these values replace it; an old `"enabled": false`
  there would win otherwise.
- `enabled` turns the sandbox on. The user can also turn it on with `/sandbox`.
- `autoAllowBashIfSandboxed` lets sandboxed commands run without a prompt each. With it off, every
  shell command of every reproducer asks.
- `allowUnsandboxedCommands: false` makes Claude Code ignore a request to run a command outside
  the sandbox.
- `failIfUnavailable: true` makes Claude Code stop, not run unprotected, where the sandbox cannot
  start.
- `allowedDomains` holds the hosts in the dependency list. A wildcard such as `*.example.com` is
  allowed; prefer exact hosts.
- `allowLocalBinding` lets commands listen on a port and connect to localhost on macOS.
  Reproducers need it to start the software under test.
- `denyRead` keeps shell commands out of credential folders, where the deny rules alone would not
  stop a script. `~/.npmrc` is left out because a build may need the registry named in it; the
  user adds it, and any other folder that holds credentials, if their build does not.
- An allowed host is not harmless: `github.com` and `registry.npmjs.org` also accept pushes and
  publishes. The `denyRead` list, the hidden keys and the git settings in the env file lower the
  chance that a command has a login to use there. They do not remove every credential: a system
  keychain, for example, is outside what this skill controls. This is why reproducers are also
  told to push and post nothing.
- Depending on the settings, Claude Code may ask the user to approve a host that is not on the
  list, where you expected a refusal. That answer is the user's. The settings reference lists
  `network.strictAllowlist` for this; the user can check it if the run must never ask.
- **Never allow the Docker socket, or an ssh or gpg agent socket,** under
  `network.allowUnixSockets`: whatever is sent to it runs outside the sandbox. Findings that need
  Docker are `needs Docker`. If the software under test talks over its own Unix sockets and the
  sandbox refuses them, the user adds those socket paths only.

**Optional allow rule, in both modes,** so that Write and Edit in the run's folders do not prompt:

```json
{ "permissions": { "allow": ["Edit(./audit-runs/**)"] } }
```

Edit rules cover the Write tool too.

**Optional deny rules, for a run that is not sandboxed:**

```json
{
  "permissions": {
    "deny": ["Bash(sudo *)", "Bash(ssh *)", "Bash(scp *)"]
  }
}
```

Say plainly what these are: they stop the usual form of each command and can be worked around, so
they are a seat belt, not a wall.

Whether Claude Code applies a changed sandbox setting to a running session is not documented. After
the user changes one, run the probes again; if nothing changed, ask them to restart Claude Code and
run the skill again. Step A's Save rule continues the run.

### The probes

You cannot ask Claude Code whether the sandbox is on. Find out by trying. Run each as its own
command and record the output.

```
# 1. Write inside the working folder. Expect: inside-ok
mkdir -p "$A" && touch "$A/.probe" && rm "$A/.probe" && echo inside-ok

# 2. Write outside it. Sandboxed: outside-refused. Not sandboxed: outside-writable
P="$HOME/.swarm-audit-probe-$$"; if touch "$P" 2>/dev/null; then rm -f "$P"; echo outside-writable; else echo outside-refused; fi

# 3. Reach a host that is not on the list. Sandboxed: net-refused. Not sandboxed: net-open
curl -sS -m 10 -o /dev/null https://example.com && echo net-open || echo net-refused

# 4. Listen on localhost and connect to it. Expect: local-ok
python3 -c "
import socket
s=socket.socket(); s.bind(('127.0.0.1',0)); s.listen(1)
c=socket.socket(); c.settimeout(5); c.connect(s.getsockname()); print('local-ok')"
```

- **Sandbox active** means probe 2 printed `outside-refused`.
- `outside-refused` with `net-open`: the sandbox is on but the network is not limited. Tell the
  user to check `allowedDomains`.
- `outside-writable` with `net-refused`: not sandboxed, and the machine is offline or behind a
  proxy. Step D's host checks will show which.
- Probe 1 failing: the working folder is not writable. Stop and tell the user.

### When a command is refused

The signs: `Operation not permitted`, `Read-only file system`, `Could not resolve host`, a proxy
answer `403`, or `Sandbox is required`.

1. Do not retry it another way, and never set `dangerouslyDisableSandbox`.
2. Work out which it is. A write outside the working folder: move the target inside (a cache
   variable in the env file, step D) and run it again. A host that is not allowed: name the host to
   the user. A protected path (`.claude/`, `.git/hooks/`): give the user the exact command to run.
3. If the user is not there, record what was refused and what it blocks, and go on.

### Not sandboxed: what to tell the user

Once, in step B, and again in the report:

- Shell commands ran with the user's own access to this machine and to the internet.
- The reproducers were told to write only in their own folders, to use only localhost and the
  dependency hosts, and to post nothing. Nothing enforced that.
- A download outside the dependency list was not blocked. It is reported only where a log
  showed it.
- Safer ways to run not sandboxed: inside a virtual machine or a container, on a spare or cloud
  machine, or under a user account that holds no credentials.

## Dependencies and the environment

The run fails in boring ways when it meets a download nobody expected: a host the sandbox refuses,
a package store it cannot write, a two-hour install in the middle of the time budget. This section
is how step D finds every download before the clock starts.

### The four kinds of download

| Kind | When it happens | Example |
| --- | --- | --- |
| **Build** | While the project builds | Packages from a lock file, compiler toolchains, vendored C++ libraries |
| **First start** | The first time the built program starts or loads a part | A program that installs its plugins' requirements when it first loads them |
| **Test** | When an existing test runs | Test-only packages, fixtures |
| **Run time** | When a code path is first used | Token tables, model weights, browser binaries |

The first is declared in files. The other three are often not declared anywhere, and are found by
searching the code and by the warm-up in step D.

### Collect the list, with commands

1. **Dependency files of the in-scope areas.** For each folder in the area map, list the files in
   the "Declared in" column below (`find <folder> -name 'requirements*.txt'` and so on, with the
   pattern in quotes), and the ones at each repo's root. Count the packages in each; do not print
   them all.
2. **A project's own registry or mirror.** These files can hold a token, so never print a matching
   line. Name the files, then print hosts only:

   ```
   grep -rlE -- '--index-url|--extra-index-url|registry=|tool\.uv\.index' <repo> --include=pip.conf --include=.npmrc --include=pyproject.toml --include=uv.toml --include='requirements*.txt'
   grep -ohE 'https?://[^[:space:]"]+' <those files> | sed -E 's#//[^/@]*@#//#; s#^(https?://[^/]+).*#\1#' | sort -u
   ```

   Check the user's own settings the same way, hosts only:
   `npm config get registry 2>/dev/null | sed -E 's#//[^/@]*@#//#; s#^(https?://[^/]+).*#\1#'`
   and `pip config list 2>/dev/null | grep -oE 'https?://[^[:space:]"'"'"']+' | sed -E 's#//[^/@]*@#//#; s#^(https?://[^/]+).*#\1#'`.
   A company mirror found here replaces the usual host. A private registry that needs a credential
   goes under "Hardware and services".
3. **Run-time and first-start downloads.** Search the in-scope code. This is a search by command,
   not a reading of the code:

   ```
   grep -rnE "from_pretrained|hf_hub_download|snapshot_download|SentenceTransformer\(|pipeline\(|tiktoken\.(get_encoding|encoding_for_model)|nltk\.download|spacy\.(load|cli)|whisper\.load_model|easyocr\.Reader|torch\.hub|urlretrieve|urllib\.request|requests\.get\(.http|playwright install|pip install|uv pip|npm install|pnpm (add|install)|wget |curl " <in-scope folders>
   ```

   Each hit that fetches something becomes a row, with the host from the table below or from the
   code.
4. **Build downloads.** From the build's documentation and scripts: toolchains, vendored libraries,
   submodules (`.gitmodules`), large files (`.gitattributes` with `filter=lfs`).
5. **What the user named** in `answers.md`: extra hosts, and the hardware and services the machine
   has.
6. **Hardware and services.** Search the plan and the names in the project's example settings
   (step D, warm-up item 5; never a real `.env`) for what the software needs to run: a GPU, a
   database, a queue, a cloud account, an API key, Docker. List each by name with "present" or
   "absent" on this machine. A finding that needs an absent one is not run; it becomes
   `NEEDS INVESTIGATION: needs <what>`.

### Section 10 of pack.md

Write the list in this shape.

```
Build command: <command> (from <file>)
Test command: <command for one test file> (from <file>)
Command mode: <sandboxed | not sandboxed>

### Downloads
| What | Kind | Declared in | Host | Size | Cached in | Status |
| --- | --- | --- | --- | --- | --- | --- |
| <name, or "N packages"> | build / first start / test / run time | <file, or "code: path:line"> | <host> | normal / heavy | <cache variable> | fetched in step D / skipped, heavy / host refused / needs a credential |

### Hosts
<one per line, each with "ok" or "refused" from the check in step D>

### Hardware and services
| What | Needed for | On this machine |
| --- | --- | --- |

### Not declared anywhere
<downloads the warm-up or a reproducer saw that no file declares; each is also a finding>
```

**Heavy** means over about 1 GB or known to be large: torch, tensorflow, CUDA wheels, model
weights, browser binaries, container images. Heavy installs follow the setting in `answers.md`.

A download that is not on this list, seen during the run, is a finding (a hidden download). It is
reported, never treated as a blocker, and added under "Not declared anywhere".

### Usual files, hosts and cache variables

These are the usual defaults. A project can use another index or mirror, and hosts change: the
build log and the sandbox's refusals are the truth, this table is where to start.

| Tool | Declared in | Usual hosts | Cache variable |
| --- | --- | --- | --- |
| pip | `requirements*.txt`, `pyproject.toml`, `setup.py`, `setup.cfg` | `pypi.org`, `files.pythonhosted.org` | `PIP_CACHE_DIR` |
| uv | `pyproject.toml`, `uv.lock` | the same | `UV_CACHE_DIR` |
| poetry | `poetry.lock` | the same | `POETRY_CACHE_DIR` |
| npm | `package.json`, `package-lock.json` | `registry.npmjs.org` | `npm_config_cache` |
| pnpm | `pnpm-lock.yaml` | `registry.npmjs.org` | `npm_config_store_dir` |
| yarn | `yarn.lock` | `registry.yarnpkg.com` | `YARN_CACHE_FOLDER` |
| cargo | `Cargo.toml`, `Cargo.lock` | `crates.io`, `index.crates.io`, `static.crates.io` | `CARGO_HOME` |
| go | `go.mod`, `go.sum` | `proxy.golang.org`, `sum.golang.org` | `GOMODCACHE`, `GOCACHE` |
| maven | `pom.xml` | `repo.maven.apache.org` | `-Dmaven.repo.local=<folder>` on the command |
| gradle | `build.gradle`, `build.gradle.kts` | `repo.maven.apache.org`, `plugins.gradle.org`, `services.gradle.org` | `GRADLE_USER_HOME` |
| vcpkg | `vcpkg.json` | `github.com`, `codeload.github.com`, `objects.githubusercontent.com`, and each library's own source host | `VCPKG_DEFAULT_BINARY_CACHE`, `VCPKG_DOWNLOADS` |
| CMake FetchContent | `CMakeLists.txt`, `*.cmake` | the addresses named there | `-DFETCHCONTENT_BASE_DIR=<folder>` on the command |
| git submodules, git lfs | `.gitmodules`, `.gitattributes` | the hosts named there | none |
| Hugging Face | code | `huggingface.co` and the storage hosts it redirects to | `HF_HOME` |
| tiktoken | code | `openaipublic.blob.core.windows.net` | `TIKTOKEN_CACHE_DIR` |
| torch hub | code | `github.com`, `download.pytorch.org` | `TORCH_HOME` |
| NLTK | code | `raw.githubusercontent.com` | `NLTK_DATA` |
| Playwright | code, `package.json` | `cdn.playwright.dev` | `PLAYWRIGHT_BROWSERS_PATH` |
| ccache | the build | none | `CCACHE_DIR` |
| Docker | `Dockerfile`, compose files | `registry-1.docker.io`, `auth.docker.io` | none: the Docker daemon runs outside the sandbox, so list Docker under "Hardware and services" |

For a tool that is not here, find its cache setting in its documentation before the build, and
prefer an environment variable to a configuration file.

### The env file

`$A/env.sh` was started in step A with the run's paths and the hidden keys. Step D adds the cache
variables of the tools this project uses, and only those. Absolute paths, no secrets. The finished
file looks like this:

```sh
# swarm-audit env file. No secrets, ever. Use: . "<this file>" && <command>
export A="/abs/path/audit-runs/<name>"
export SKILL_DIR="/abs/path/to/skills/swarm-audit"
export ISSUE_DRAFT_DIR="/abs/path/to/skills/issue-draft"
export RUN="$A/runs/run-001"
export R="$RUN/repro"
export B="$A/builds/<repo>-<short commit>"

# Keys found in the user's environment, hidden from every command of the run
unset SSH_AUTH_SOCK OPENAI_API_KEY AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY GITHUB_TOKEN 2>/dev/null || true
# git and gh do not use the user's stored logins
export GIT_TERMINAL_PROMPT=0 GIT_CONFIG_NOSYSTEM=1 GIT_CONFIG_GLOBAL=/dev/null GH_CONFIG_DIR="$A/no-gh"

# Package stores and run-time downloads
export AUDIT_CACHE="/abs/path/audit-runs/cache"
mkdir -p "$AUDIT_CACHE"
export PIP_CACHE_DIR="$AUDIT_CACHE/pip"
export UV_CACHE_DIR="$AUDIT_CACHE/uv"
export npm_config_store_dir="$AUDIT_CACHE/pnpm-store"
export TIKTOKEN_CACHE_DIR="$AUDIT_CACHE/tiktoken"

# Dummy values the software needs to start. Names from the example settings file. Not secrets.
export EXAMPLE_API_KEY="DUMMY-SECRET-123"
```

- **Hidden keys.** The `unset` line holds the names step A found, minus the ones the user chose to
  keep. Without it, the code under test would inherit the user's real keys and could make real,
  paid calls. Add the names in the project's example settings file too, before giving any of them
  a dummy value.
- **Git logins.** The `export GIT_...` line makes git ignore the user's and the system's git
  settings, where a stored login is usually configured, and never ask for a password. If the build
  needs a git setting from there (a mirror, a proxy), set that one value in the env file with
  `GIT_CONFIG_COUNT`, `GIT_CONFIG_KEY_0` and `GIT_CONFIG_VALUE_0`, and say so in `BUILD.md`.
- The file's last line must always succeed, so `. file && command` runs the command.
- The build venv is not on `PATH` here. Only the build command adds it (step D item 7), so
  reproducers get the machine's own `python3`.
- Never change a tool's global configuration (`pnpm config set`, `npm config set`, `pip config`,
  `git config --global`): that changes the user's machine.
- Never set `HOME`. Tools that have no cache variable and write to the home folder are named to
  the user in a sandboxed run, and listed in the report in a run that is not sandboxed.
- You and every reproducer start each command with the env line, because shell state does not last
  between commands.
- To show that a path downloads something it should not, a reproducer can run it again with the
  tool's offline switch (`UV_OFFLINE=1`, `HF_HUB_OFFLINE=1`, `npm_config_offline=true`,
  `PIP_NO_INDEX=1`): what fails was a download. This works in both command modes, and it is the
  only way to see a hidden download from a host that is allowed.

### Reusing caches the machine already has

When cache reuse is on, look for the package stores of the tools the build uses (pip, uv, npm,
pnpm, yarn, cargo's registry, go modules, vcpkg archives) before the first build and copy each into
`audit-runs/cache/` under the name the env file uses. Copy package stores only. Never copy a
folder that can hold a login, such as the Hugging Face folder (it keeps a token file), a tool's
configuration folder, or anything named `token` or `credentials`. Reading the home folder is allowed in the
sandbox; only writing is not, which is why the caches cannot stay where they are.

- Find the folder by asking the tool where it can (`uv cache dir`, `pnpm store path`,
  `pip cache dir`, `npm config get cache`, `go env GOMODCACHE`), otherwise the usual place under
  `~/.cache` or `~/Library/Caches`.
- Check its size first (`du -sh`). Over 10 GB, or more than half of the free disk: ask the user if
  present, otherwise skip it.
- Copy, do not move or link (`cp -R`), in the background if it is large. The user's own cache
  stays as it was.
- Record in `BUILD.md` which caches were copied and their size.

### At the end of the run

The report's "How the issues were run" names: the command mode, every host that was allowed, every
heavy install skipped, every download that was not declared, the size of `audit-runs/cache/` and
of the build folder, and the one command that removes them (`rm -rf` on those two folders).

## Project notes: RocketRide repos

Seen on macOS arm64 in December 2026. Check each line still holds before you rely on it, and put
what applies into `REPRO-NOTES.md`, because reproducers read only that.

### Hosts

`registry.npmjs.org`, `codeload.github.com`, `objects.githubusercontent.com`,
`release-assets.githubusercontent.com`, `pypi.org`, `files.pythonhosted.org`,
`repo.maven.apache.org`.

tiktoken fetches its token tables (`cl100k_base`, `o200k_base`) from
`openaipublic.blob.core.windows.net` the first time it is used. Fetch them once in step D's
warm-up with `TIKTOKEN_CACHE_DIR` set, so reproducers need no internet for them. That host must be
in `allowedDomains` for the fetch, or the user runs the one command themselves.

### Build

- `./builder server:build --nodownload` builds from source: about 7 minutes with a warm vcpkg
  cache, about 50 without. Run it in the background with a log.
- It downloads about 1,700 npm packages and the Python build tools. The engine's first start and
  each node's first load install more from PyPI; step D's warm-up triggers these.
- Missing `python3-wheel` or `python3-build`: the build venv, on `PATH` for the build only.
- Never run `./builder`, `pnpm install` or `npm install` in a linked worktree: its `node_modules`
  are links into the main clone.

### Cache variables for the env file

`UV_CACHE_DIR`, `npm_config_store_dir` (the pnpm store; never `pnpm config set`),
`VCPKG_DEFAULT_BINARY_CACHE`, `TIKTOKEN_CACHE_DIR`.

A pnpm store left in the home folder is outside what the sandbox lets a command write. The likely
sign is a permission error (`EPERM`) inside `node_modules/.pnpm` during the build.

### Tests

- Python tests install what they import. Running a whole package such as `packages/ai` can install
  torch and take hours. Run one test file, and check what it imports first.
- C++ tests: `./builder server:compile-tests server:copy-test-data`, then copy `aptest`, `engtest`
  and `nodetest` from `build/engine-*/test/` into `dist/server/`. A harness's compile line:
  `ninja -C <clone>/build -t commands engtest`.
- ASAN on macOS only in a reproducer's own harness, built with `-fsanitize=address` and run with
  `ASAN_OPTIONS=detect_container_overflow=0`.

### Running the engine

- The engine runs Python: `dist/server/engine script.py`, and
  `dist/server/engine -m pytest <path> -q -p no:cacheprovider`. It loads the clone's own source;
  `PYTHONPATH` is ignored.
- To run a worktree's edits, start the script with
  `sys.path.insert(0, "<worktree>/packages/ai/src")`.
- `engine task.json` is a real outer entry point.
- A first-use install that a reproducer still sees is reported as missing from the dependency list.
- Crashes are signals 134, 139 and 138. `Exit: Python` after a failing pytest is normal.
- In zsh, write `"${S}:path"` with `git show`.
