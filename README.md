# ChartCite: Medical Coding Assistant

Reads a doctor's note or a whole hospital file, suggests its codes, and shows the words behind each one. The coder decides.

<a href="https://github.com/fmn00/medical-coding-assistant/issues/new?template=request-access.yml"><img src="docs/request-access.svg" height="44" alt="Request access to the code"></a>

![A two-page hospital file with the words that led to each code highlighted, and the suggested codes with their page numbers](docs/hospital.png)

## The problem

Every hospital stay and most visits end with someone reading the file and typing codes. There are 74,879 for diagnoses and 79,256 for hospital procedures. One note can need a dozen, and the rules are easy to miss: a suspected illness is coded after a hospital stay but not after an office visit, and high blood pressure plus kidney disease is one code, not two.

Fully automatic coding is the wrong answer. A wrong code means a refused claim or an audit, and "the computer said so" is no defense. ChartCite does the reading and the looking up, and leaves the decision and the proof with a person.

## What it does

**Reading**

1. **Opens PDFs in the browser,** many at a time, and puts lines that the paper broke back together. "No evidence of" at the end of one page and "pneumonia" on the next is still a denial.
2. **Reads printed scans** as well, says how sure it is, and asks for a comparison with the paper. Handwriting is refused, not guessed.
3. **Finds diagnoses** and links each code to the exact words and their page. No code appears without a quote.
4. **Knows what not to code.** "Denies chest pain", "mother had colon cancer", or a suspicion on admission that the hospital later ruled out. Everything left out is listed with the reason.
5. **Asks about misspelled words.** "Pnuemonia" is never coded and never skipped in silence. The coder sees what it could mean and which code follows, and picks one, looks up something else, or leaves it. "Hyptension" offers both hypotension and hypertension. A slip that comes up five times is one question.
6. **Finds procedures** for a hospital stay. If the report does not say which side, or whether it was keyhole surgery, it asks. It does not guess.
7. **Applies the official guidelines** and names the section: conditions that share one code, symptoms that belong to a diagnosis, what comes first on a claim, which code a pregnancy of 37 weeks needs.

**Working as a team**

8. **Shares files out** so that everyone has about the same left, and shows a lead what each person finished today.
9. **Stops codes that cannot go together** until one is removed or someone writes why they are unrelated.
10. **Words a question for the doctor** when something is missing, without suggesting the answer.
11. **Learns from corrections.** Wording that coders correct the same way on three files is offered as a rule. A coder proposes it, a lead approves it, and only then is it used.
12. **Shows where coders disagree** with the suggestions, and exports finished files for billing.

![Three misspelled words in a list of diagnoses, each with the words it could mean and their codes](docs/spelling.png)

| The day at a glance | Two diagnoses that exclude each other |
|---|---|
| ![What each coder has left and finished today, and files waiting to be shared out](docs/team.png) | ![Type 1 and type 2 diabetes in one note](docs/conflict.png) |

This is a demo project. Every patient, hospital and note in it is invented.

## How good are the suggestions?

Good enough to save looking up, not good enough to trust alone. That is why a person decides.

**Hospital files it had never seen.** I wrote and coded 17 invented hospital stays by hand. Each was read once before its mistakes were studied. The first readings:

| First reading | Diagnosis codes found | Codes too many | Procedure codes right |
|---|---|---|---|
| First 6 files, when work on hospital stays began | 47 of 56 | 63 | 12 of 14 |
| Next 3 files | 13 of 24 | 10 | 6 of 6 |
| Last 8 files, two rounds | 43 of 51 | 16 | 9 of 10 |

So about 84% of diagnosis codes were found, with two too many per file. The files are now ordinary tests, and it finds all of their codes. That no longer says anything about new files. They were also written by the person who wrote the program, so real files from a hospital will do worse until it has learned that hospital's way of writing.

**Typing mistakes.** 1,013 single mistakes were put into the diagnoses of 21 invented notes. In 812 the code was lost, and for 98% of those the program asked and offered the right code. What is left are mostly slips that make another real word ("heart" and "heat"). It asked nothing about the same notes when they were spelled correctly, and about one question for every four of 250 published case reports.

