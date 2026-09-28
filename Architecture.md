# Architecture

A small Flask app. Auth and all GitHub I/O go through the `gh` CLI, so there is no
token handling and no database — reviews are plain JSON files on disk.

## Layout

```
app.py                 entry point (app factory + dev server)
prreview/              application package
  __init__.py          create_app(): registers filters + blueprint
  routes.py            HTTP routes (Flask blueprint)
  github.py            all gh-CLI calls: list repos/PRs, download, publish
  storage.py           reviews + remembered paths, as JSON on disk
  diff.py              unified-diff parser
  render.py            Jinja filters: Markdown (sanitized) + label contrast
templates/             Jinja HTML (base + home/pulls/review)
static/                style.css, home.js, pulls.js, review.js
reviews/               downloaded PRs + drafts (gitignored)
tests/                 test_diff.py
```

## Data flow

1. `github.download_one()` shells out to `gh pr view/diff` + the review-comments API,
   and writes a JSON record via `storage.save()`.
2. `routes.review()` loads that JSON and runs `diff.parse_diff()` to structure the
   unified diff into files → hunks → lines.
3. `static/review.js` renders the diff (unified or split) client-side and manages
   comment state; it saves drafts to `/save/<key>` and publishes via `/publish/<key>`.
4. `github.do_publish()` submits the review through `gh api .../reviews` and, if a PR
   comment was drafted, posts it with `gh pr comment`.

## Design choices

- **No tokens:** everything authenticates through the user's existing `gh` login.
- **Offline-first:** once a PR is downloaded, no route needs the network until you
  Publish or Update.
- **Sanitized Markdown:** PR text is rendered server-side, then `<script>`, `on*=`
  handlers, and `javascript:` URIs are stripped so a hostile PR can't run JS locally.
