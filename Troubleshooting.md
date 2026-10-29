**The bar shows no model, context or usage limits.** Versions before 1.8.0 read those figures with `jq`, and showed nothing on a machine without it. Update: `claude plugin update clawd-statusbar@itsomidho`, then `/reload-plugins`. The 7d limit shows only once it is half used, and the limits only when Claude Code reports them for your account.

**The bar shows `status bar: …` instead of the figures.** The script failed, and that line says why. Run it yourself to see more: `echo '{}' | bash scripts/statusline.sh` in the plugin's folder (`~/.claude/plugins/cache/itsomidho/clawd-statusbar/<version>` once installed).

**The PR, MR or pipeline item is missing.** Log in once with `gh auth login` (GitHub) or `glab auth login` (GitLab). The status is fetched in the background every 60 seconds, so it can take a minute to appear.

**Clawd doesn't show.** He steps aside on terminals narrower than 72 columns, and his caption below 84. Check the Clawd setting in `/plugin` too.

**The task board is above the bar, not below it (or the other way round).** With [clawd-tasks](https://github.com/itsomidho/clawd-tasks) installed, the two plugins each add their frame under the prompt, and their order depends on which one Claude Code loads first; neither plugin can choose it.
