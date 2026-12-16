# homebrew-blindchat

Homebrew tap for [blindchat](https://github.com/JonasonB/blindchat), a fast incognito chat in the macOS menu bar powered by your local Claude Code.

```bash
brew install --cask jonasonb/blindchat/blindchat
```

blindchat is not notarized, so macOS blocks the first launch: click **Done**, then *System Settings → Privacy & Security → Open Anyway*. Updates come from the app itself.

Requires Claude Code, installed and signed in:

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude auth login
```
