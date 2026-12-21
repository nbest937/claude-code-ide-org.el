# Citing tracked work by `:ID:`

> Ships with the **claude-code-ide-org** plugin. `claude-org-setup` promotes
> this file into a consuming repo's `.claude/rules/` so it is always
> loaded there; until that runs it is on-demand reading, like any skill
> reference. The consuming project's own rules take priority over it.

**Cite tracked work by its identifier in the prose, and write no end
matter.** The `Stop` hook `bin/hooks/footnote-check` shows it beneath the
reply: for each tracked `:ID:` the reply cites, the id, its keyword and
its exact title, starred where a keyword change is queued and not yet
applied. `/footnotes` shows it again on request.

**Why:** expanding titles inline makes paragraphs too wordy to scan, but
an id alone does not carry enough context to interpret the reference.
The end matter used to be the reply's job, which meant generating it
before the reply it annotated existed. Any id the generator did not
anticipate blocked the stop, and about half of all replies were blocked
(`:ID:` 4f49ea34). The hook now writes every line, so none is recalled
and none is missing.

## What still applies

- **An id written beside its exact title on one line is fine**, and the
  hook leaves it out of what it shows: the reader already has the title.
  A list whose items are headings, a status summary for example, pairs
  each id with its title that way.
- **Never paraphrase or truncate a title you write yourself.** An
  8-character `:ID:` prefix is adequate on the identifier side.
- **Writing an id *into* a file** (an org link, a `:BLOCKER:`, a commit
  message) needs the full value, looked up rather than recalled.
- **Commit SHAs are not org `:ID:`s and must not look like them.** A 7-hex
  SHA and an 8-hex prefix are visually identical, so spell the word:
  *commit `b146008`*, never a bare `b146008`. Inside an `.org` body the
  form is `[[orgit-rev:./::<sha>][<sha>]]`; see the org conventions.

## What the hook reads

The whole reply is scanned: every reader-visible block, from the
transcript, plus the final message. Tool inputs are not part of it. An
id inside a fenced code block (```` ``` ```` or `~~~`) is a transcript, not a
citation, and is skipped. Ids resolve against the project's `TODO.org`
and `DONE.org` only, and one that resolves to no heading there is not a
citation. So a repo with no tracked org files never sees the hook print
anything.

**When Emacs does not answer within 3 s, the hook prints one line saying
so** instead of the end matter. A reply with no end matter beneath it
therefore cited nothing tracked; it never means the lookup failed.
