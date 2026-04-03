# imessage-assistant-obsidian

Automatically publishes an Obsidian vault to Obsidian Publish whenever files change. Designed to work alongside [imessage-assistant](https://github.com/bstrain71/imessage-assistant) — when the iMessage assistant writes to the vault, changes appear on the published site within ~1 minute.

## How It Works

A cron job runs every minute and calls `ob publish --yes --all` via the [obsidian-headless](https://www.npmjs.com/package/obsidian-headless) CLI. If there are no changes, it exits in under a second. If files changed, it uploads them to Obsidian Publish.

Works with the screen locked. Does not require the Obsidian desktop app to be open.

## Prerequisites

- macOS
- Node.js 22+
- An Obsidian account with a Publish site
- Vault already linked to a Publish site (see below)

## Setup

```bash
git clone https://github.com/bstrain71/imessage-assistant-obsidian
cd imessage-assistant-obsidian
./setup --vault ~/path/to/your/vault
```

The setup script will:
1. Install `obsidian-headless` to `~/.local/bin`
2. Log you in to your Obsidian account
3. Install the autopublish script to `~/.local/bin`
4. Wire up a cron job to run it every minute

### Link vault to Publish site first

If your vault isn't already linked to a Publish site, run this before setup:

```bash
npm install -g obsidian-headless --prefix ~/.local
~/.local/bin/ob login
~/.local/bin/ob publish-list-sites        # find your site slug
~/.local/bin/ob publish-setup --site <slug> --path ~/path/to/vault
```

## Management

```bash
# View logs
tail -f ~/.local/log/obsidian-autopublish.log

# Publish immediately
~/.local/bin/obsidian-autopublish

# Remove cron job
crontab -l | grep -v obsidian-autopublish | crontab -
```

## Files

```
setup                              # installer script
scripts/
  obsidian-autopublish             # one-shot publish script (run by cron)
launchagent/
  com.obsidian-autopublish.plist   # optional LaunchAgent (alternative to cron)
```
