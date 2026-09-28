# Publishing & Sync

Three buttons, three distinct actions.

## Save draft

Stores your review **locally only** (in `reviews/<key>.json`). Nothing goes to
GitHub. Fully offline. Use it constantly while you work.

## Publish

Uploads **this PR's review** to GitHub in one call:

- the verdict (Comment / Approve / Request changes) + summary,
- all inline comments (single-line and ranges),
- the general PR conversation comment, if you wrote one.

After a successful publish, the app **re-downloads** the PR. Your just-published
comments come back as read-only *existing* comments, and the local draft is cleared.

## Update (⟳)

A sync: **publish any pending draft, then re-download** the latest PR state (new
commits, comments, labels). Available on both the home cards and the review bar.

## Why publish clears the draft

Clearing the draft after publishing is deliberate — it prevents a later **Update**
from submitting the same review twice. The normal flow is self-correcting:

```
write draft → Publish → (draft cleared, comments now read-only) → later Update → nothing to re-publish
```

> ⚠️ **Don't click Publish repeatedly on the same unchanged draft** before it
> re-downloads — GitHub would create a second review. Normal use avoids this.

## Clipboard tip

Click the highlighted branch name on a review page to copy it (handy for
`git checkout`). Works on `127.0.0.1` (a secure context); it won't work over a plain
LAN IP.
