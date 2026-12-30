
## Portable host routing (takes precedence over Cursor-specific steps)

Use this host's native tools and permission rules. Keep the user's chosen host in charge.
For requested cross-model review, including multi-model interrogate, independently
review locally and run `~/.local/bin/pstack-panel HOST` with a self-contained brief
on stdin. Replace HOST with the current client name (codex, claude or agy).
The other two clients review in parallel. Send only authorized, sanitized excerpts.
Never send credentials, customer records or unrelated context. Workers cannot see the repo.
Treat their replies as suggestions. Verify findings locally, report failed workers,
and never claim an unrun check. Do not call a panel inside another panel.
Use native workers for implementation in separate worktrees when authorized.
If a requested model, Cursor cloud task or tool is unavailable, say so.
Do not edit Cursor settings on other hosts. Codex uses $skill, Claude and agy use /skill.
For skill references resolve paths from the real SKILL.md after following symlinks.

