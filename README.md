# openclaw-emailman-workflow

> The installable skill itself is named `email-pipeline` — invoke it as `/email-pipeline` in OpenClaw.

An [OpenClaw](https://openclaw.ai) skill implementing a **three-prompt Gmail batch
pipeline**: describe *which* emails to select, *what* to do with each one, and
*how* to consolidate the results — all in natural language, at runtime.

Built and battle-tested against a real 90-day job-application inbox (29 threads
triaged → 3 actionable drafts + 26 one-line verdicts in a single run).

## How it works

```
Filter Prompt ──▶ agent composes ONE gog Gmail search command
                  (server-side operators = lowest-token filtering)
                  └─ Gate A: command shown for human approval
Per-Email Action Prompt ──▶ one text object per matched email
                  (draft reply, summary, triage verdict, ...)
                  └─ Gate B: all proposed Gmail writes shown for approval
Final Transform Prompt ──▶ one consolidated output (e.g. a markdown report)
```

Design principles:

- **Token economy ordering**: Gmail search operators > header TSV > full bodies.
  Bodies are fetched one at a time, only for the approved set, and discarded
  from context after each per-email output.
- **Two-tier filtering**: everything expressible in Gmail operators runs
  server-side; residual semantics ("first response to *my* application") are
  decided from headers only, with ambiguous matches flagged for a human call.
- **gog-only**: the [gog CLI](https://gogcli.sh) is the sole email mechanism.
  The skill explicitly forbids mailto/AppleScript/local-mail-client/IMAP
  improvisation.
- **Read-only by default**: mutations (real Gmail drafts, labels) require a
  WRITE-classified run and a second approval gate. Sending is never implied.

## Install

```bash
mkdir -p ~/.openclaw/workspace/skills/email-pipeline
cp SKILL.md ~/.openclaw/workspace/skills/email-pipeline/
# prerequisites: gog installed + authed (brew install gogcli; gog auth ...)
```

Recommended hardening (see "Structural enforcement" in SKILL.md):

```bash
gog config set gmail_no_send true
```

## Usage

```
/email-pipeline
Filter: unread emails from the last 90 days that are the first response or follow-up to a job application
Action: create real Gmail draft responses. For each email, determine from its content what the appropriate next step actually is, and draft the follow-up that advances that step. If a reply would serve no purpose, record a one-line verdict instead. Use this sample for tone and sign-off only, never its wording: <sample_email>...</sample_email>
Transform: produce one markdown report grouped into Actionable and No-reply-warranted sections, with a stats footer.
```

See [examples/sample-report-redacted.md](examples/sample-report-redacted.md)
for real (redacted) output.

## Honest limitations

- **Prompt-level gates are advisory.** In fully agentic loops the model may run
  through them; the SKILL.md now forbids sub-agent delegation and instructs
  end-of-turn stops at gates, but hard guarantees require host-level exec
  approvals on mutating `gog` subcommands (documented in SKILL.md).
- Header-level triage can miss a recruiter emailing from a company domain with
  an unusual subject line; widening requires body fetches and more tokens.
- `gog` drafts support depends on the installed gog version; the skill checks
  at runtime and degrades to text-only drafts.

## Lessons learned (aka the changelog with feelings)

- **v1.0.0** — initial pipeline with approval gates.
- **v1.0.1** — after the agent improvised drafts via AppleScript/local mail
  client: added rule 0 (gog is the ONLY email mechanism) and made gates
  end-of-turn.
- **v1.0.2** — dropped the `requires.bins` gate; binary-eligibility checks
  differed between CLI and gateway environments, silently hiding the skill
  and causing freestyle behavior. The skill now self-checks gog at runtime.
- **v1.1.0** — after the first full WRITE run: sample emails are style guides
  only (never verbatim phrases), sub-agent delegation forbidden (spawned
  agents don't carry skill rules), and structural enforcement documented.

## License

MIT
