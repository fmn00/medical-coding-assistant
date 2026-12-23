# Accessibility report

Target: WCAG 2.1 level AA. Coding is desk work done all day, often by people who depend on a keyboard, a magnifier or a screen reader to do it.

This is the developer's own report on a demo project. It is not a certification or a formal Accessibility Conformance Report (VPAT).

## What was tested, and how

| Check | How | Result |
|---|---|---|
| Automated rules for WCAG 2.0, 2.1 and 2.2, A and AA, plus best practice | axe-core on 22 screens and states, in every browser test run | No violations |
| Keyboard only | The test codes a whole chart without a mouse: keep, change, search, undo, remove, finish | Passes |
| Focus after an action | The test checks that finishing a chart moves focus to the result | Passes |
| Small screens (1.4.10) | 6 pages at 320 pixels wide. Only tables scroll sideways, inside their own area | Passes |
| Larger text (1.4.4) | The review screen at 200% text size | Passes |
| Color (1.4.1) | Words that led to a code are highlighted, words that were left out are underlined. Both are also listed as quotes in text, and every state is written out | Read by hand |
| Similar letters | The typeface is Atkinson Hyperlegible, which keeps I, l, 1, O and 0 apart, as in I10 and O10 | Read by hand |

## What was not tested

- No screen reader session (NVDA, JAWS, VoiceOver or TalkBack) has been done yet. Automated rules find only part of what a person would.
- No testing with people who use assistive technology.
- Windows high contrast mode, voice control and browser zoom of 400% were not checked by hand.

A real launch would need all three.
