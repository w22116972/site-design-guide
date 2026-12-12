# CLAUDE.md — site-design-guide

@AGENTS.md

## Claude Code specifics

- Homebrew `node` is broken on this machine. Use the local Node 24: `export PATH=~/.local/node24/bin:$PATH`.
- For screenshots of `preview.html`, use `playwright-core` with `channel: 'chrome'` (system Chrome); `../linux-guide/node_modules/playwright-core` already has it installed. Look at both the light and the dark screenshot before saying a visual change is done.
- The three sites are checked out next to this repo (`../interview-guide`, `../k8s-guide`, `../linux-guide`). Propagate a release to them only when asked.
