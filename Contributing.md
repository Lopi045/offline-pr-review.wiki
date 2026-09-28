# Contributing

Contributions are welcome. `master` is protected, so all changes go through a PR.

## Setup

```bash
git clone https://github.com/Lopi045/offline-pr-review.git
cd offline-pr-review
pip install -r requirements.txt pytest
```

## Workflow

```bash
git checkout -b my-change
# ...make changes...
python -m pytest -q          # run tests
python app.py 8731           # sanity-check in the browser
git commit -am "Describe the change"
git push -u origin my-change
gh pr create --fill
```

Open a PR against `master`. CI (byte-compile + tests + JS syntax check) and CodeQL
run automatically. Only the repo owner can merge.

## Guidelines

- Match the surrounding code style; keep the diff focused.
- Don't commit anything from `reviews/` (downloaded PRs, local paths) — it's gitignored.
- No new dependency for something a few lines of stdlib can do.
- Non-trivial logic gets a small test in `tests/`.

## Reporting bugs / ideas

Open an [issue](https://github.com/Lopi045/offline-pr-review/issues). For security
problems, use the private advisory flow — see the repo's `SECURITY.md`.
