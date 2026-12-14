# Homebrew tap for Herdly

[Herdly](https://github.com/r-curio/herdly) is a native macOS notch companion for local Codex and Claude Code sessions.

```sh
brew tap r-curio/tap
brew trust --cask r-curio/tap/herdly
brew install --cask herdly
```

Homebrew 7 loads casks from a third-party tap only after you trust them; the second line trusts Herdly's cask, nothing else in the tap.

Herdly updates itself once installed (it checks daily and installs only when you choose), so `brew upgrade` leaves it alone.

**Before `brew uninstall --cask herdly`,** choose **Uninstall…** in Herdly's Settings › General. That disconnects Codex and Claude Code and removes everything Herdly set up; `brew uninstall` removes only the app.

The cask in `Casks/herdly.rb` is written by Herdly's release script (`scripts/publish-release.sh`) from `packaging/homebrew/herdly.rb.template` in the main repository. Report problems at https://github.com/r-curio/herdly/issues.
