---
name: connect-wintavia
description: Get the Wintavia connection working. Use when the user asks about Word, Excel or PowerPoint files that are open on this PC and the Wintavia tools (office_list_documents and others) are missing or failed to start.
---

The Wintavia tools come from Wintavia, a free Windows app. This plugin does not include it. If the tools are missing, Wintavia is not installed for this Windows user, or it was installed after this session started.

Tell the user, in the language of their message:

1. Install Wintavia from https://wintavia.yorihako.com/ (no administrator rights needed) and start it.
2. Start a new session here, then ask again.

If they say it is already installed, it may be installed for another Windows user: the file %LOCALAPPDATA%\Programs\Wintavia\app\wintavia-mcp.exe must exist for this one.

Do not look for the open files another way unless the user asks for that.
