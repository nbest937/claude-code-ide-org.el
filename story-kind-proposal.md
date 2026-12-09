# "Story" and "container" in claude-code-ide-org: Analysis and a Proposal

**Audience:** the agent developing and maintaining this plugin and its promoted conventions.

**Prepared from:** a conversation in a consuming repo (`noodle-salesman`, 2026-10-12) while it set up its `:CATEGORY:` taxonomy. The owner noticed that the plugin uses "story" loosely compared with scrum/agile usage. This document records the analysis and proposes how to codify a fix. Nothing here has been implemented.

---

## 1. The problem

The plugin borrows agile words for structural ideas, and the borrowed meanings don't match.

**"Story" means "a task with subtasks".** `org-conventions.md`:

> A **story** is not declared, it is emergent: a task that has acquired children carrying TODO keywords. Detectable via `claude-code-ide-org--container-heading-p` — "container" is the code's older word for a story. Don't classify a heading as one when writing it.

A scrum user story is a different thing:

| | scrum story | plugin "story" |
|---|---|---|
| defined by | the user-facing value it delivers ("as a ..., I want ..., so that ...") | shape: it has keyworded children |
| done when | its acceptance criteria are met | its children finish |
| without subtasks | still a story | just a task |
| examples that qualify | "a salesperson enters an order by chat and sees it in the panel" | any task with subtasks, including a bundle of code-review fixes or a technical breakdown |

The plugin's own flagship example, "everything a code review uncovers goes into one story", shows the mismatch. A remediation bundle has no user, no value statement and no acceptance criteria. In scrum it would be a set of tasks, not a story.

**"Container" is a second name for the same idea.** The code says `container`, the prose says "story", and the conventions explain that one is the older word for the other. Two names for one concept is a cost on its own. Neither name says what the thing is: a task that has subtasks.

**"Epic" is looser still.** A classic epic is a large body of work that splits into stories and eventually closes. The plugin's epic is a `:CATEGORY:` value: a label that never closes. In agile terms that is a theme or workstream. This document doesn't propose renaming it, because `:CATEGORY:` earned its place on org affordances (the agenda prefix column, inheritance, filter-by-category). Prose should stop implying an epic finishes, though.

**The slice is the closest to a real agile grouping.** It is declared, ordered, crosses the tree and closes, which makes it close to a sprint backlog or milestone increment.

## 2. The declared vs. emergent distinction does no work

The conventions classify groupings two ways: a story is *emergent* and a slice is *declared* (`org-state-transitions.md`: "`--grouping-heading-p` is the union of the two ways to be one"). The owner's position, which this document adopts:

> A heading is simply a task that may or may not have subtasks, and is neither a "slice" nor a "story" in that framework.

Two parts of the current framing are worth keeping, and neither needs a taxonomy of heading classes:

1. **Don't store what can be derived.** The real reason "never declare a story" exists is that a label written on a heading can go stale against the tree. That is a general principle ("tree structure is read, not written"), not a heading class. A heading with subtasks is a *task with subtasks*. Every rule that fires on that fact (statistics cookie, internal `NEXT`, close-when-subtasks-finish, don't clock on purpose) can key on the structural predicate directly.
2. **Write down what can't be derived.** A slice is declared because its membership crosses the tree, so it can't be read off the structure. That is a fact about slice membership, not evidence of a second kind of grouping.

With both in place, "emergent" stops describing a category of heading. It just means "has subtasks".

## 3. Proposal

### 3.1 Vocabulary

| term | meaning | how it is known |
|---|---|---|
| **task** | any keyworded heading | the keyword |
| **subtask** | a task's child that carries a TODO keyword; keyword-less children (notes) are not subtasks | the child's keyword |
| **task with subtasks** | a task that has at least one subtask | `--has-subtasks-p` (renamed from `--container-heading-p`) |
| **slice** | a declared, sequenced set of tasks drawn from anywhere in the tree | `:KIND: slice` |
| **story** | a task that promises user-facing value and closes on acceptance criteria | `:KIND: story` (new) |
| **category** | a never-closing theme; called "epic" in prose today | `:CATEGORY:` |

**Retired terms.** "Container" is retired outright. "Story" is retired in its structural sense and reused only for `:KIND: story`.

