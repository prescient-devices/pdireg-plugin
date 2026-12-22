# pdireg plugin for Claude Code

Copyright 2026-present Prescient Devices, Inc.

This plugin adds the pdireg MCP server to Claude Code. With it, Claude can check out a
private Prescient Devices npm package, change it, test it and publish it. Every call
uses your own Prescient Devices login.

The plugin holds settings only. It starts `pdireg mcp`, a command of the pdireg client.
The client is a private package, so this plugin does nothing until the client is
installed.

## Install

1. Install the client. Open <https://pdireg.prescientdevices.us/docs/install>, log in
   with your Prescient Devices account, and run the command that the page shows.
2. In Claude Code, add this marketplace and install the plugin:

   ```text
   /plugin marketplace add prescient-devices/pdireg-plugin
   /plugin install pdireg@pdireg
   ```

3. Start a new Claude Code session. The first pdireg tool call opens the login page
   in your browser.

## Check it

Run `/mcp` in Claude Code. The `pdireg` server must show as connected. If it does not,
run `pdireg --version` in a terminal: if the command is not found, do step 1 again.

On Windows, if the server does not start, add it by hand instead of with the plugin:

```text
claude mcp add pdireg -- cmd /c pdireg mcp
```

## Help

Ask in the Prescient Devices support channel, or read
<https://pdireg.prescientdevices.us/docs>.
