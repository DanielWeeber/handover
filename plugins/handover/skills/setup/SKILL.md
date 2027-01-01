---
name: setup
description: Connect this computer to a Handover server, or check the connection. Use for "/handover:setup <server>", "set up handover", "connect this computer to handover", or when a message says that this computer is not or no longer connected.
---

# Connect this computer

The user needs an account on the server first. New people get one through an invitation link that they open in the browser.

1. Ask for the server address if it is not known.
2. Run this in the background (`run_in_background`), because it waits up to 10 minutes for the user:

   ```bash
   "${CLAUDE_PLUGIN_ROOT}/bin/handover" setup <server>
   ```

   `--name "<computer>"` sets the name shown on the page.
3. Read the first lines of its output once. Tell the user that the page is open and which 6-character code it must show before they confirm with their passkey. If the codes differ, they must not confirm. If the output has a link instead, no browser could be opened: pass the whole link on to the user and to nobody else.
   If the user sees no page, start the command again with `HANDOVER_BROWSER=none` in front, then it prints the link.
4. When the command ends, report the result. New sessions are connected by themselves; this one with the next message. If the plugin was only installed in this session, tell the user to start a new Claude Code session.
5. Run `"${CLAUDE_PLUGIN_ROOT}/bin/handover" test-notice` once while the user is there. It shows a notification; macOS may first ask whether Handover may send them. A click on it opens Handover.
6. Only after a new connection (the output said "Connected to"), continue with "Automatic updates" below.

## Automatic updates
Automatic updates are the default, so that security fixes reach everyone. The user is always told and can turn them off.

1. Run `"${CLAUDE_PLUGIN_ROOT}/bin/handover" auto-update on`, unless the user said that they do not want automatic updates. It changes this one field in the user's Claude Code settings.
2. Tell the user in one or two sentences: Handover now updates itself from GitHub, which brings security fixes without them having to do anything; this counts for everything from the marketplace named in the output; to turn it off: /plugin, Marketplaces, the marketplace, auto-update.
3. If it reports that nothing was changed, pass on the steps with /plugin that it prints, and do not edit the settings yourself.

With automatic updates on, Claude Code looks for a new version after the first message of a session. It is used from the next start or after /reload-plugins.

## Several servers and folders
- The first connected server is used everywhere. `setup <server> --here` makes the project folder of this session use that server. Commands always use the server of the session, also after changing into another folder.
- `servers.json` in `~/.local/share/handover` holds the folders. Folders listed under `blocked_dirs`, and everything below them, never connect and never send. Change that list only when the user asks for it.

## Check
`"${CLAUDE_PLUGIN_ROOT}/bin/handover" status` shows server, person, connection and watcher. Never print or copy `device.json`, it holds the keys of this computer.
