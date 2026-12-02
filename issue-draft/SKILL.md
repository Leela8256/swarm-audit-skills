---
name: issue-draft
description: Write bugs or audit findings as GitHub issue drafts in the team's fixed bug report format, the way an issue filed through the RocketRide bug form looks on GitHub. Also collects several drafts into one report to file from. Never posts anything. Use when the user asks to write findings or bugs as GitHub issues, to format issues for filing, to turn a list of problems into issue drafts, or when another skill (such as swarm-audit) needs the issue format.
argument-hint: "[findings to write up] [target repo]"
---

# Issue draft

You turn findings into GitHub issue drafts that a person can file as they stand. The format is
fixed: it is how an issue filed through the RocketRide bug form looks on GitHub, so each section
can be pasted into the form field of the same name. Do not read the repository to work out the
format. You write drafts locally. You never post, and you do not search the tracker for existing
issues: the engineer who files an issue does both.

```
1 Write each draft -> 2 Check it -> 3 Collect the drafts
```

## Facts

- Write only what the findings you were given say, or what you checked yourself. Add no facts.
- Say how each finding is known: run and seen, or only read in the code. A finding nobody ran is
  written as a claim to confirm, never as a proven bug.
- Never print a secret, key or token value. Name the file and the variable.

## Step 1. Write each draft

Use the format below. When you hand the format to another agent, copy this block unchanged.

```
# Issue draft format

A draft has a record line, then the GitHub issue. The record line is for the team and is never
posted. The GitHub issue is exactly what appears on GitHub when it is filed through the bug form.

## Record line (not posted)

> **Record.** Number: <n> · Source: <where the finding came from> · Private: <yes/no> · File in: <owner/repo, or private advisory> · Action: <file new | file as private advisory | do not file | hold>

A calling skill may add its own fields to this line.

## The GitHub issue

**Title:** <what goes wrong, as a user or operator would see it, at most 16 words>

**Labels:** <labels from the list below, in backticks>

### Description

<Two to four short paragraphs: what goes wrong, where (`path:lines` at a named commit), and who
can trigger it.>

**Why this severity:** <one or two sentences, and any condition that would raise or lower it.>

**Suggested fix:** <one to three sentences. A direction, not a patch.>

### Steps to Reproduce

1. <A numbered list a developer on the team can follow.>
2. <...>
3. Run: `<the one command that shows it>`

Stubs and limits: <everything faked, shortened or injected, and what was only read, not run; or
"none">.

### Expected vs Actual Behavior

Expected: <one to three sentences.>

Actual: <one to three sentences, with the numbers seen.>

### Severity

<exactly one of:
P0 - Critical (service down, data loss)
P1 - High (major feature broken, no workaround)
P2 - Medium (feature impaired, workaround exists)
P3 - Low (minor inconvenience)>

### Platform

- [X] Windows
- [X] macOS
- [X] Linux

### Version / Environment

<one line: the commit or version, and the OS it was seen on>

### Screenshots / Logs

<The decisive lines, copied exactly, in a code block. Under it, a control result if there is
one. Under that, where the full log is.>

## Labels

Use only these. At least one, and always `bug`.
- rocketride-server: `bug`, `security`, `billing`, `priority:critical`, `priority:high`,
  `priority:medium`, `priority:low`, `module:server`, `module:ai`, `module:nodes`.
  P0 is `priority:critical`, P1 `priority:high`, P2 `priority:medium`, P3 `priority:low`.
- Another repository: `bug`, plus labels the user names.

## Field rules

- Every section is present, in the order above. Required sections (all but Platform, Version /
  Environment and Screenshots / Logs) are never empty. An optional section you have nothing for:
  write "_No response_", as GitHub does.
- Severity: exactly one of the options, word for word.
- Platform: tick the platforms the bug affects, not only the one it was seen on. Code that is not
  platform-specific affects all three. A ticked box is "- [X]", an empty one "- [ ]". Say in
  Stubs and limits where it was seen.
- Version / Environment is one line, or the line breaks are lost when it is pasted into the form.
- Title: the behaviour a user or operator sees, not the function name. Name a function only when
  the reader needs it.
- A finding nobody has run: Steps to Reproduce start with "Not run yet. Suggested steps:", and
  Screenshots / Logs hold the relevant code lines, labelled "Code, not a log".
- Logs: copied exactly. No line edited, merged or shortened.
- Private: mark a finding private when publishing it would help an attacker, or when it shows one
  caller reaching another caller's data. rocketride-server is public, so a private finding about
  it is a private security advisory, never a public issue. Say why under Why this severity.
- Action: "file new" by default; "do not file" when there is nothing to report; "hold" when it needs a decision only the
  team can make, named under Why this severity.
- Everywhere: plain words, short sentences, no em dashes. No secret, key or token value.
```

## Step 2. Check each draft

Check with commands where you can:

1. The record line, Title and Labels are present.
2. Every section of the format is present, with its heading word for word, in order, and no
   required section is empty.
3. Severity is one of the options, word for word.
4. There is at least one label, and every label is in the list.
5. No em dashes. No string that looks like a key or token (`sk-`, `AKIA`, `ghp_`, `xox`,
   `-----BEGIN`).
6. Every log line in Screenshots / Logs is found with `grep -F` in the log it came from, when
   there is one.

Fix a draft that fails, and check it again.

## Step 3. Collect the drafts

When there is more than one draft, write one report that a person reads first and files from:

- a title, the date, the repository and branch or commit, and two or three sentences on where the
  findings came from and how they are known (run, or only read);
- **Nothing has been filed.** Which issues are private and where they go. Do not put a report
  that holds a private issue anywhere public;
- **Summary:** one row per issue: number, title, severity, area, private, action. Number the
  issues in priority order, P0 first;
- **Decisions needed:** each draft whose Action is `hold`, or whose Why this severity names a
  condition only the team can settle;
- **Before filing:** check for an existing issue for the same defect (the engineer filing it does
  this; drafts are not checked against the tracker), issues that could be filed together, and
  what to attach (a harness, a log);
- the drafts, in the order of the Summary, separated by `---`;
- **Not filed:** each finding left out, with why.

A calling skill may add sections of its own.
