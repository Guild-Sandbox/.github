# AGENTS.md

## Cursor Cloud specific instructions

This repository is the special GitHub `.github` repo for the `guild-sandbox` org. It is **documentation/config only** — there is no application code, package manager, lockfile, build step, or automated test suite. The content is Markdown:

- `profile/README.md` — rendered as the org's public profile page on GitHub.
- `README.md` — repository root readme.

Because there is no build/test/run system, "developing" here means editing Markdown and previewing how it will render on GitHub.

### Preview the profile page (the closest thing to "running the app")

`grip` (installed by the update script into `~/.local/bin`) renders GitHub-Flavored Markdown exactly as GitHub does. It renders via GitHub's public Markdown API, so it needs outbound network access.

- Live preview server: `~/.local/bin/grip profile/README.md 127.0.0.1:6419` then open `http://127.0.0.1:6419/`.
- One-off static export: `~/.local/bin/grip --export profile/README.md /tmp/profile.html`.
- Note: `~/.local/bin` is not on `PATH` by default; either call grip by absolute path or prepend `export PATH="$HOME/.local/bin:$PATH"`.
- Anonymous GitHub API rendering is rate-limited (~60 requests/hour). If you hit a rate limit, pass a token with `grip --pass <token>` or `grip --user <user> --pass <token>`.

### Lint / test / build

There is nothing to build or test. If you want a basic Markdown sanity check, `grip --export` failing indicates malformed content, otherwise there is no configured linter in this repo — do not add one unless asked.
