# Devise scoped mailer view path

Promoted from Claude's private memory on 2026-12-18 (originally transposed from `greenhill` on 2026-11-15). A Devise/Rails convention baked into this base's own `config/initializers/devise.rb` (`scoped_views = true`), not product-specific — applies to this repo and any product forked from `greenhill`.

With `config.scoped_views = true`, Devise mailer views resolve per Devise mapping — but the scoped directory is **`app/views/<mapping>/mailer/`**, e.g. `app/views/users/mailer/reset_password_instructions.html.erb` for the `:users` mapping (`devise_for :users`). It is **not** `app/views/devise/users/mailer/...` — there's no `devise/` segment in the scoped path.

Confirmed from `Devise::Mailers::Helpers#template_paths`: `template_path.unshift "#{@devise_mapping.scoped_path}/mailer" if self.class.scoped_views?` — `scoped_path` is the bare mapping name (`"users"`, `"admin_users"`), so the unshifted prefix is `"users/mailer"`, not `"devise/users/mailer"`.

**Why this matters**: putting the override at the wrong (too-deep) path doesn't raise an error — Rails silently falls through to Devise's gem-bundled default view instead. This only became visible by grepping the actual rendered mailer content in `log/development.log`, not from source reading alone.

**How to apply**: any new Devise mailer view override in this repo — `confirmation_instructions`, `reset_password_instructions`, `unlock_instructions`, etc., scoped to `User` — goes in `app/views/users/mailer/`. `AdminUser` needs no overrides at all — its whole auth stack is HTML-native via ActiveAdmin, and Devise's own stock gem views (the fallback when no scoped override exists) already resolve URLs correctly per-scope automatically. After adding or changing any Devise mailer override, verify by triggering the real email and grepping `log/development.log` for `Rendering <path>` — don't assume the path is right just because it matches the pattern.
