# Parallel docs + 8-bit demo

Single-file HTML demo for Parallel (parallel.ai). Mimics docs.parallel.ai with a toggle into a Game Boy-style mini-game where 5 buildings represent the APIs (Search, Extract, Task, FindAll, MCP) and the Globe NPC is the "Web Index Professor."

Optimized for "delightful in 60 seconds on a phone." Shipping to the team via Slack.

## Hard constraints

- Single `index.html` file. No build step, no npm, no frameworks.
- All sprites drawn with canvas `fillRect`. No external image assets.
- 8-bit mode uses the Game Boy DMG green palette already defined in `PAL`.
- Dialog content stays factually accurate to Parallel's real APIs.
- Must work on both mobile (touch) and desktop (keyboard).
- No em-dashes anywhere, in code or copy.
