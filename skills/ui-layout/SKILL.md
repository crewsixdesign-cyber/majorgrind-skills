---
name: ui-layout
description: Lays out a screen so related things sit together, controls sit next to what they change, the main content fits above the fold, and nothing shifts while loading.
license: MIT
---

# UI Layout

Arrange the screen so the eye lands in the right order and nothing moves while the page loads.

## When to use this skill
- You are laying out a new page or rearranging an existing one
- A screen feels scattered, cramped, or hard to scan
- Content jumps around while the page loads or when you hover

## How to run it
Apply every rule, in this order:
1. Use the proximity principle in all designs: related items sit close together, and larger gaps between groups give the page visual breaks.
2. Put each control next to the thing it changes.
3. Keep the main content and the main action in the first screen on a phone, and check the laptop width after.
4. Give each view one dominant element.
5. Use the shared page container. Inside it, use the available width before wrapping or truncating, and don't add extra max widths to text.
6. Align items exactly, and give sibling controls the same size.
7. No layout shift: reserve space for loading, hover, and selected states, and never change font weight on selection.

## What you get
A screen with one clear focus, groups you can read at a glance, controls where your hand expects them, and a layout that holds still.

## Worked example
A pricing page scatters the price, the features, and the buy button across three columns with a settings toggle in the header. After the pass: one dominant price block, the button beside it, the toggle moved next to the setting it changes, and everything important visible on a laptop without scrolling.

## Ground rules
- These rules are the standard, not a menu. Apply all of them, not the ones you like.
- Check the layout at a narrow width before calling it done, not after someone complains.

## Install
```bash
npx skills add crewsixdesign-cyber/majorgrind-skills --skill ui-layout
```

## From MajorGrind

Free skill from MajorGrind — more free skills for self-starters and small-business owners at https://majorgrind.com
Source and updates: https://github.com/crewsixdesign-cyber/majorgrind-skills
