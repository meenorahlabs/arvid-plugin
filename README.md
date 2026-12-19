# Arvid for Claude

This plugin lets Claude search and read the meetings Arvid has recorded on your Mac, and save short notes in them when
you ask. It works only on your own computer and needs Arvid in Applications. Claude sends what it reads to Anthropic,
as with any file you show it; Arvid itself sends nothing.

## The Claude app (Cowork)

1. Open «Customize › Plugins», then choose «Add › Add marketplace».
2. Paste `meenorahlabs/arvid-plugin`, then press «Add».
3. Install **Arvid**.

Or download [arvid.zip](https://github.com/meenorahlabs/arvid-plugin/releases/latest/download/arvid.zip), open
«Customize › Plugins», choose «Add › Upload plugin» and pick the file. A plugin added this way does not update
itself: download it again for a new version.

## Claude Code

    claude plugin marketplace add meenorahlabs/arvid-plugin
    claude plugin install arvid@arvid

On Windows, use Claude Code: in Arvid's Settings, press «Copy for Claude Code» and run the line it copies.

The same steps: arvid.help/plugin.

## After updating Arvid

Quit Claude completely (⌘Q on a Mac, or quit it from Claude's icon in the system tray on Windows) and open it
again, so it starts Arvid's tools from the new version. A new chat alone is not enough.

In Claude Code, end the session and start `claude` again.
