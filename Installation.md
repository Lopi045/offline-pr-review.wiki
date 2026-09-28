# Installation

## Requirements

- **Python 3.9+**
- **[GitHub CLI](https://cli.github.com/) (`gh`)**, installed and logged in

## Steps

```bash
# 1. clone
git clone https://github.com/Lopi045/offline-pr-review.git
cd offline-pr-review

# 2. install Python deps (Flask + Markdown)
pip install -r requirements.txt

# 3. log in to GitHub once (opens a browser)
gh auth login

# 4. run
python app.py            # http://127.0.0.1:5000
python app.py 8731       # use another port if 5000 is taken
```

## Verify `gh` is ready

```bash
gh auth status
```

You should see a logged-in account with the `repo` scope. That scope lets the app
list your repos/PRs, download diffs, and submit reviews — all through `gh`, so the
app itself never handles a token.

## Notes

- Port 5000 is often reserved on Windows — if you see *"An attempt was made to
  access a socket in a way forbidden by its access permissions"*, just pass another
  port: `python app.py 8731`.
- Org repos behind SSO may be hidden until you authorize the token:
  `gh auth refresh`.
