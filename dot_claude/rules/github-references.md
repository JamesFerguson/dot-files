# GitHub `#N` references always link within the same repo

GitHub links a bare `#123` (and "PR #123", "GW #123") to number 123 **in the repo the text is in**, whatever the writer meant. Sibling repos' numbers overlap, so the link quietly points at an unrelated PR. An agent that follows it then reviews the wrong code, and reports confidently that the sibling "doesn't contain" the change.

- **Writing** (PR bodies, comments, review replies, commits, notes copied between repos): refer to another repo's PR as `owner/repo#N` or by full URL. Use a bare `#N` only for the same repo. To show a number without a link, put it in backticks. When you copy text into a PR in another repo, re-check every `#N` in it, because each one now points somewhere else.
- **Reading** someone else's text: treat a bare `#N`, and the link GitHub made from it, as a guess about the repo, not as evidence. Work out the repo from the surrounding words (e.g. "the Jabberwocky half", the branch, the ticket). Then confirm with `gh pr view N -R owner/repo` that its title fits before reasoning from it. If the linked PR is long closed or about something else, it's almost certainly the wrong repo.
- **Before posting**, scan for bare `#\d+` and check that each one resolves in this repo to what you mean.
- **On a change spread over several repos**, list every sibling PR by full URL at the top of each PR body, so no reader has to guess.

**Why:** A PR body that cited its sibling in another repo as `#368` sent reviewers and Copilot to an unrelated PR with the same number, and Copilot reported that the sibling lacked the change. On 2026-12-03 a bare `#469` misled Copilot and a reviewer's agent the same way. That day, a note copied into the sibling repo also ended up linking its PR to itself.
