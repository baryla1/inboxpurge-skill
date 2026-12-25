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

## Protect senders

To keep some senders' mail out of the trash, and everything but their ads in the inbox, put a `whitelist.json` in the folder you start Claude Code in:

```json
{"whitelist": ["bank.example", "someone@mail.example"]}
```

A domain also covers its subdomains. Don't commit this file: it shows who writes to you.

## Good to know

- Waiting for your yes and protecting senders are instructions to the AI, not locks. Keep Claude's own permission prompts on for Gmail.
- Senders, subjects and parts of your messages are sent to the AI service.
- Changes are made one thread at a time, so it suits recent mail better than a backlog of thousands.
- Trashed mail can be restored from Gmail for 30 days. Undoing a cleanup through the skill hasn't been tested yet.
