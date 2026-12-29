RoLibrary – manual install (Claude Code, Cursor and other MCP apps)
=====================================================================

Easiest in Claude Code (desktop app): Plugins -> Upload a plugin -> pick this zip
as it is (do not unzip). Or in a terminal:  claude --plugin-dir <path to this zip>
The manual steps below are for Cursor and other MCP apps, or if you prefer them.

What's in this folder
  rolibrary-bridge.exe                        the plugin
  claude_desktop_config.json   example config for apps that use a JSON file

1) Put this folder somewhere permanent, e.g.
     Windows:  C:\RoLibrary
     macOS:    ~/RoLibrary
     Linux:    ~/RoLibrary

2a) Claude Code – run ONE command in a terminal (adjust the path):
     Windows:  claude mcp add --scope user rolibrary -- "C:\RoLibrary\rolibrary-bridge.exe"
     macOS:    claude mcp add --scope user rolibrary -- ~/RoLibrary/rolibrary-bridge.exe
     Linux:    claude mcp add --scope user rolibrary -- ~/RoLibrary/rolibrary-bridge.exe
   Then restart Claude Code and type /mcp – "rolibrary" should be connected.

2b) Cursor / other MCP apps – add a server with the full path to rolibrary-bridge.exe
    as the command (see claude_desktop_config.json for the format).

3) Connect your account – only once per computer
   When Claude starts, a page opens in your browser. Log in and click
   "Connect this PC". No page? Ask Claude for something from RoLibrary, it
   gives you the link.

Good to know
  • Claude Desktop and Claude Code can run at the same time on this computer.
    One click connects all of them (your license is kept in ~/.rolibrary/,
    do not share that folder).
  • macOS: the first start may be blocked. Right-click rolibrary-bridge.exe -> Open once,
    or run:  xattr -d com.apple.quarantine ~/RoLibrary/rolibrary-bridge.exe
  • Your account works on one computer. New computer? Request a device reset
    in your panel.

Help: https://rolibrary.com/panel/support · support@rolibrary.com
