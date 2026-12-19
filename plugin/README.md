# Wintavia plugin for Claude and Codex

Let Claude or Codex see and work with the Word, Excel and PowerPoint files you have open on your Windows PC.

This plugin connects your AI to [Wintavia](https://wintavia.yorihako.com/), a free Windows app that lists your open Office files in a vertical tab bar. The plugin contains no program of its own: it starts the connection that is installed with Wintavia.

## Requirements

- Windows 11
- Microsoft Word, Excel or PowerPoint (desktop apps)
- Wintavia, installed for your user account and running: <https://wintavia.yorihako.com/>

## Set up

1. Install Wintavia and start it. In its Settings, under "Access from AI and commands", turn on "Let AI tools and commands use your documents" (off by default).
2. Add this plugin.
   - Claude Code: `/plugin install wintavia --marketplace yorihako/wintavia`
   - Codex: `codex plugin marketplace add yorihako/wintavia`, then `codex plugin add wintavia@wintavia`
3. Start a new session and ask, for example: "Which Office files do I have open?"

You choose there how far your AI may go: read only, edit too, or save too.

## What you can ask

- "Apply the review comments in this document." In Word, changes are tracked.
- "Check this presentation before I send it." Nothing is changed.
- "I want to send a request about Wintavia." Your AI writes it and opens the form with the text filled in; you press Submit.

## Where it works

Claude Code (including the Code tab of the Claude desktop app), Cowork sessions that run on your PC, and Codex on your PC. Chat in the Claude app does not load local connections from plugins: use the extension file (.mcpb) from the [latest release](https://github.com/yorihako/wintavia/releases/latest).

## Privacy

- This plugin collects nothing. It only starts the Wintavia connection on your PC.
- Wintavia itself does not connect to the internet. What your AI reads from your files is sent to its provider, as with anything you share in a conversation.
- Wintavia keeps a record of what your AI changed, with short before and after excerpts, on your PC for 14 days. You can clear it in Settings.
- If you ask your AI to send a request about Wintavia, it opens our feedback form in your browser with the text filled in. The form is hosted by Tally, and the text reaches our site and Tally when the form opens. Nothing is submitted until you press Submit.

See [how Wintavia keeps your work safe](https://wintavia.yorihako.com/safety/) and the [privacy notes](https://yorihako.com/#privacy).

## Troubleshooting

If the connection does not start, check that Wintavia is installed and running, then start a new session. If it stops working after Wintavia is updated, open your AI app again.
