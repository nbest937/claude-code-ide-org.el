# Session tracking (`hooks/hooks.json`, `bin/hooks/`)

> Ships with the **claude-code-ide-org** plugin. `claude-org-setup` promotes
> this file into a consuming repo's `.claude/rules/` so it is always
> loaded there; until that runs it is on-demand reading, like any skill
> reference. The consuming project's own rules take priority over it.

**Time tracking is not here.** Guideposts, spans, clock rules, the three
interval numbers and stale-interval recovery moved to
`org-time-tracking.md`. Those hooks ship wired but **gated off** by the
plugin's `time_tracking` option; this file carries the hooks that are
never gated. If you are looking for why a
`DOING` heading has no running clock, or what a span is, it is in that
file and its absence means the feature is not installed.

Driven by Claude Code hooks, wired by the plugin's `hooks/hooks.json`
(the `claude-code-ide-org` repo itself wires the same scripts through its
own `.claude/settings.json`). None reaches Emacs — each appends to the
session's queue file, blocks, injects context, or shows a message:

| Hook                | Script                        | Appends       |
|---------------------|-------------------------------|---------------|
| `Stop`              | `bin/hooks/footnote-check`    | nothing — *shows* the end matter for each tracked `:ID:` the reply cites, beneath it; never blocks (`:ID:` 5504b175) |
| `UserPromptSubmit`  | `bin/hooks/apply-detect`      | nothing — *injects context* when the queue was applied since the session's last turn |
| `UserPromptSubmit`, `PostToolUse` (Bash) | `bin/hooks/review-start` | `todo` → `REVIEW` for the one `DOING` slice when a PR review starts (`/code-review`, a reviewer requested) and its unfinished members are all `REVIEW` |
| `SessionStart`      | `bin/hooks/session-start-recovery-check` | nothing — *injects* the daily ceremony prompt (and, where time tracking is wired, the stale-interval report) |
| `PostToolUseFailure` (`org_*`) | `bin/hooks/tool-failure` | a marker, reported once at `SessionStart`; *injects* guidance (`:ID:` 3ad389be) |
| `PreToolUse` (Bash) | `bin/hooks/discard-guard` | nothing — *blocks* a git discard while a `.org` file is dirty; `ALLOW_DISCARD=1` overrides (`:ID:` 79c224ab) |

*The table omits the `queue-append` matchers* wiring the queued tools,
their own mechanism; `hooks/hooks.json` holds them.

**The first `org_*` call of a session injects a pointer to the org
conventions** (`bin/hooks/conventions-inject`, `:ID:` 436e0991). They are
path-scoped, and a path scope fires on a Read of a matching file, or
on an IDE-focused one where `claude-code-ide-org-push-selection` is
set (`:ID:` f6398e59) — never on an org tool — so the tools alone never
load them. A pointer and a generated section list, not the text: the
injection cap is 10,000 characters and the file is six times that.

**Every backstop that fires is counted** (`:ID:` 63713df3): a hook that
blocks, and an `org_*` refusal for a rule the caller broke, appends one
`miss` line naming the rule. The review pass never sees the
kind; `bin/miss-rate` and the ceremony report read it. **A miss caught in
conversation, by the user or the session, gets one dated body line on the
matching `Miss:` heading** (`:ID:` 158d7e80; `uncategorised` when none
fits), its amend `note` beginning `user:` or `self:` — counted as
`caught:<slug>/<who>`. A floor: an unrecorded catch counts nothing.

**`footnote-check` shows rather than appends**, which is one reason this
table is not simply a list of queue writers. It writes the end matter the
citation rules (`org-footnote-citations.md`, promoted alongside this file)
describe, as a `Stop` `systemMessage` beneath the reply, so replies carry
none. It blocked until `:ID:` 5504b175, and was the backstop most often
counted as a miss.

**`apply-detect` reads only, too** (`:ID:` 165ce65a): the
apply pass writes `.applied` watermark files, and this hook compares
each one's newest applied pass time against a per-session `.apply-seen`
record — on a change the next prompt carries `additionalContext` saying the
record is fresh and a tracker diff may await a bookkeeping commit, so
the human never announces "queue applied". A session's first prompt
records silently: pre-session history is SessionStart's.

### The daily ceremony prompt

`SessionStart` → `bin/hooks/session-start-recovery-check` →
`claude-code-ide-org-write-session-start-report` injects the ceremony
report as `additionalContext` and shows the user a one-line
`systemMessage`, so it arrives whether or not the session relays it. It
names what is waiting — pending queue items, drawers out of order,
finished headings not yet archived, the miss count by rule — and then
**asks**. Apply is the human's alone, so a session must not offer to
apply. The steps after it run themselves while the ceremony is due: at
session start, whose diff the session commits, and on leaving the review
buffer, which stamps it per project.

**The report asks; it never proposes.** A plausible suggestion is harder
to reject than none at all (measured and retired 2026-08-14, `:ID:`
7771fc63).

Two of the ceremony's steps,
`claude-code-ide-org-consolidate-all-drawers` (`:ID:` 7ae6562d) and
`claude-code-ide-org-normalize-heading-separation` (`:ID:` e1284bdb), are
idempotent and default to a dry run interactively; **from Lisp both
default to writing**.

**Where time tracking is on, the same hook carries a second, independent
report** (`:ID:` aa1ba915): the stale-interval recovery prompt, documented
in `org-time-tracking.md`. One hook and one payload; either half may be
absent.
