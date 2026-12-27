# TIC Event Suite for Vectorworks (0.7.98)

Lets your own Claude work in your Vectorworks drawing through the TIC Event Suite: draw, place TIC objects, change their settings, organise layers and sheets, and run the suite's reports and jobs.

You need: Vectorworks with the TIC Event Suite on the Pro plan, the TIC-ES Control Panel open with Claude link on, and to sign in to the connector with your licence the first time.

What Claude reads from your drawing, pictures included, passes through TIC's connector to Claude. Claude never runs scripts in your Vectorworks. Privacy notice: https://theimaginationcollaborative.online/claude/privacy

Claude can get things wrong. Save your drawing before big changes and check every result. Planning figures are guidance only and must be checked by a relevant professional against your local rules.

This plugin holds no TIC code. It carries the connector's address and instructions for Claude. Everything Claude does runs inside your Vectorworks through the suite.

## What Claude can change, and what leaves your computer

On your computer, only when you ask for it or say yes:

- The drawing in front of you. Undo takes most changes back.
- Vectorworks preferences and the suite's own defaults. These reach every drawing and Undo does not take them back, so Claude gives you the old value first.
- Files: reports, PDFs, exports and saved drawings, in the folder you choose.
- Styles, symbols and units brought in from the TIC and Vectorworks libraries.

Sent out, for the features that need it:

- Report pages you publish, Event Brief answers you give, and each Drawing Audit report: sent to TIC and kept on your own TIC portal.
- The site's address or position, when you ask Claude to find or trace the site: sent through TIC to outside map services, such as OpenStreetMap.

This plugin tells Claude never to change your Vectorworks workspace. The connector does have actions that can add a tool to a workspace or switch it. They ask you first.

## Install

In Claude: Customize, Plugins, Add marketplace, enter TheImaginationCollaborative/tic-claude-plugins, then install TIC Event Suite for Vectorworks.

In Claude Code:

    /plugin install tic-event-suite-for-vectorworks --marketplace TheImaginationCollaborative/tic-claude-plugins
