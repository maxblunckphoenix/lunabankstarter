# The plan

## NEXT: start here

Rewrite this block at the end of every session, so that you, a teammate, or Claude can start from it cold.

- **Where it stands:** Humans First's front door is built: `site/index.html`, a static page using `humans-first/tokens.css` and the logos. Max chose its layout (16 Dec 2026): promise-led top, bold navy look, logo and type only, and three sections (the three promises, how it works, is this for me?). Round two, Stella's application, was not started. Max chose to move straight to their own lender.
- **What is next:** make a new repository from the template for Max's own lender (working name LunaBank, moon theme). Write its `brand.md` first, then its front door, then the application part from `borrower/application-answers.json` with no Social Security number. To view this repo's page, serve the repo root (for example `python -m http.server`) and open `/site/index.html`.
- **What is open, and who owns it:**
  - Max: the "Apply" buttons go to `site/apply.html`, which does not exist yet.
  - Max: decide whether the moon changes only the brand or any lending rules. No moon rule exists in `knowledge/`, so none is to be invented.
  - Max: four questions for evaluating Stella that the guidelines do not answer: the interest rate (needed for PITI, DTI and reserves); the expense factor, 50% standard or the accountant's 48%; whether her retirement account counts toward reserves; and closing costs.
  - Worked so far, from the raw statements: deposits counted come to $192,000, at 50% that is $8,000 a month qualifying income, which matches her facts file. Two savings transfers ($3,000 Feb, $2,500 Jul) and one unexplained $9,400 mobile deposit (May) are left out. LTV is 85.0%, right at the limit for a 712 score.
- **What was not checked by hand:** the page was looked at only at a narrow (about 766px) width, not on a wide desktop or a phone. The footer color change was not looked at after it was made. Nunito loads from Google Fonts; without internet the page falls back to a system font.

## Done by hand

Anything you did by hand that Claude could have done. If something is on this list twice, make it a rule in `CLAUDE.md` or a script.

- 

## Work

- [x] Session 1, in class: Humans First's front door
- [ ] Session 1: the start of Stella's application at Humans First (skipped; to be built in my own lender instead)
- [ ] Before session 2: my own lender, with its name and brand, its front door, and the application part
- [ ] Before session 2: read Anthropic's report "Working with AI"
