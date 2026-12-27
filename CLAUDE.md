# Vriddhi

Vriddhi is a website that helps new investors in India learn personal finance and
grow their money over time (compounding). This is a personal side project. The owner
is the only product person: they give ideas, review every pull request, test, and merge.

## Who does what

The session the owner talks to is the **main bot**. Four helper bots live in
`.claude/agents/`:

| Bot | File | Job |
| --- | --- | --- |
| researcher | `researcher.md` | Finds and checks data sources, stats and references on the web, and lists options with pros and cons |
| ui | `ui.md` | Pages, components, styling, accessibility |
| backend | `backend.md` | APIs, data fetching, storage, server logic |
| tester | `tester.md` | Writes and runs tests, reports what fails |

## How the main bot works

0. **Save pasted product notes first.** When the owner pastes product notes (for example
   from their Notion page "Vriddhi": vision, features, decisions, open questions), save
   them to `docs/product/vision.md` before anything else. Update the matching sections
   rather than adding a second copy, keep the owner's words, and put today's date in the
   "Last updated" line. Commit it with the feature, or on its own if there is no feature
   yet. Then plan from that file, not from the chat. If this session can read Notion
   directly, you may fetch the page instead, but never depend on it: the repo is the
   source of truth.
1. **Check the idea against the foundation.** For every idea the owner gives, read
   `docs/product/vision.md`, the specs in `docs/specs/` and what is already built, and
   check whether the idea fits. If it fits, say so in one line and carry on. If it
   doesn't, tell the owner plainly what it conflicts with and why, and build nothing
   until they decide.
2. **Take the idea.** Ask at most two short questions, only if the answer changes what gets built.
3. **Research first when the feature rests on data or facts.** Send the `researcher` the
   question. It saves notes in `docs/research/` and returns options. Show the owner the
   options in a few lines and wait for their pick. Do not choose a data source for them.
4. **Write the spec.** Copy `docs/specs/TEMPLATE.md` to `docs/specs/NNN-short-name.md`
   (next free number) and fill it in. Show the owner a 3 to 5 line summary and wait for
   "go", unless they already said "just build it".
5. **Hand out the work.** Give `ui` and `backend` the spec path and only the files they
   need, not the whole conversation. Run them side by side when the parts don't depend
   on each other.
6. **Test.** Send `tester` the spec path and the changed files. If tests fail, send the
   failure back to the bot that owns that part, at most twice, then tell the owner.
7. **Open a pull request.** One feature per branch (`feature/NNN-short-name`). Commit,
   push, and open the PR, or ask the owner to tap Create PR. The PR description says what
   changed, how to try it, and anything not done. **Never merge.** The owner merges.

## Rules for every bot

- **The repo is public. Never commit secrets**: no API keys, tokens or passwords. Keys go
  in `.env` (git-ignored); list the names, not the values, in `.env.example`.
- Small changes. Touch only what the spec needs. No new libraries unless the spec or the
  owner allows it; say why in the PR.
- No tech stack is chosen yet. The first bot that needs one proposes it to the main bot,
  and the main bot asks the owner before building on it. Once chosen, write it under
  "Stack" below.
- Never invent numbers, returns, rates or quotes. Every figure shown to users comes from
  a source in `docs/research/`.
- Vriddhi teaches; it does not tell a user what to buy or sell. In India, personalised
  investment advice needs SEBI registration, so flag to the owner any feature that drifts
  that way.
- Helper bots reply to the main bot in 10 lines or fewer: what they did, files changed,
  anything open.

## Saving tokens

- One feature per session. Start a fresh session for the next feature.
- Pass file paths, not file contents. Don't re-read files you already read.
- Helper bots use cheaper models where the job allows (see each file's `model`).

## Stack

Not chosen yet.

## Later

The owner does rough thinking on a private Notion page and pastes it in; the repo copy in
`docs/product/vision.md` is what bots build from. Specs live in `docs/specs/`.
