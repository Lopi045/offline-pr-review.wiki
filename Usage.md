# Usage

The flow is **download → review offline → publish**.

## 1. Pick a repo

The home page lists every repo you can access (owned + collaborator + org member),
or type `owner/name` to jump straight to any repo.

## 2. Download PRs

On the repo's PR list, tick the PRs you want to review. Optionally set the **local
project path** once (remembered per repo) — the app checks out each PR branch there
via `gh pr checkout`.

Click **Download selected**. Each PR's diff, body, discussion, labels, and existing
inline comments are saved to `reviews/` as JSON. **You can now go offline.**

> Selecting one PR opens it directly; selecting several returns you to the home page
> where they're listed under *Saved reviews*.

## 3. Review offline

On a review page:

- **Unified / Split** toggle for the diff (your choice is remembered).
- PR body & discussion are rendered as **Markdown**; labels show in their real colors.
- Existing inline comments already on GitHub appear as **read-only** blue boxes.
- **Comment on a line:** click a line number. **Make a range:** click a second line
  number in the same file & side (e.g. `lines 40–50`).
- Add a general **PR conversation comment** in the box below the diff.
- Pick a **verdict**: Comment / Approve / Request changes.
- Click the branch name to **copy it** to your clipboard.

## 4. Save & publish

See **[Publishing & Sync](Publishing-and-Sync)** for exactly what each button does.

- **Save draft** — stores your review locally (offline).
- **Publish** — uploads the review (verdict + inline + PR comment) to GitHub.
- **Update** — publishes any draft, then re-downloads the latest PR state.
