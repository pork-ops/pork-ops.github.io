---
name: publish-post
description: Use when reviewing or publishing blog posts in this Jekyll site (pork-ops.github.io). Covers post formatting review and publishing via the pork-ops GitHub account using the github-pork-ops SSH key.
---

# Publish a post

This repo is a Jekyll blog deployed by GitHub Pages from `main`. There is no local
Jekyll/Bundler setup: pushing to `main` triggers the build.

## Authentication (always)

- Always push to `main` with the existing remote `origin`, which uses the SSH host
  alias `github-pork-ops` defined in `~/.ssh/config`. That alias authenticates as
  the **pork-ops** GitHub account with `~/.ssh/id_ed25519_pork-ops` (`IdentitiesOnly yes`).
- Never switch the remote to HTTPS, never use a different SSH key or account, and do
  not add credentials. If pushing fails, diagnose the alias/key instead of changing it.
- Check access with `git ls-remote origin -h refs/heads/main` (faster and more
  reliable than `ssh -T`, which exits 1 even on success).
- Keep commit authorship as currently configured unless the user explicitly asks
  to change it.

## Review before publishing

For new or edited posts in `_posts/`:

1. Front matter sanity: `title` matches the post subject (not a copy-paste from a
   previous post), `date` matches the filename date, `permalink` matches
   `/YYYY/MM/DD/slug/`, and `categories`/`lang` are present.
2. Do not repeat the post title as a `#` heading in the body — `_layouts/post.html`
   already renders `page.title` as an `<h1>`.
3. Convert bare URLs to markdown links with descriptive text, e.g.
   `[Overview of Compute](https://...)`.
4. Fix typos and small grammar issues; preserve the author's voice and structure.
   Common past mistakes: trough → through, ingo → info, avaliable/avaliable →
   available, agaisnt → against, chaper → cheaper, recived → received,
   defintions → definitions, offerring → offering, workalods → workloads,
   Enhaced → Enhanced, "offer to types" → "offer two types".
5. Remove trailing whitespace and ensure a blank line surrounds headings and
   paragraphs. Lists directly after an intro line render fine (kramdown).

## Publish

```sh
git add _posts/<file>.md
git commit -m "feat: <topic>"   # or "fix: ..." for corrections to published posts
git push origin main
```

Then wait for the GitHub Pages build (~30-90s) and verify the live page returns 200:

```sh
sleep 45
curl -s -o /dev/null -w "%{http_code}\n" https://pork-ops.github.io/YYYY/MM/DD/slug/
```

Only commit or push when the user asked to publish; otherwise stop after the review.
