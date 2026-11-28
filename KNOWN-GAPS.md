---
# Keeps this file off the live site.
published: false
---

# Known gaps

This file lists what this repository knows it does not have: unreviewed content, things this checkout can't open or verify, untested paths and docs that are out of step.

## Not reviewed

- The career, speaking and community claims in `index.html`, `_includes/speaking.html` and `_includes/community.html` have no source or approval record in this repo.
- `_includes/community.html` shows two roles with past end years in its main list, not under earlier roles. Nothing here says whether that is intended.
- `files/google-prompt-engineering-lee-boonstra.pdf` is a third-party paper hosted on the site. No record shows permission to host it.

## Can't open or verify from here

- GitHub Pages settings: the publishing branch, the custom domain in `CNAME`, HTTPS enforcement and DNS.
- There is no `Gemfile`, so the Jekyll version and plugins come from GitHub Pages defaults. `site.github.build_revision` in `_includes/head.html` exists only in that build.
- `_config.yml` has no exclude list, so GitHub Pages likely publishes `AGENTS.md` and `README.md`. This has not been checked on the live site.
- The analytics tag in `_includes/analytics.html` and the Pinterest verification page (root `pinterest-*.html`) depend on outside accounts.
- The same domain serves the separate mise repository at `/mise/` (its `astro.config.mjs` sets that base). This repo can't see or check that site.
- The `redirect_from` routes in 24 files (`index.html`, `articles/index.html` and 22 posts) work only in the live build.
- A branch in the mise repository says the domain runs through Cloudflare in front of GitHub Pages. This repo doesn't record that layer, and it isn't checked.

## Untested

- There is no CI and no build check. A push to the publishing branch goes live without any test.
- Nothing validates `rss.xml` or `sitemap.xml`. `rss.xml` names `/feed.xml` as its own address, but the feed is served at `/rss.xml`.

## Stale or conflicting docs

- `AGENTS.md` says to start with `README.md`, but `README.md` has only a welcome line and the site link, with no setup, build or publishing steps.
- `_layouts/redirect-pause.html` and `_includes/expertise.html` are not used by any page. The layout also has an unclosed link tag.

When you close a gap or find a new one, update this file in the same change.
