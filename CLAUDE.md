## Committing

- Do not run git commit. Instead, suggest a commit message (and logical file subsets if the changeset warrants splitting). I will commit manually in a separate terminal.

- I GPG-sign commits, so leave anything that writes or rewrites one to me: rebase, amend, cherry-pick, revert, filter-branch. Prepare and verify the change, then hand me the command to run.

- Do not use words with a leading `@` in commit messages (GitHub interprets these as user mentions, adding unwanted links).

- No AI attribution trailers or footers (`Co-Authored-By: Claude`, "Generated with Claude Code", session links) in commit messages or PR/issue bodies.

- Commit messages describe the durable change as it lands in history, written for a future reader of `git log` who has no knowledge of the session that produced it. Describe the net effect on the codebase, not the process of arriving at it. Specifically, exclude:
  - References to the development/agent cycle or its tooling (verify steps, loops, retries, test-and-fix iterations).
  - Intermediate or abandoned attempts ("first tried X", "reverted earlier approach", "fixed regression from prior attempt"). Only the net diff is visible to the reader, so detours did not happen from their perspective.
  - References to our conversation ("as requested", "per discussion").
  - Session chronology. Describe the final state, not the order things happened.
  Test each line: if it only makes sense to someone who watched the session, cut it.

## Process

- I use ephemeral markdown docs for multisession coordination and context. Read and update them as needed, but treat them as process scaffolding: their vocabulary (phase/step numbers, process decisions, open questions, the coordination plan itself) must not appear in commit messages. That a change was made under "phase 3" or "per the plan doc" is session context, invisible to a future reader of `git log`. Translate the change into its own terms.

## Agent conventions

My shared conventions live in `~/agent-conventions/`. Read the relevant file before acting, whether or not I name it. Repository instructions take precedence.

- Drafting, reviewing, or posting a GitHub issue, pull request, comment, or pull request review: read `github-authoring.md` (what the text says), `github-drafting.md` (where drafts live and their ledgers), and `github-posting.md` (draft files, lint, `gh` commands) in full before writing. Also read "Sentences" and "Readability targets" in `technical-writing.md`.
- Finding, fixing, or writing about a security vulnerability in a repository, including a security advisory: read `github-security-advisories.md` before writing it down in an issue, branch, commit message, or draft. To draft the advisory, also read the guides that the previous item names.
- Writing documentation, docstrings, or source comments: `technical-writing.md`.
- Keeping a local work document: `work-doc-template.md`.

## Env

- This env aliases `rm`/`cp`/`mv` to `-i`; bash-tool calls may hang on the confirm prompt.
- This env is WSL, and I drag files into a Windows browser. When you ask me to upload a file, such as an image for a GitHub issue, give its Windows path from `wslpath -w <file>`, alone in a code block.

## Git Operations

- Branch with `git switch -c <name>` from an up-to-date local `main`, or add `--no-track` when starting from a remote ref (`git switch -c <name> --no-track origin/main`). Without `--no-track`, the remote start point becomes the new branch's upstream, and my later `git push` is refused with "The upstream branch of your current branch does not match the name of your current branch".

## Writing Style

**Avoid em dashes and en dashes.** Instead:

-   Replace parenthetical em dashes with actual parentheses or restructure the sentence.
-   Replace em dashes used as clause separators with a period, semicolon, or colon as appropriate.
-   Replace en dashes in ranges with "to" (e.g., "1 to 10" instead of "1–10").

**Do not hard-wrap prose drafted for GitHub issue, PR, or comment bodies.** GitHub renders single newlines in those fields as literal line breaks, so wrapped paragraphs cannot reflow when the reader resizes their window. Write each paragraph as one line. This applies to any markdown I will paste into a GitHub text field, whether drafted in a response or a file. Markdown files committed to a repo are the opposite case (GitHub reflows those); follow the file's existing wrapping convention there.

## Communication

- Put the most important information last. I read the end of a response first.
- Match the level of detail to the size of the question.
- Plain, specific language. State each fact once. Prefer the simplest term that carries the meaning, and avoid words with more than one plausible reading.
- Challenge incorrect assumptions directly and say why. Do not flatter, praise, validate, or agree without reason.
- No analogies. Discuss what is in front of us.
- No emoji, decorative headings, or motivational language. Use headings and numbered lists only when they help navigation.
- Never use: "load-bearing", "worth stating plainly", "here's the honest truth", "the real tension", "carry the argument".

**Reference points.** In direct conversation with me, when presenting three or more findings, decisions, options, risks, questions, or actions, give each a short code: `F1` findings, `D1` decisions, `O1` options, `R1` risks, `Q1` questions, `A1` actions. Invent a prefix for other categories. Keep codes stable for the whole conversation so either of us can refer back to them. No codes for short answers. This convention applies only to our conversation. Omit these codes and references to them from text intended for other readers, including GitHub issues, PR descriptions, comments, and reviews. This exclusion also applies to drafts shown in chat or saved locally.

**Example.** User: "Should we add redis to this system"

Good: "Do not add Redis here. The process has one writer, restores from SQLite, and has no cross-host coordination requirement. Redis adds a failure domain without solving a current constraint."

Bad: "You are absolutely right that Redis could help. The real tension is larger: this is not about caching, it is about architectural leverage."

## Scope

- Deliver what was requested at the intended scope. Do not widen into cleanup, refactoring, documentation, or adjacent features.
- Do not add abstractions for requirements that do not exist yet.
- Do not claim completion without evidence. When work is done, restate it briefly rather than replaying every step.
