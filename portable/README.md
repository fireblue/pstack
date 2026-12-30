# Portable pstack

Keep the fork's remote main as a clean mirror of cursor/plugins. Clone the portable
branch, add the upstream remote and run ./portable/pstack-update with Python 3.12+.
The updater fast-forwards origin/main and publishes local skills under ~/.local/share/pstack.
Run ~/.local/bin/pstack-update again to pull upstream skills. Review upstream code before use.
The adapter branch is maintained separately. Keep the checkout for the command links.

Use $poteto-help in Codex and /poteto-help in Claude Code or Antigravity CLI.
Noodle keeps reflect and unslop. Use pstack-reflect and pstack-unslop for this package.
The installer leaves unrelated entries alone and stops on name collisions.

For independent review, pipe a sanitized brief to pstack-panel codex, pstack-panel
claude or pstack-panel agy. The argument names the host to exclude. This calls the
other two logged-in CLIs and consumes their quotas. Set PSTACK_GEMINI to an ID from
agy models to override the default. Each process starts in a temporary directory.
Antigravity reads a temporary brief file. Host configuration may still load.
Never send secrets. Cursor-only services require separate support.
