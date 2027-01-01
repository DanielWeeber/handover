# Handover plugin for Claude Code

Pass messages and files to other people through their Claude. A person confirms every package with a passkey in the browser, both when sending and when receiving. The contents are end-to-end encrypted.

You need an account on a Handover server, which you get through a personal invitation link. For Mac and Linux.

## Install

In your terminal:

```
claude plugin install handover --marketplace DanielWeeber/handover
```

Then start Claude Code and type `/handover:setup <server>`. The Computers page of your server shows a text that does all of this for you.

## Updates

Setup turns on automatic updates, so that security fixes reach you, and Claude tells you so. You can change this at any time: type `/plugin`, open Marketplaces, select `handover` and turn auto-update on or off.

To update by hand: `claude plugin marketplace update handover`, then `claude plugin update handover@handover`.

## What is in here

The finished plugin, including the programs in `plugins/handover/libexec/` with their checksums. The programs are written in Go; the license of the Go standard library is in `LICENSE-go.txt`.
