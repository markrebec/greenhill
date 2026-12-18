# RVM/PATH broken in fresh agent shells

Promoted from Claude's private memory on 2026-11-15. A machine-level quirk, not product-specific — applies to any agent running shell commands on this machine, for any project.

`ruby -v` in a fresh shell resolves to system Ruby 3.2.0 instead of this project's pinned version (`.ruby-version` — check the file rather than trusting a hardcoded number, since it drifts over time), and `rvm` commands (`rvm use`, `rvm current`) fail with `__rvm_parse_args: command not found`.

**Root cause**: not a `~/.bashrc` or RVM configuration problem. Tracing the error points at `~/.claude/shell-snapshots/snapshot-bash-*.sh` — Claude Code's own generated shell-state-replay script. It captures the top-level `rvm` function but not the dozens of internal `__rvm_*` helper functions RVM's real script also defines, so RVM's own machinery breaks on replay even though `rvm` itself still shows up as defined. An agent running in a different harness may not hit this exact mechanism, but should still verify `ruby -v` resolves to the pinned version before trusting Ruby-dependent commands.

**Why no blanket PATH pin in `~/.bashrc`**: ruled out — other projects on this machine need different Ruby versions (e.g. `ordo-monorepo`'s `services/nexus` needs `ruby-3.2.0`). A static PATH override would silently break whichever project isn't the pinned version.

**Workaround** (confirmed working — use whenever a shell command needs real `ruby`/`bundle`/`rails`): prepend the correct version's bin dirs directly, bypassing `rvm use` entirely. Read the version from `.ruby-version` rather than hardcoding it, since it moves independently per-repo:
```
RUBY_V=$(cat .ruby-version)
export PATH="/usr/share/rvm/rubies/$RUBY_V/bin:/usr/share/rvm/gems/$RUBY_V/bin:$PATH"
```
Must be re-exported per shell invocation if shell state doesn't persist between tool calls — prefix it inline on each command, or export once per sequence of Ruby-dependent commands within the same persistent shell.

**How to apply**: this is a known, accepted workaround — don't re-investigate the root cause or re-propose a `.bashrc`/`rvm` fix. Just apply the PATH prefix when a command needs the correct Ruby.
