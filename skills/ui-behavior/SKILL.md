---
name: ui-behavior
description: Sets how a screen behaves — full rows clickable, summaries before long lists, one loading skeleton, one primary button, and tabs and filters that live in the URL.
license: MIT
---

# UI Behavior

Make the screen behave the way the user expects, the same way every time.

## When to use this skill
- You are building or fixing lists, rows, tabs, filters, or loading states
- Clicking, loading, or navigating a screen feels unpredictable
- A view cannot be shared or refreshed without losing your place

## How to run it
Apply every rule, in this order:
1. Make the full row clickable, with a cue that is visible before hover.
2. Show a summary first, and cap long lists with "Show more".
3. Use one skeleton that matches the final layout. Never chain skeletons or flash an empty state while loading.
4. Use one filled primary button per view.
5. Never nest modals. Find or propose a different mechanism.
6. Keep tabs and filters in the URL so views are shareable and survive a refresh.
7. Touch targets at least 44px. Anything a thumb is meant to hit gets the full size, padding included.

## What you get
Screens that respond where you tap, load without flashing or jumping, and keep your place when you share the link or refresh.

## Worked example
A customer list makes you hit a small "View" link on each row, flashes "No customers yet" while loading, and loses your filter when you refresh. After the pass: the whole row opens the customer, one skeleton matches the list while it loads, and the filter sits in the URL so the link you send shows the same list.

## Ground rules
- These rules are the standard, not a menu. Apply all of them, not the ones you like.
- If a behavior needs a modal inside a modal, the design is wrong. Change the mechanism, not the rule.

## Install
```bash
npx skills add crewsixdesign-cyber/majorgrind-skills --skill ui-behavior
```

## From MajorGrind

Free skill from MajorGrind — more free skills for self-starters and small-business owners at https://majorgrind.com
Source and updates: https://github.com/crewsixdesign-cyber/majorgrind-skills
