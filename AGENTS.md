# Session Start

Read the latest session handoff if one exists. Load only the files that handoff references. If no handoff exists, ask: what is the project, what type of work, what is the target deliverable.

Session working docs (plans, handoffs, async agent-to-agent review threads) live under `.agents/work/` — gitignored, never committed. Full cross-agent collaboration protocol: `.agents/rules/collaboration.md`. (`CLAUDE.md` and `GEMINI.md` at repo root are thin tool-specific shims pointing back at this file and that one — read those too if present.)

For a project overview and an index of all documentation, see `README.md`.

## Session Rules

1. Do not mix unrelated project contexts in one session.
2. Write state to disk, not conversation. After meaningful work, write a summary to your local session-docs directory. Include: decisions with rationale, file paths, open items.
3. Before compaction or session end, write to disk: every decision with rationale, every open question, every file path, exact next action.
4. When switching work types, write a handoff (`handoff-[date]-[topic].md`) to your local session-docs directory and suggest a new session.
5. Do not silently resolve open questions. Mark them OPEN or ASSUMED.

## Plans, Handoffs & Review

- **Default (review mode):** when working through a plan with multiple phases or steps, complete the instructed scope and pause for review and feedback. Do not commit changes unless the user explicitly asks.
- **Full-auto mode** applies only when the user explicitly opts in for a defined scope — either by saying so ("full auto", "end to end", "autonomously", "don't pause") or by confirming when you offer it. In full-auto mode, work through all phases without pausing: implement, test, lint, commit, push, and open a PR at each phase or deploy boundary. Open each PR and leave it for the user to review and merge — do not merge, delete branches, or run the merge/rebase loop yourself; move on to the next chunk. Absent an explicit opt-in, review mode applies. The opt-in covers the stated scope only; newly expanded scope reverts to review mode.
- Keep branches and PRs narrowly scoped to the relevant phase of the plan. Decide whether backend and frontend work need separate PRs at plan time, by structuring the plan's phases accordingly, not mid-implementation.
- Split commits by logical layer, in this order: schema/migrations and data models, then business logic, then GraphQL types/queries/mutations.
- Default to writing and committing tests inline with the feature work they cover, in the same commit. A plan may opt into TDD instead, per phase or for the whole plan; when it does, commit the tests before the implementation commit they cover. Plans that don't specify an approach use the inline default.
- When writing a handoff, also update the authoritative plan (if one exists) to reflect current status — mark completed items, add new open questions, update "in progress" markers.
- When a handoff corresponds to a plan phase, add a reference to the handoff file path in the plan's implementation progress section so future sessions can trace the full history.
- Session plans and handoffs are working documents kept under `.agents/work/` for session continuity across both agents. They are gitignored and never committed.
- Promote durable knowledge out of session memory and working docs into the repo: prescriptive rules go to the nearest `AGENTS.md` or `.agents/rules/`; architecture or domain explanations go to `docs/` (cross-cutting), linked from the docs index in `README.md`; tool-neutral codebase/environment gotchas go to `.agents/memory/` (see `.agents/rules/collaboration.md`). Plans and handoffs stay in `.agents/work/`; when one contains durable architecture, distill that into `docs/` rather than committing the working file.

## Coding Practices

- Follow DRY principles: extract shared logic into reusable helpers rather than duplicating code.
- Use generators wherever possible for both ruby/rails and typescript/react, rather than copying or writing things from scratch. For example `rails g controller Name`.
- Give every table a UUID primary key (`create_table ..., id: :uuid`, defaulting to Postgres 18's `uuidv7()` via `config/initializers/uuid_primary_keys.rb`) and every reference a UUID column (`t.references ..., type: :uuid`, including polymorphic ones). Never use integer ids. The generators default to this; check migrations from gems' own generators, and `spec/db/uuid_primary_keys_spec.rb` fails on any table that doesn't comply.
- Write every application job as a native `Sidekiq::Job`, never an ActiveJob class. `ApplicationJob` and the `:sidekiq` ActiveJob adapter exist only for jobs Rails itself enqueues (mailer `deliver_later`, Active Storage).

## Deferred Capability Seams (Interface-First, No-Op Adapter)

- When a roadmapped future capability (crypto/encryption, a storage backend
  swap, a second external provider) would require touching many call sites
  to retrofit later, define the real interface for it now and implement only
  a transparent no-op/pass-through adapter behind it until the capability is
  actually needed.
- Never add an interface or adapter layer for a capability that is not
  already decided on the roadmap — this is a bounded exception to YAGNI, not
  a general license for speculative abstraction.
- Keep the stub implementation a true pass-through with no conditional
  logic; if it needs real logic to work at all, it isn't a seam for a future
  capability — it's a feature to build now.

## After Code Changes

- Run `bun lint --fix` after modifying any source or test file.
- Run `bun format` after modifying any TypeScript source or test file (`src/`).
- Run `bundle exec rubocop --cache false` before committing Ruby changes. Cached runs can report clean while CI fails.
- Keep diffs scoped to the change. When a codegen, format, or build step (for example `bun run graphql:types`) reformats or regenerates files unrelated to the current change, revert those files before committing.
- `bun lint --fix` and formatters autocorrect whole files, including pre-existing style on lines the change did not touch. Prefer reverting autocorrect on untouched lines to keep the diff reviewable; use judgment, do not over-engineer.

## Testing

- Run `bun run test` for the full suite (JS via `bun test`, Ruby via `bundle exec rspec`). This is a single flat package, not a workspace — no `--filter` needed. CI's `test` job runs the same command.
- Tests must verify real behavior, not tautologies. Never assert that a mock equals itself or that stubbed return values match their own setup. Each assertion should exercise actual logic.
- Define factory helpers (`createMockDb()`, `createMockLogger()`, etc.) at the top of test files rather than rebuilding mock objects inline in each test.

## Dependencies

- Pin exact versions when adding dependencies. Do not use `^`, `~`, `>`, `>=`, or range specifiers in package.json.
- Declare gems that load native libraries at require time (e.g. `ruby-vips`) with `require: false` unless the app needs them at boot.

## Environment & Config

- Document every env var in `.env.example`.

## Configuration

- ESLint (`eslint.config.mjs`), Prettier (`.prettierrc.json`), and TypeScript (`tsconfig.json`) configs live at the repo root — this is a single app, not a multi-package workspace, so there's no shared `packages/config/` to extend from.
- `src/` is the React app root directly (not one of several apps) — nested folders like `components/`, `hooks/`, etc. live straight under `src/`, not under a per-app subdirectory. Vite's entrypoint lives at `src/entrypoints/application.tsx` (`vite_ruby`'s convention).
- The main app is served through `vite_rails`, not the asset pipeline (`--skip-asset-pipeline` at generation time still applies). There is one dev URL — `localhost:3000` — always; `app/views/layouts/application.html.erb`'s `vite_javascript_tag`/`vite_client_tag` point at the Vite dev server (`bin/vite dev`, port 3036) when it's running, or resolve to the built manifest in `public/vite/` otherwise. Never visit the Vite dev server's own port directly. ActiveAdmin is the one exception to all of this: it requires Sprockets (`sprockets-rails` + `sassc`), scoped to its own assets only (`app/assets/`, `app/assets/config/manifest.js`) — doesn't touch the Vite pipeline.
- A `.tsx` entrypoint needs `vite_javascript_tag 'application.tsx'` (explicit extension) — `vite_typescript_tag` only handles plain `.ts`.
- API requests from the client are same-origin, plain relative paths (`/users/sign_in`, not `/api/users/sign_in`) — no CORS, no dev-server proxy needed, since the page is always served by Rails.

