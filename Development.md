```
claude plugin validate .
claude plugin test .
```

To run your working copy instead of the installed one, start Claude Code with `claude --plugin-dir /path/to/clawd-statusbar`; edits reload when a turn ends.

## Releasing

A release is a version bump in `.claude-plugin/plugin.json` pushed to `main`: the repository's `release` workflow then tags it `vX.Y.Z` and publishes a GitHub release whose notes are the commit's message (less its first line). A version tagged by hand is left alone.

1. Bump `version` in `.claude-plugin/plugin.json`; update the README when behaviour changed.
2. `claude plugin validate .` and `claude plugin test .`
3. Commit to `main` as `clawd-statusbar X.Y.Z: <what changed>`, with the notes as bullets in the body, and push.

Installed copies pick it up with `claude plugin update clawd-statusbar@itsomidho`.

## Source

[github.com/itsomidho/clawd-statusbar](https://github.com/itsomidho/clawd-statusbar) · [issues](https://github.com/itsomidho/clawd-statusbar/issues) · MIT