**Don't use bare "parent" as the term of art.** `config.el` already uses "parent" about 109 times in org's general sense: any heading above another, whatever its children carry (the `target` of `org_capture`, org-ql's `parent:` predicate). A task with subtasks is narrower, because it requires a *keyworded* child. Calling it "parent" would merge two meanings the code keeps apart today. "Parent" stays available in its ordinary org sense.

### 3.2 `:KIND: story`

A story is a task, with or without subtasks, that:

- **states its value in its body**, in one or two sentences naming who benefits and how. The `As a ..., I want ..., so that ...` template is allowed but not required.
- **carries acceptance criteria as a checklist** (`- [ ]` items), in the body or the `:PLAN:` drawer (open question 1).
- **closes on its criteria.** `DONE` is refused while any criterion is unchecked. Subtasks, if present, also gate `DONE` through ordinary org dependency enforcement, but they don't define it.

The plugin's standard for a `:KIND:` value is that machinery reads it ("a declaration whose removal is invisible is the wrong declaration"). `story` qualifies only if the following ship with it:

- **`bin/lint-org`:** a `:KIND: story` heading with no checklist is an error.
- **blocker hook:** refuse `DONE` on a story with unchecked criteria, in the same way `org-depend-block-todo` refuses on an unfinished `:BLOCKER:`.
- **`org_outline` front matter:** already shows `:KIND:`. Adding the criteria cookie (`[2/5]`) to the story's line would show readiness at a glance.
- **`org_capture`:** accept `kind=story` and refuse it without at least one criterion in `note`.

Without these, `:KIND: story` would be a bare label, and a tag would do as well.

### 3.3 What each "story" / "container" rule becomes

| current rule | under this proposal |
|---|---|
| a heading with TODO-carrying children carries a `[/]` cookie | unchanged; stated for **tasks with subtasks** |
| a story's internal `NEXT` memoizes where to start; one per story | stated for **tasks with subtasks** |
| clustering is sanctioned when the cluster will close | stated for **tasks with subtasks** |
| "a story may be clocked deliberately" | stated for **tasks with subtasks** |
| everything a code review uncovers goes into one story | goes under one **task with subtasks** (not a story: it has no user value) |
| a slice member that is a story gets indented child lines | a member **with subtasks** gets them |
| `--grouping-heading-p` = container ∪ slice | unchanged in behaviour; documented as "has subtasks, or is a slice" |

A `:KIND: story` heading that also has subtasks is a task with subtasks too, and all of those rules apply to it as well.

## 4. Scope of the rename: org constructs only

**Only uses of "container" (and of "story" in its structural sense) that refer to the contents and constructs of `.org` files are in scope for replacement.** That covers headings, their children, keywords, cookies, clocks, slices, and the predicates, refusals, tool descriptions and conventions prose that reason about them. Every other use is out of scope and must be left as it is.

Known out-of-scope uses, as of 2026-10-12:

- **`skills/brainstorming/`:** `scripts/helper.js` (a JavaScript variable holding a DOM element), `visual-companion.md` ("add `data-multiselect` to the container", "Mockup container"), `scripts/frame-template.html` (a CSS section comment). These are HTML/CSS containers.
- **"story" in its narrative sense:** "the install story" in `bin/hooks/doc-sync-check` and `bin/doc-sync-check-test`, "the miss story" in `bin/git-guards-test`. Same word, unrelated meaning.
- **Closed history:** `DONE.org` (about 220 uses of "container"), the bodies of `DONE` and `CANCELLED` headings still in `TODO.org`, commit messages and existing `plans/*.md`. These are the record and are not rewritten (see 5.6). Open headings are different: see section 7.

**In-scope uses still need judgement; a mechanical search-and-replace won't do.** Even inside the org sense, "container" sometimes means something looser than "task with subtasks". For example, "`* Review and planning` remains a level-1 container" means a structural holder for the datetree, not a task with subtasks; it should become "a level-1 heading" or similar. Rewrite each use by hand, case by case.

## 5. Consequences and risks of retiring "container"

Surveyed 2026-10-12. Counts are approximate and should be re-run before the change.

### 5.1 Code and tests

- **`config.el`:** `--container-heading-p` (about 43 references across code, comments and docstrings), `--container-id-p`, and the `:container-p` key in a measured result recorded in a comment. Rename to `--has-subtasks-p`, `--has-subtasks-id-p` and `:has-subtasks-p`.
- **`config-test.el`:** 57 uses, including eight test names (`...-skips-container-headings`, `...-lint-requires-a-cookie-on-containers`, and others). Rename them with the functions.
- **No compatibility alias is needed.** All affected identifiers are internal (`--`) names, and no reference was found in the owner's Doom config. If an external caller turns up, `define-obsolete-function-alias` costs one line.

### 5.2 String contracts: miss counting

`bin/hooks/queue-append` classifies a refusal as a miss by matching a fragment of its text against `refusal_table`. The row `so it is a story|slice-hybrid` matches the `org_set_property` refusal "this heading has keyworded children, so it is a story -- a slice's members are references". Rewording that refusal requires updating the table row in the same change.

This failure is **loud, not silent**: `bin/queue-append-test` asserts every fragment in the table still appears in `config.el`. Past miss lines store the slug (`slice-hybrid`), not the text, so `bin/miss-rate` history is unaffected.

### 5.3 Model-facing text

MCP tool descriptions and refusal strings in `config.el` use "story" structurally: the `org_body` `include_children` description ("for a story the subtree can run to hundreds of lines"), the divide guidance ("a leaf has outgrown itself and is really a story"), and "a pending clock_in open a clock on a container". Models read these on every call, so they must change in the same commit as the conventions. Otherwise the tools teach one vocabulary while the rules teach another.

### 5.4 Duplicated and promoted conventions

- **Inside the plugin,** `org-conventions.md` and `org-state-transitions.md` exist in both `.claude/rules/` and `skills/org/references/`, and `skills/org/SKILL.md` mentions containers. Change every copy together.
- **In consuming repos** (e.g. `noodle-salesman/.claude/rules/`), the promoted copies stay stale until `claude-org-setup` runs again. Note the rename in the release notes or changelog so consumers know to re-promote.

### 5.5 Collision with "parent"

Covered in 3.1. This is the main naming risk, and the reason the replacement term is "task with subtasks" and not "parent".

### 5.6 History keeps the old words

Closed records keep "container" and "story". The consequence is that a search for the new term won't find older work. Mitigation: add one glossary line to the conventions: *"task with subtasks: formerly 'container', and 'story' in its structural sense."* `org_history` and grep over old records then remain usable.

### 5.7 Sequencing

As of 2026-10-12, a separate session is fixing `org_outline` in `config.el`. The rename touches dozens of places in that file, so it should start only after that fix lands, to avoid merge conflicts.

## 6. What must ship together

Some of these changes depend on each other. Shipping one without the others breaks something downstream: a test, the miss count, or the agreement between what the tools say and what the rules say. Each group below is **one commit**.

**Group A: the vocabulary rename (code, tests and model-facing text).**

| change | breaks if shipped alone |
|---|---|
| rename `--container-heading-p` → `--has-subtasks-p`, `--container-id-p` → `--has-subtasks-id-p`, `:container-p` → `:has-subtasks-p` | every caller and test still using the old name: byte-compile warnings, then void-function errors at runtime |
| rename the matching tests in `config-test.el` | test names describe a concept that no longer exists, so a failure points at the wrong idea |
| reword refusal strings that say "story" or "container" | `bin/queue-append-test` fails, because the fragment `so it is a story` in `bin/hooks/queue-append` no longer appears in `config.el` |
| update the `refusal_table` row in `bin/hooks/queue-append` | if the refusal is reworded but the table isn't (and the test is skipped), that refusal silently **stops being counted as a miss** in `bin/miss-rate` and the ceremony report |
| reword MCP tool descriptions (`org_body` `include_children`, the divide guidance, the clock-in refusal) | models read tool descriptions on every call: the tools would teach "story/container" while the rules teach "task with subtasks", and agents would mix the two in new headings |

Run `config-test.el` and `bin/queue-append-test` before committing Group A.

**Group B: the conventions prose, in every copy.**

| change | breaks if shipped alone |
|---|---|
| `.claude/rules/org-conventions.md` and `skills/org/references/org-conventions.md` | the two copies disagree; which one an agent reads depends on how it was loaded |
| `.claude/rules/org-state-transitions.md` and `skills/org/references/org-state-transitions.md` | same |
| `skills/org/SKILL.md` and any other skill text using the terms | skills contradict the rules they point to |
| the glossary line (5.6) | searches for the new term silently miss everything recorded before the rename |

Group B can land in the same commit as Group A or immediately after it. **It must not land before Group A**: then the rules would name `--has-subtasks-p` while the code still defines only `--container-heading-p`.

**Downstream of both: consuming repos.** Promoted copies in consuming repos stay stale until `claude-org-setup` runs again. Mention the rename in the commit message and changelog, and re-promote every consuming repo the owner maintains (`noodle-salesman` at least).

**Kept separate: `:KIND: story` (Group C).** It ships **after** A and B, as its own change, together with its lint rule, blocker hook and capture support (3.2). Shipped before the rename, "story" would briefly mean two contradictory things. Shipped without its machinery, it is a bare label.

## 7. Reword open tasks that say "story"

The rename settles the vocabulary going forward, but open headings written in the old sense would keep teaching it: agents read them through `org_outline` and `org_body` far more often than they read the conventions. **Consider rewording every open heading, in title and body, that uses "story" or "container" in the old structural sense**, so the live tracker speaks the new vocabulary.

On 2026-10-12, open headings in this repo's `TODO.org` used "story" or "stories" about 70 times. Titles that use it include:

- `14c02a28` "Lay future work out on the agenda: commitments, milestones on slices and stories, and pacing that follows a slip"
- `a29464da` "Set dates through the tools, and let slices and stories carry milestones their members are checked against"
- `6af8fb3e` "org_slice_add_member's after= inserts between a story and its nested children, splitting the block"
- `0b5cacf5` "The conventions never say how stories and slices compose, and \"not declared\" reads as a ban on composing one"
- `4133772c` "A DOING story is invisible to every report, and two have sat a fortnight"

How to go about it:

- **Decide each use on its meaning.** Most mean "task with subtasks" and should say so. A few may already mean a user-value story, the `:KIND: story` sense, and should stay. Out-of-scope senses (section 4) stay too.
- **`0b5cacf5` overlaps this proposal directly.** Its question (how stories and slices compose, and whether "not declared" bans composing one) is largely answered by section 2 and open question 3. Review it alongside this proposal, and consider closing or re-scoping it.
- **Retitle and rewrite through the tools** (`org_edit` for bodies, the retitle path the conventions prescribe), not by hand-editing `TODO.org`, so each change is logged and attributable.
- **Leave closed headings alone,** whether in `DONE.org` or in `TODO.org` (5.6).
- **Do this after Group B lands,** so the reworded headings and the conventions use the same vocabulary from the same moment.

## 8. Migration

1. **Wait** for in-flight `config.el` work to land (5.7).
2. **Ship Group A** (section 6): code, tests, refusal strings, the `queue-append` table and MCP tool descriptions, in one commit. Run `config-test.el` and `bin/queue-append-test`.
3. **Ship Group B** (section 6): rewrite the prose in every copy of the conventions and skills, within the scope in section 4, case by case. Remove the "emergent vs. declared" framing and the "don't classify a heading as one" sentence; the "don't store what can be derived" principle replaces it. Add the glossary line (5.6).
4. **Re-promote** the conventions into consuming repos with `claude-org-setup`.
5. **Reword open tasks** that use the old sense (section 7).
6. **Ship Group C:** `:KIND: story` with its lint, blocker and capture support (3.2), so the vocabulary is settled before the new value arrives and the value is never a bare label.
7. **Existing trees:** nothing carries `:KIND: story` today, and "container" is never written into `.org` files as a property, so no data migration is needed.

## 9. Open questions

1. **Where criteria live:** the body or `:PLAN:`? The body is visible in `org_outline`. `:PLAN:` is read-only once finished, which suits frozen acceptance criteria but not criteria that get revised.
2. **Must criteria be ticked by hand?** Or may a subtask's `DONE` tick a criterion it names?
3. **Story vs. slice:** `:KIND:` is single-valued, so a heading can't be both. Should a slice be *composed of* stories? That is the closest analogue to a sprint, but it shouldn't be required.
4. **Category prose:** keep calling categories "epics", or switch the prose to "theme"? The property is unaffected either way.
5. **Is the cost worth it?** The case for `:KIND: story` is consuming repos with real users (customer demos, product work), where acceptance criteria are what the work is judged against. For the plugin's own tracker, which is mostly tooling, tasks with subtasks alone may be enough, and `story` would rarely be used. Retiring "container" and the structural "story" is worth doing either way.
