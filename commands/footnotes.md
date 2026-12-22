---
description: Show the end matter for the previous reply, or the reply N back
argument-hint: "[N]"
allowed-tools: Bash(*bin/footnotes*)
---

!`"${CLAUDE_PLUGIN_ROOT:-.}/bin/footnotes" "${CLAUDE_SESSION_ID}" $ARGUMENTS`

The lines above are the end matter for the reply asked about: each tracked
heading it cites, with its keyword (starred when a change is queued and not
yet applied) and its exact title, or one line saying why there is none.
Print them verbatim, inside one fenced code block, and nothing else: no
preamble, no commentary, no ids outside the block.
