# ChartCite

Reads a medical note, suggests its diagnosis codes, and shows the words behind each one. The coder decides.

<a href="https://github.com/fmn00/chartcite/issues/new?template=request-access.yml"><img src="docs/request-access.svg" height="44" alt="Request access to the code"></a>

![A note with the words that led to each code highlighted, and the suggested codes next to it](docs/demo.png)

## The problem

Every visit to a doctor or hospital in the United States ends with someone reading the note and typing diagnosis codes. There are 74,879 of them. One note can need a dozen, and the rules are easy to miss: a suspected illness is coded after a hospital stay but not after an office visit, and high blood pressure plus kidney disease is one code, not two.

Fully automatic coding is the wrong answer. A wrong code means a refused claim or an audit, and "the computer said so" is no defense. ChartCite does the reading and the looking up, and leaves the decision and the proof with a person.

## What it does

1. **Finds diagnoses in plain notes** and links each code to the exact words. No code appears without a quote.
2. **Knows what not to code.** "Denies chest pain", "rule out pneumonia", "mother had colon cancer" and "return if fever" are not the patient's diagnoses. Everything left out is listed with the reason.
3. **Applies the official guidelines,** and names the section: conditions that combine into one code, symptoms that belong to a diagnosis, what comes first on a claim.
4. **Stops codes that cannot go together,** such as type 1 and type 2 diabetes, until one is removed or someone writes why they are unrelated.
5. **Notices what is missing.** If the note does not say which knee, it words a question for the provider that does not suggest the answer.
6. **Learns an office's own wording.** One person proposes, a lead approves, and every note after that is read with it.
7. **Shows leads where coders disagree** with the suggestions, and exports finished charts for billing.

| Two diagnoses that exclude each other | A chart being coded |
|---|---|
| ![Type 1 and type 2 diabetes in one note](docs/conflict.png) | ![Keeping, changing and checking codes](docs/chart.png) |

This is a demo project. Every patient and note in it is invented.

## How good are the suggestions?

Good enough to save looking up, not good enough to trust alone. That is why a person decides.

**Finding codes.** CodiEsp is a public set of 1,000 case reports coded by people. These are the 250 test reports, kept aside until the program was finished:

| 250 test reports | Of the codes suggested, right | Of the codes people gave, found | F1 |
|---|---|---|---|
| Exact code | 57% | 44% | 50% |
| Same family (first 3 characters) | 70% | 59% | 64% |

These reports are harder than everyday notes: rare diseases, translated from Spanish by a machine, coded under another country's habits. Results on real US office notes are unknown, because such notes are not public.

**Knowing what is denied.** On sentences from real hospital reports labelled by the authors of NegEx, the first version was right on 98.5% of 2,300. After fixing mistakes found there it is right on 99.0%, which is no longer an independent figure.

**On the ten notes in the demo** it finds all 54 codes and suggests 2 too many. I wrote and coded those notes myself and used them while building, so this shows what it can do, not how often.

Test data: [CodiEsp](https://temu.bsc.es/codiesp/) and [NegEx](https://github.com/chapmanbe/negex). Codes: [ICD-10-CM](https://www.cdc.gov/nchs/icd/icd-10-cm/files.html), a work of the US government.

## Engineering notes

**No AI service, no cost per note, nothing sent away.** The program uses the book's own alphabetic index, 131,000 ways of naming a diagnosis, and rules that can be read and tested. A note takes about 25 milliseconds in a browser. The public demo sends nothing anywhere, and a test checks that.

**Every answer can be explained.** Quotes are positions in the original text, so highlights are always the real words.

**Screen and database cannot disagree.** The book's "Excludes1" notes are turned into ranges once. The browser and Postgres use the same ones, and a test compares both on hundreds of pairs.

**The database has the last word.** It checks again that each code exists, can go on a claim, fits the claim and is not part of a forbidden pair, and that the list of decisions adds up to the result.

**The app cannot read a table.** It can only call functions that check who is asking. Each opened note is logged. Notes cannot be edited, and a correction is a new version next to the old one.

**It warns about itself.** Doubtful codes cannot be accepted in bulk, and leads are told to look closer when coders agree with everything.

**How it is tested.** 61 tests on the reader, the review rules and a real Postgres. The browser test works as a visitor, a coder and a lead, codes a whole chart with only a keyboard, and scans 13 screens with axe. Ten mistakes were put into the code on purpose, and the tests caught all ten.

## Limits

- Diagnosis codes only (ICD-10-CM, October 2026 edition). Procedure codes (CPT) need a license from the American Medical Association.
- It covers the general guidelines and the most common chapter rules, not all of them. Pregnancy, newborns, injuries with several causes, and neoplasm sequencing need a coder's full attention.
- English notes as plain text. No scans, handwriting or PDF.
- No certified coder has reviewed the rules or the ten demo notes.
- It does not connect to an electronic health record. Notes come in as files and codes go out as CSV.
- It is designed with HIPAA in mind but is not certified, and has had no outside security review.
- The tests use the local stand-in for sign-in, not Supabase's hosted service.

[Accessibility report](docs/accessibility.md): what was tested for WCAG 2.1 AA, and what was not.

## See the code

The code is private. I give access to people who ask.

1. [Request access](https://github.com/fmn00/chartcite/issues/new?template=request-access.yml) and say who you are and what you need it for. The form is public, so if you would rather not say it here, write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).
2. I read every request myself. If I approve it, you get an invitation to a private copy that you can read and run.
3. Access is for evaluation. Using it in a product or a business needs a license.

**You can also** buy it, license it, or have me build a version for your company. Write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).

Copyright © 2026 Farrukh Muhammad Nasir. All rights reserved. See [LICENSE](LICENSE).
