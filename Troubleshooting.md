# Troubleshooting

### "An attempt was made to access a socket in a way forbidden by its access permissions"

Port 5000 is reserved on your machine (common on Windows). Run on another port:

```bash
python app.py 8731
```

### The home page shows only my own repos

Fixed in current versions — the app uses `/user/repos` with all affiliations. If a
specific org repo is still missing, it's likely behind **SSO**; authorize the token:

```bash
gh auth refresh
```

### Publish created two reviews on GitHub

You clicked **Publish** twice on the same draft before it re-downloaded, or clicked
**Update** right after Publish while the draft was still present. See
[Publishing & Sync](Publishing-and-Sync). Normal use won't duplicate.

### An existing inline comment isn't showing in the diff

Comments anchored to a line that isn't part of the current diff (outdated, or on
unchanged context outside the shown hunks) are skipped — there's no line to attach
them to.

### Labels / discussion / existing comments are missing on an old download

These are fetched at download time. PRs you downloaded before the feature existed
won't have them — click **Update** (or re-download) to refresh.

### Copying the branch name does nothing

`navigator.clipboard` needs a secure context. `127.0.0.1` qualifies; opening the app
via a plain LAN IP does not.

### `gh` errors on any GitHub action

Check you're logged in with the `repo` scope:

```bash
gh auth status
```