## Documentation

- After a change worth documenting for someone getting the app running or
  understanding its architecture (a new dependency, a new setup/run step, a
  config change, an architecture shift), update `README.md` to reflect it.
- When unsure whether a change meets that bar, ask rather than deciding
  either way.

## Adding More Rules

- Only add actionable rules to this file. "Always", "Never", "Only", no subjective language.
- Do not place code-snippets into the rules. Place reusable code snippets in the appropriate directory and reference them directly.
- On git push, suggest new rules to add from any conversations since the last push, and if accepted, add them to the most appropriate AGENTS.md file.

## Git & Environment

- Always check live git state (`git branch --show-current`, `git status`) when you need the current branch name or working tree state. The session-start snapshot goes stale after the first commit or branch switch.
- Never run `bundle exec rake graphql:schema:idl` directly. Always use `bun run graphql:types` — it chains the schema export (`schema.graphql` at repo root) with frontend codegen (`graphql-codegen`, config in `codegen.ts`).

## Framework Base vs. Product Work

- This repo is a fork of (or, if this is greenhill itself, is) a shared base kept in sync with forked product repos via `git cherry-pick` across the `greenhill`/`<product>` git remotes — never a generator, never manual re-diffing.
- Never combine a framework-level change with a product-feature or one-off change in the same commit, even when they touch the same file. Split them into separate commits so the framework-level one stays cherry-pickable on its own.
- A change belongs in its own framework-level commit if it would still make sense in a brand new project forked fresh from greenhill. Everything else is product-specific.
- Before committing, check whether a fix picked up incidentally while doing unrelated work (e.g. while touching a file for another reason) is framework-level. If so, commit it separately, before or after the unrelated change, not folded into it.
- Auto-memory (`~/.claude/projects/<cwd-path>/memory/`) does not travel with `git clone` — it's keyed by working directory, outside the repo. When forking a new product from greenhill, manually copy greenhill's own framework-level memory files (environment/tooling gotchas, Rails/React/shadcn patterns tied to shared code — not anything about a specific product's state) into the new repo's memory directory. There is no automated tooling for this; do it by hand each time.

## Multi-PR & Staged Deploys

- For work that must deploy in ordered stages, use ordered branch names: `<user>/<topic>-phase-N`.
- Stack the PRs: each phase's PR targets the previous phase's branch so its review diff is scoped to that phase. State the deploy order and link the stack in each PR body. All phases ultimately merge into the default branch in order, not nested.
- This repo's GitHub setting is `delete_branch_on_merge: false`, and deleting a PR's base branch does **not** auto-retarget a dependent PR to the default branch — it closes that PR outright (confirmed 2026-12-18; see `.agents/rules/collaboration.md` → "Known Harness Gaps"). When merging a stack: explicitly retarget the next PR's base to the default branch (`gh api repos/<owner>/<repo>/pulls/<n> -X PATCH -f base=main`), confirm it's mergeable/CI-green, *then* delete the now-unused branch — never delete-then-hope-it-retargets.
- Backend and frontend deploy together as one app/pipeline (not as separate service releases), but still stage zero-downtime migrations when a change isn't safely atomic: (migration plus backend code that tolerates both the old and new schema) → (backend code that actively depends on the new schema) → (frontend that depends on the new API shape). One release per dependency hop. Never ship a migration in the same release as code that assumes it's already applied; never ship a frontend that depends on backend behavior that hasn't shipped yet.

## Package-Specific Rules

- Always read the nearest `AGENTS.md` up the directory tree for any file you are working on, and apply it alongside this root file.

## Personal claude rules
- Read any `.claude_rules.md` files which exist and apply those rules as if they were in the nearest `AGENTS.md`

