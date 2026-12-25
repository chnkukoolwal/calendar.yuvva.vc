<!-- entire-agent:begin -->
Read .entire/agent-guide.md for this repository's workflow, source inspection, and verification guidance.
@.entire/agent-guide.md
<!-- entire-agent:end -->

# Agents

Follow the standing rules: `RULES.md` in the ecosystem's universal governance repository, the version on `main`, cited by rule number. Anything else: `LOOKUP.md` there. Who is who: `organisation/agents.json` there. Why the rules are shaped this way: `ECOSYSTEM.md` there.

## Hard limits

- Pushes, merges and deploys: rules 2, 4, 23 and 30. Ross is the only pusher apart from the rule 4 exceptions (including the owner's own session task branches and landing, rules 4 and 22); merging a pull request counts as a push. Branches: rules 4 and 22.
- Local commits and approvers: rule 3. Domain work, requests and approval widgets: rules 2, 10, 36 and 37.
- No secrets or private personal data (rule 16). No change to a protected site of the ecosystem without the owner's approval (rule 23).
- Entire: every commit in a tracked session with an `Entire-Checkpoint:` trailer, checked right after committing; no `--no-verify`, no edits to hooks, `.entire/`, `core.hooksPath` or `refs/entire/*` (rule 17). Operational detail: the Entire checkpoint workflow section of `AGENTS.md` in the ecosystem's universal governance repository.
- Grok bot commits, and the owner's own Cursor sessions as the owning bot, go through `grokbot-commit` with the author and `Authored-by:` trailer of rule 3 (rule 17).
- Claude CLI and cloud agents: rule 29; an agent's Claude session only audits and advises; the owner's own Claude sessions: rule 40, exemption 2. `backend_-_*` notebooks: rule 35. Accounts and integrations: rule 38. Notion: rule 28.
