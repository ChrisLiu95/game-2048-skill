---
name: game-2048
description: Play the classic 2048 puzzle game. Swipe to merge tiles and reach 2048!
---

# 2048 Game

## Instructions

When the user wants to play 2048 or mentions the 2048 game, call the `run_js` tool with the following exact parameters:
- script name: index.html
- data: A JSON string with the following field:
  - action: String. Always set to "start".
