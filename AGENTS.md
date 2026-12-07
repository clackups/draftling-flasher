# Agent Instructions

This repository is the Draftling web flasher,
https://flasher.draftling.art/. The firmware it serves is built in
the main repository, github.com/clackups/draftling (checked out next
to this one, as `../draftling`); its `AGENTS.md`, "Publishing a
Release", says which boards and language packs a release covers and
how they are built. `README.md` here describes the site's layout,
the manifest and the deployment.

## Git Author

All commits must use `clackups <clackups@gmail.com>` as both author
and committer. Check `git config user.name` / `user.email` before
committing, and pass `--author="clackups <clackups@gmail.com>"` if
they differ. Never commit under any other identity.

## Code Style

Every file is ASCII-only (code, comments, commit messages,
documentation): `->` for an arrow, `--` for an em-dash, and so on.

## Binaries

The images and Linux packages in `firmware/<tag>/` are not in git
(`.gitignore`): they live in `firmware/` of the checkout releases are
made from, and on the server. The site files (`index.html`, `app.js`,
`style.css`, `linux.html`, `manifest.json`, `git-sync.html`) are in
git.

## Releases and other changes

- Each board in `manifest.json` has its own `releases` array, newest
  first. A release (or a one-off image) puts a new entry first; the
  older entries and their files stay, so the version dropdown still
  offers them. The firmware's "Update firmware over WiFi" installs the
  first release of a board, so keep the newest first and keep the
  `draftling-<board>.bin` names.
- Old versions are not removed: never delete a release entry or a
  file under `firmware/` (here or on the server) unless the user
  explicitly asks for it. When asked, remove the entries and the files
  nothing refers to any more, and deploy with `--prune`.
- Every change (a release, a one-off image, a fix to the page) is a
  normal commit on `main`, pushed to GitHub, plus a deployment. The
  history is never squashed or rewritten, and there is no GitHub
  Pages.
- When `app.js` changes, change the `?v=<date>` query that
  `index.html` loads it with (see `README.md`).

## Deployment

```bash
./deploy.sh <ssh destination>          # add and update files
./deploy.sh --prune <ssh destination>  # also remove what is not here
```

The site is served from `/opt/flasher.draftling.art/www` on the
project's own web server. Its SSH destination is not recorded in this
repository (ask the user if it is not in your private notes); never
commit it. `deploy.sh` copies the live site to `www.new-<time>` (hard
links), sends the new and changed files into that copy (not
`README.md`, `AGENTS.md`, `deploy.sh` or dot files), checks that every
file `manifest.json` and `linux.html` point to is there (otherwise it
stops and the live site stays), and renames the copy to `www`, keeping
the site it replaces as `www.prev` (rollback on the server:
`mv www www.bad && mv www.prev www`). `--prune` only on the user's
explicit request.
