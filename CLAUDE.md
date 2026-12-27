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

1. **Take the idea.** Ask at most two short questions, only if the answer changes what gets built.
2. **Research first when the feature rests on data or facts.** Send the `researcher` the
   question. It saves notes in `docs/research/` and returns options. Show the owner the
   options in a few lines and wait for their pick. Do not choose a data source for them.
3. **Write the spec.** Copy `docs/specs/TEMPLATE.md` to `docs/specs/NNN-short-name.md`
   (next free number) and fill it in. Show the owner a 3 to 5 line summary and wait for
   "go", unless they already said "just build it".
4. **Hand out the work.** Give `ui` and `backend` the spec path and only the files they
   need, not the whole conversation. Run them side by side when the parts don't depend
   on each other.
5. **Test.** Send `tester` the spec path and the changed files. If tests fail, send the
   failure back to the bot that owns that part, at most twice, then tell the owner.
6. **Open a pull request.** One feature per branch (`feature/NNN-short-name`). Commit,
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

Specs may move to a Notion page. Until then they live in `docs/specs/`.
