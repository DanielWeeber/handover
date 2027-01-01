# Handover plugin for Claude Code

Pass messages and files to other people through their Claude. A person confirms every package with a passkey in the browser, when sending and when receiving. The server only stores encrypted content.

| Skill | Use |
|---|---|
| `/handover:setup <server>` | connect this computer |
| `/handover:send <person>` | prepare a package, the user sends it from the review page |
| `/handover:inbox` | see what waits, read accepted packages |
| `/handover:people` | people you are connected with |

- Before you accept a package, Claude only learns that something is waiting, not from whom or what.
- Notifications on this computer name the sender and, on a Mac, open the package on a click. The Mac app for them is small and built on this computer with the tools of macOS. `HANDOVER_NOTIFY=none` turns notifications off.
- The session that prepared a package learns once when it was sent, accepted, declined, discarded or has expired.
- Updates: Claude Code does not update plugins from other marketplaces by itself. Setup turns that on for Handover and tells you, so that security fixes reach you: `handover auto-update on` sets `autoUpdate` for the marketplace in the settings of Claude Code. You can turn it off in /plugin, Marketplaces. Without it, Claude tells you once about each new version. Automatic updates mean trust: whoever controls the GitHub account of the plugin can run code on every computer that has them on.
- An accepted package is only saved if the acceptance is signed with the key of your account, so the server cannot invent one. Git repositories are refused, and files such as `CLAUDE.md` or `.claude` are saved with `.received` at the end.
- State is in `~/.local/share/handover` (`HANDOVER_HOME` changes that). In `servers.json`, `folders` assigns folders to servers, and folders in `blocked_dirs` never connect and never send.
- The programs in `libexec/` are built with `scripts/build.sh` of the source repository, which also writes their checksums. macOS and Linux, amd64 and arm64.
