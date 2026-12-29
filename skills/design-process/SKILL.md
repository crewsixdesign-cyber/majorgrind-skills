---
name: design-process
description: Runs the design process before and during a build — draw about three different options for a large redesign, study what works elsewhere, critique and cut your own screen before showing it.
license: MIT
---

# Design Process

Do the thinking in the design tool first, cut hard, and only then build.

## When to use this skill
- You are starting a large redesign or a new product surface
- You are about to show a design to someone for a decision
- You removed UI and need to finish the job behind it

## How to run it
Apply every rule, in this order:
1. For a large redesign, draw about 3 structurally different options in the design tool, then wait for a choice before coding.
2. A rejected option stays rejected. Do not bring it back dressed in new colors.
3. Study Mobbin or an alternative to find inspiration and best practices.
4. Critique your own screen, then delete more, before showing it.
5. Open the finished screen the way the user will — phone and desktop, first load — before showing it. A check that never rendered the page is not a check.
6. Prove it with a measurement, not a look. If you cannot name the number you checked, you did not check.
7. When removing UI, clean up any obsolete plumbing and zombie code wherever necessary.

## What you get
A redesign that starts from real options instead of one guess, a screen that has already survived its own critique, and no dead code left behind by what you removed.

## Worked example
A homepage redesign starts in the design tool as three different structures: one led by a photo, one by the offer, one by proof. The owner picks the offer-led one. Only then does coding start, and the two unused directions are deleted from the codebase, not left as dead files.

## Ground rules
- These rules are the standard, not a menu. Apply all of them, not the ones you like.
- Options means structurally different, not the same layout in three colors.

## Install
```bash
npx skills add crewsixdesign-cyber/majorgrind-skills --skill design-process
```

## From MajorGrind

Free skill from MajorGrind — more free skills for self-starters and small-business owners at https://majorgrind.com
Source and updates: https://github.com/crewsixdesign-cyber/majorgrind-skills
