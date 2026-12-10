# Jordan Silton website guidance

This independent repository holds Jordan Silton's personal website and blog,
built with Jekyll and GitHub Pages. Start with `README.md`; posts live in
`_posts/`, with shared layouts in `_layouts/` and includes in `_includes/`.
Preserve existing content and configuration. Instruction maintenance does not
authorize changing public content, build settings or production deployment.
See `KNOWN-GAPS.md` for what is unreviewed, unverifiable, untested or stale.

## Substantial work

Before substantial work, check which tools you actually have. Split work into parallel parts when they are independent and each needs its own context, such as separate sources or files. Keep tightly linked work in one place, because delegates repeat the same lookups and merging their results can lose a finding. When a small, safe pilot can show whether a method works, try it before scaling. One lead owns integration, write ownership and checkable completion criteria. Delegation grants no extra authority, and project boundaries and approvals still apply. Report sampled or incomplete coverage honestly, and pause only the work that depends on missing evidence or permission.

This baseline applies to new tasks or an explicitly agreed handoff; it does not
restart or change work already assigned. Existing project instructions and
task-specific constraints remain controlling.

Adopted coordination reference: [central standard](https://github.com/Silton-Strategies/agent/blob/f8863b5aca85bf1920b458a09791611892012d56/practice/core/delegation.md).
This reference is optional; ordinary work does not require access to the private
practice repository. This repository remains independent.

## Verifying work

Verify command, with Jekyll and the `jekyll-redirect-from` plugin installed:

```sh
jekyll build
```

Then open the changed pages in `_site/`. A pass proves the site builds locally. GitHub Pages builds with its own pinned versions after a merge to `master`, so that build is the final check. Neither checks links, writing or the live site. GitHub Pages can publish Markdown files like this one unless `_config.yml` excludes them, so keep this file free of private details.
