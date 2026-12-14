# devbox

Rules for every Claude Code session on this box. Each project's own CLAUDE.md
adds to these.

- Work on the main branch unless asked otherwise. Do not create or switch
  branches or worktrees on your own.

## Hands off live environments

- Never SSH, RDP or open SSM sessions (`ssh`, `scp`, `aws ssm start-session`,
  `aws ssm send-command`, EC2 Instance Connect) into a client's or a live
  environment's machines.
- Never change cloud resources with a CLI or SDK. Only read-only calls
  (`describe-*`, `list-*`, `get-*`, `lookup-*`) are allowed. Changes go
  through the project's Terraform, reviewed and applied deliberately, or are
  requested from the client.
- Don't read secret values (`secretsmanager get-secret-value`,
  `ssm get-parameter --with-decryption`). If command history or logs expose a
  secret, don't repeat it; record the finding without the value.
- If a task seems to need any of the above, stop and ask.

## Out-of-scope findings

Anything noticed outside the current scope (security issues, cost, tech debt,
odd config) goes under "Investigate later" in the project's notes file: the
one its CLAUDE.md names, else `todo.md` in the project root. Don't fix it as
part of the current work. For each item, record what was seen, where, why it
matters, and a proposed solution that can be offered as separate work.

## Documentation

- Every `README.md` has a table of contents near the top, linking to each
  `##` and `###` section. Add one to any README that lacks it, and update it
  in the same change whenever you add, rename, move or remove a section.
- In Markdown numbered lists, number every item `1.` (Markdown renders them
  in order), so adding or moving an item never means renumbering.
