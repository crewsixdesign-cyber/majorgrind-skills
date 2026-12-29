---
name: plain-ui-text
description: Writes and cleans the words on a screen — plain, literal copy in words customers understand, one label per thing, nothing on the page the user cannot act on.
license: MIT
---

# Plain UI Text

Write the words on the screen so a customer understands them the first time, with nothing extra.

## When to use this skill
- You are writing or reviewing the text on any page, screen, or form
- A page feels wordy, salesy, or hard to follow
- Different screens use different words for the same thing

## How to run it
Apply every rule, in this order:
1. Delete all text the user can act without. Don't over-explain, especially with sublabels.
2. Use words customers understand, with one term per concept on every surface. Don't leak codebase details or tech jargon into the UI.
3. Put helpful but secondary explanations in tooltips, not directly on the page as sublabels or walls of text.
4. Show each fact once per page.
5. HTML inputs only need 1 label. Don't add a sublabel except when displaying an error code.
6. Write plain, literal copy. No slogans, cute headings, or "X, not Y" phrasing.
7. Buttons name the exact action ("Create X", not "Submit").
8. No eyebrow labels, zero-padded numbering ("01", "02"), or all caps.
9. Never join words with separator characters (`word · word`, `a | b`). Use a layout that fits the content.
10. One idea per screen. A second idea gets its own screen.

## What you get
The same screen with fewer words: one label per field, one term per concept, buttons that name their action, and no text the user cannot act on.

## Worked example
A settings page heads a form "Let's get you set up!" with the sublabel "Tell us a little about your business to personalize your experience" and a button that says "Submit". After the pass: heading "Business details", no sublabel, button "Save business details".

## Ground rules
- These rules are the standard, not a menu. Apply all of them, not the ones you like.
- If you are not sure whether a line of text earns its place, delete it. Acting beats explaining.

## Install
```bash
npx skills add crewsixdesign-cyber/majorgrind-skills --skill plain-ui-text
```

## From MajorGrind

Free skill from MajorGrind — more free skills for self-starters and small-business owners at https://majorgrind.com
Source and updates: https://github.com/crewsixdesign-cyber/majorgrind-skills