**Published case reports.** CodiEsp is a public set of 1,000 case reports coded by people. These are the 250 test reports, which were never used to improve the program. They were read twice: when the first version was finished and again after the work on hospital stays, with nearly the same result.

| 250 test reports | Of the codes suggested, right | Of the codes people gave, found | F1 |
|---|---|---|---|
| Exact code | 57% | 45% | 50% |
| Same family (first 3 characters) | 70% | 59% | 64% |

These reports are harder than everyday notes: rare diseases, translated from Spanish by a machine, and coded under rules that also count tests that came back negative.

**Knowing what is denied.** On sentences from real hospital reports labelled by the authors of NegEx, the first version was right on 98.5% of 2,300. After fixing mistakes found there it is right on 99.0%, which is no longer an independent figure.

**On the ten short notes in the demo** it finds all 55 codes and suggests 1 too many. I wrote and coded those notes myself and used them while building, so this shows what it can do, not how often.

Test data: [CodiEsp](https://temu.bsc.es/codiesp/) and [NegEx](https://github.com/chapmanbe/negex). Codes: [ICD-10-CM](https://www.cdc.gov/nchs/icd/icd-10-cm/files.html) and [ICD-10-PCS](https://www.cms.gov/medicare/coding-billing/icd-10-codes), works of the US government.

## Engineering notes

**No AI service, no cost per note, nothing sent away.** The program uses the book's own alphabetic index, 131,000 ways of naming a diagnosis, and rules that can be read and tested. A two-page file takes about a fifth of a second once it is open, and a scan about 4 seconds a page. PDFs and scans are opened in the browser and never uploaded: only their text is saved. The public demo sends nothing anywhere, and a test checks that.

**Every answer can be explained.** Quotes are positions in the original text, so highlights are always the real words.

**Screen and database cannot disagree.** The book's "Excludes1" notes are turned into ranges once. The browser and Postgres use the same ones, and a test compares both on hundreds of pairs.

**The database has the last word.** It checks again that each code exists, can go on a claim, fits the claim and is not part of a forbidden pair, and that the list of decisions adds up to the result.

**The app cannot read a table.** It can only call functions that check who is asking. Each opened note is logged. Notes cannot be edited, and a correction is a new version next to the old one.

**Two people cannot take the same file.** Files are shared out under a lock, and a test has two leads press the button at the same moment.

**It warns about itself.** Doubtful codes cannot be accepted in bulk, and leads are told to look closer when coders agree with everything.

**How it is tested.** 147 tests on the reader, the spelling check, the PDF layout, the review rules and a real Postgres. The browser test works as a visitor, a coder and a lead, reads a crooked scan, codes a whole chart with only a keyboard, and scans 22 screens with axe.

## Limits

- Diagnosis codes are ICD-10-CM and hospital procedure codes are ICD-10-PCS, both the October 2026 edition. Codes for a doctor's own services (CPT) need a license from the American Medical Association. ICD-11 is not supported.
- Procedures are recognised for about 60 common operations. The rest can be searched in the full official list.
- It covers the general guidelines and the most common chapter rules, not all of them. Newborns, injuries with several causes, and cancer sequencing need a coder's full attention. Causes of accidents are not coded.
- No certified coder has reviewed the rules or the invented files.
- English only. Handwriting cannot be read. The spelling check knows the words of the code book, about 60 words for operations and the medicines that have a code of their own. It cannot see a slip that makes another real word.
- It does not connect to a hospital system. Files come in as PDF or text and codes go out as CSV.
- It is designed with HIPAA in mind but is not certified, and has had no outside security review.
- The tests use the local stand-in for sign-in, not Supabase's hosted service.

[Accessibility report](docs/accessibility.md): what was tested for WCAG 2.1 AA, and what was not.

## See the code

The code is private. I give access to people who ask.

1. [Request access](https://github.com/fmn00/medical-coding-assistant/issues/new?template=request-access.yml) and say who you are and what you need it for. The form is public, so if you would rather not say it here, write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).
2. I read every request myself. If I approve it, you get an invitation to a private copy that you can read and run.
3. Access is for evaluation. Using it in a product or a business needs a license.

**You can also** buy it, license it, or have me build a version for your company. Write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).

Copyright © 2026 Farrukh Muhammad Nasir. All rights reserved. See [LICENSE](LICENSE).
