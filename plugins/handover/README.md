# Handover plugin for Claude Code

Pass messages and files to other people through their Claude. A person confirms every package with a passkey in the browser, when sending and when receiving. The server only stores encrypted content.

| Skill | Use |
|---|---|
| `/handover:setup <server>` | connect this computer |
| `/handover:send <person>` | prepare a package, the user sends it from the review page |
| `/handover:inbox` | see what waits, read accepted packages |
| `/handover:people` | people you are connected with |

- Before you accept a package, Claude only learns that something is waiting, not from whom or what.
- An accepted package is only saved if the acceptance is signed with the key of your account, so the server cannot invent one. Git repositories are refused, and files such as `CLAUDE.md` or `.claude` are saved with `.received` at the end.
- State is in `~/.local/share/handover` (`HANDOVER_HOME` changes that). In `servers.json`, `folders` assigns folders to servers, and folders in `blocked_dirs` never connect and never send.
- The programs in `libexec/` are built with `scripts/build.sh` of the source repository, which also writes their checksums. macOS and Linux, amd64 and arm64.
