---
name: less-ui
description: Cuts a screen down to what the user needs — removes low-value data, extra borders, badges, and decoration until the page feels calm and every element earns its place.
license: MIT
---

# Less UI

Remove everything on the screen that does not help the user act, until what is left is obvious.

## When to use this skill
- A page feels busy, crowded, or overwhelming
- You are adding a new element and want to check what should leave to make room
- A design review where the honest note is "there is too much here"

## How to run it
Apply every rule, in this order:
1. Be as minimal as reasonably possible. A page shouldn't feel busy or overwhelm the user with text or busy UI.
2. Delete low-value data: unnecessary counts or timestamps, KPI tiles, and share bars, unless the user can act on them.
3. Use the fewest borders possible, and never nest them.
4. Never use a colored left border as an accent.
5. Use a badge only for an exception the user must notice, never for the default case or plain metadata.
6. Use color only for meaning.
7. No glows, gradients, pulsing dots, or decorative icons.
8. Never use a sparkle or wand icon to stand in for AI or magic. Pick an icon that matches the meaning.
9. Hide a section that doesn't apply. Show an empty state with a CTA only when the user can add the missing data.

## What you get
A calmer screen: fewer boxes, fewer numbers, color only where it means something, and sections that appear only when they apply.

## Worked example
A dashboard opens with four KPI tiles, a share bar, and a glowing badge on every row. After the pass: the tiles and share bar are gone, the badge shows only on the one row that needs attention, and the page opens on the list the user came for.

## Ground rules
- These rules are the standard, not a menu. Apply all of them, not the ones you like.
- Deleting is the default. An element stays only when the user can act on it or would be blocked without it.

## Install
```bash
npx skills add crewsixdesign-cyber/majorgrind-skills --skill less-ui
```

## From MajorGrind

Free skill from MajorGrind — more free skills for self-starters and small-business owners at https://majorgrind.com
Source and updates: https://github.com/crewsixdesign-cyber/majorgrind-skills
