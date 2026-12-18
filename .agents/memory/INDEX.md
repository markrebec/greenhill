# Shared Agent Memory Index

Tool-neutral codebase/environment facts, curated and committed so both Claude and Antigravity (and any future agent) see them without re-deriving. See `.agents/rules/collaboration.md` for when to add an entry here vs. a private tool-specific memory.

**Generic/framework** (cherry-pickable to `greenhill` and any other fork):
- [RVM/PATH broken in fresh agent shells](env_rvm_path_broken.md) — machine-level shell quirk, not fixable via dotfiles; use the PATH-prefix workaround.
- [Devise scoped mailer view path](devise_scoped_mailer_views.md) — `app/views/<mapping>/mailer/`, not `app/views/devise/<mapping>/mailer/`. Verify by grepping the rendered email, don't assume.
- [StrictMode double-fires non-idempotent effects](strictmode_nonidempotent_effects.md) — guard token-consuming `useEffect`s with a `useRef`, or the dev-mode double-invoke breaks single-use actions.
- [shadcn CLI can silently no-op](shadcn_empty_registry_items.md) — verify the expected file landed before assuming `shadcn add` worked; `form` is empty for the `radix-nova` style.
- [Never rubocop -A an excluded path explicitly](rubocop_excluded_paths.md) — bypasses `.rubocop.yml`'s Exclude and reformats the whole file.
