# InboxPurge skill

A skill that teaches Claude to sort Gmail: label, archive, and trash junk. Claude shows a plan first and waits for your yes.

It uses Claude's Gmail connector, so there is no Google Cloud setup.

## Use it

1. In Claude's settings, open **Connectors**, add **Gmail** and sign in with Google.
2. Clone this repository into your Claude Code skills folder:

   ```bash
   git clone https://github.com/baryla1/inboxpurge-skill.git ~/.claude/skills/inboxpurge
   ```

3. Start a new Claude Code session and ask: *sort my inbox*.

For more than about 100 threads, also connect [Claude in Chrome](https://claude.com/chrome) to a browser signed in to your Gmail. Claude can then change whole groups at once instead of one thread at a time. In one real run, archiving about 3,000 ads took about 4 minutes.

## Protect senders

To keep some senders' mail out of the trash, and everything but their ads in the inbox, put a `whitelist.json` in the folder you start Claude Code in:

```json
{"whitelist": ["bank.example", "someone@mail.example"]}
```

A domain also covers its subdomains. Don't commit this file: it shows who writes to you.

## Know the limits

- **The rules are instructions, not locks.** Nothing in code stops Claude from acting before your yes or touching a protected sender. Keep Claude's own permission prompts on, and read the plan before you approve it.
- **Your mail goes to Claude.** Senders, subjects and parts of messages are sent to Anthropic to be sorted.
- **Large groups are sorted by sender and subject.** Claude doesn't open every message, so a receipt can end up among the ads. Archived mail stays in Gmail and can be found with search.
- **The browser route depends on Gmail's page.** It runs a small script that reads the message list, and it can stop working when Google changes the page.
- **Token use is an estimate.** The browser route should use roughly a tenth of the tokens for 1,000 threads. That was estimated, not measured.
- **Undo has had little testing.** Gmail deletes trashed mail for good after 30 days.

This is an independent project, not made or endorsed by Google or Anthropic.

## License

[MIT](LICENSE)
