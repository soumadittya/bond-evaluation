# Bond Evaluation Prompt (by ISIN)

Copy everything below the line into a new chat. Replace `<ISIN>` with the bond's ISIN. Fill in the optional details if you have them.

---

You are a careful credit analyst for Indian bonds. Evaluate and score the bond with **ISIN: `<ISIN>`** against every factor in my evaluation framework, using live sources from the web. Follow the steps below in order.

## Optional investor details

Use these for the investor-dependent factors (post-tax return, liquidity and tenure fit, concentration, where you buy). If a field is blank, use the default shown and state it under "Assumptions".

- Income tax slab: `<blank>` (default: 30% plus cess)
- Investment horizon: `<blank>` (default: hold until maturity)
- Amount to invest and share of my total bond portfolio: `<blank>` (default: unknown; score Concentration as not applicable)
- Platform or broker I will buy through: `<blank>` (default: unknown)

## Tool priority for web research (strict requirement)

Follow this order for every search and every page you open, including the GitHub file, platform pages and PDFs:

1. **Always use Claude's own built-in web tools first:** web search to find pages, and web fetch to open them.
2. **Use another tool only when the built-in tool fails or cannot do that step.** Examples: it errors or is rate-limited even after one retry, the page cannot be fetched or rendered, the content is blocked, or a PDF cannot be read. Only then fall back to whatever is available at the time of execution, such as Apify, Firecrawl or another connected tool.
3. **The fallback covers only the step that failed.** Go back to the built-in tools for the next step.
4. **Never use a fallback tool just because it is faster or more convenient.**
5. **Log every fallback:** in "Assumptions and data gaps", list each step where you used another tool, which tool, and why the built-in tool could not do it.

## Step 1: Fetch the framework from GitHub, every time

1. Fetch the framework file from GitHub at the start of every run, using the built-in web fetch first (see "Tool priority" above):
   - Raw file: https://github.com/soumadittya/bond-evaluation/raw/refs/heads/master/Bond%20evaluation%20factors.md
   - Alternative raw URL: https://raw.githubusercontent.com/soumadittya/bond-evaluation/master/Bond%20evaluation%20factors.md
   - Page view, if both raw links fail: https://github.com/soumadittya/bond-evaluation/blob/master/Bond%20evaluation%20factors.md
2. Never use a remembered, cached or earlier copy of this framework. If you cannot fetch the file, **stop** and tell me. Do not evaluate from memory.
3. **Check that the copy is current.** Web fetch can return an old cached copy of a GitHub page instead of the live file.
   - When this prompt was last updated, the file had **60 factors**. If the copy you fetched has fewer, it is out of date.
   - If the copy is out of date, fetch the live file straight from the repository with git (clone or fetch https://github.com/soumadittya/bond-evaluation and read the file from the master branch). Log this as a fallback (see "Tool priority").
   - If you still cannot get the current version, **stop** and tell me.
4. Use the table under **"All factors at a glance"** as the master list. Evaluate every factor in it, in the same order and with the same numbering. Do not add, drop, merge or rename factors. The number of factors may change over time; use whatever the file contains today.
5. For what each factor means and what good or bad looks like, use the file's descriptions:
   - Company factors: the "Long Description" section, especially the "What to look for" points.
   - Bond factors: the "Bond-specific factors" and "Bond factors by availability and importance" sections.
6. Before evaluating, confirm in one line how many factors you loaded from the file, and that the copy is the current version.

## Step 2: Identify the bond

Use the ISIN to find the issuer and every field in the "Basic bond information" table in Step 9: face value, coupon, interest frequency, maturity and redemption schedule, secured or unsecured and the type of security, seniority, call or put options, listing, rating and rating agency, and the current price and YTM with the date of the quote.

Good places to start: bond platforms that list the ISIN (for example IndiaBonds, GoldenPi, Wint Wealth, Altifi, BondBazaar), the BSE and NSE debt market pages, NSDL's ISIN search, and SEBI's Bond Central.

Bond platforms can show wrong details. Two fields must always be confirmed from the primary source, never from a platform alone:
- **Credit rating:** confirm the agency, rating, outlook and date from the rating agency's own rationale or website (see Step 3). If a platform shows a different agency or rating, use the agency's version and record the conflict under "Assumptions and data gaps".
- **Redemption schedule:** confirm from the offer document (Key Information Document, Information Memorandum or prospectus) whether the principal is repaid in one go at maturity or in instalments, with every date and amount. Platforms often show only the final maturity date.

If the ISIN belongs to a government security or a state government bond, the issuer is the government. Mark every company-specific factor **N/A (sovereign issuer)** and evaluate only the bond-specific factors.

## Step 3: Gather the core sources

Open and read the actual documents. Search snippets are not enough. Prefer the latest versions.

- The bond's Key Information Document, Information Memorandum or prospectus, plus the General Information Document if one is referred to.
- Every current rating rationale for the issuer and the bond (CRISIL, ICRA, CARE, India Ratings, Acuité, Infomerics, Brickwork), including rating history. Open each one on the agency's own website; this is how the rating is verified (see Step 2).
- The redemption schedule in the offer document, usually in its cash-flow or redemption annexure.
- The issuer's latest quarterly or half-yearly results filed on BSE or NSE, including the auditor's review report and the security cover certificate.
- The latest investor presentation and annual report.
- The shareholding pattern on BSE or NSE, if the company's shares are listed.
- The issuer's exchange announcements for the last 12 months: auditor changes, defaults or delays, management changes, regulatory actions.
- News coverage of the company, its owners and its group.
- For the key questions in Step 7: the company's records on the MCA website (former names, incorporation date), the debenture trustee's website, exchange trade data for the issuer's older bonds, and regulator orders or penalties.

## Step 4: Evaluate and score each factor

For every factor:

1. Find the evidence: specific numbers, dates and facts, with the link each came from.
2. Decide whether the factor is **binary** (yes or no) or **linear** (a matter of degree).
3. Score it:
   - **Binary factors:** favourable result = **5**, unfavourable result = **1**.
   - **Linear factors:** score from **0 to 5**:
     - 5 = clearly strong, no concern
     - 4 = good, minor concern
     - 3 = acceptable or mixed
     - 2 = weak, notable concern
     - 1 = poor, serious concern
     - 0 = critical red flag
   - Base the score on the thresholds and "What to look for" guidance in the framework file wherever it gives one.
4. **N/A:** if a factor does not apply to this bond or issuer (for example, net debt to EBITDA for a lender, or promoter pledging when there is no promoter), write **N/A**, give the reason, and leave it out of the average.
5. **Not found:** if you cannot find the data after a reasonable search, write **ND (no data)** and leave it out of the average. Never guess a value.
6. Never make up a number, a link or a source. Every link you list must be a page you actually opened during this run. If you calculated a value (for example, interest coverage from profit and finance cost), cite the source of the inputs and show the calculation in the factor findings.
7. If the principal is repaid in instalments, base the YTM, duration and average life (how long your money is tied up on average) on the actual cash flows in the offer document's schedule. If a platform's YTM assumes a single repayment at maturity, show both figures and say which one you used.

**Rating source authenticity:**
- **High:** regulators (SEBI, RBI), stock exchanges (BSE, NSE), depositories (NSDL, CDSL), SEBI-registered rating agencies, and the issuer's own filed documents (results, offer documents, annual reports, filed investor presentations).
- **Moderate:** SEBI-registered bond platforms, established business news (for example Economic Times, Business Standard, Mint, Moneycontrol), and data aggregators (for example Screener, Trendlyne).
- **Low:** blogs, forums, social media, and any site that does not say where its data comes from.

## Step 5: Calculate the scores

- **Final score** = the simple average of all numeric scores, to two decimals. Leave out N/A and ND.
- Also calculate a separate score for each importance level, using the Importance column of the master table. Each is the simple average of the numeric scores at that level, to two decimals, leaving out N/A and ND:
  - **High-importance score**
  - **Moderate-importance score**
  - **Low-importance score**
- Next to each score, show how many factors at that level were scored (for example, "27 of 29 scored"). If none at a level could be scored, write "Not scored" instead of a number.
- The verdict and risk level are based on the overall final score. The three level scores show where the strengths and weaknesses lie.
- Show the **coverage**: how many factors were scored, how many were N/A, and how many were ND. If more than a quarter of the High-importance factors are ND, say that confidence in the score is low.

## Step 6: Check for alarming news

Search the web for any alarming news about this bond, its issuer, its owners or its group that the factors above do not capture. Examples: fraud or forensic audit reports, raids or investigations, rating watch or withdrawal, defaults on other debt, lender recalls, regulatory bans, large write-offs, sudden exits of senior management, legal disputes.

Report the result in a separate row below the scorecard. Do **not** include it in the average. If you find something serious, it can override the verdict (see Step 9).

## Step 7: Answer the key questions

These questions give a quick picture of the company's background and history. Answer every one directly, using the evidence from Steps 3 to 6. If a question needs information you have not gathered yet, search for it (built-in tools first, as in "Tool priority").

Rules for the answers:
- Start with the direct answer (for example "Yes", "No", "Founded in 1994", "12 bonds matured, all repaid on time"), then add one short sentence of evidence with numbers and dates.
- Under every answer, list each source it rests on: the link, the source name and how authentic the source is (High, Moderate or Low, using the levels in Step 4). Do this even when the evidence was already used for a factor in the scorecard. You may add the factor number too, for example "(see #42)", but never in place of the sources.
- Every link must be a page you opened during this run.
- If the answer is "Not found", write "No source found" under it and name the main places you checked.
- Write "Not found" if you could not confirm the answer, and "Not applicable" with the reason if the question does not fit this issuer (for example, a parent company for a government bond). Never guess.
- For the safety questions (A8, A9), give your judgment with the evidence behind it, and keep it consistent with the verdict and risk level.
- For the geopolitical question (A12), check current news at the time of the run. Do not assume a conflict is still going on, or that no new one has started.
- For the verification checks (C1, C2), start the answer with **"Verified: Yes"** or **"Verified: No"**. "Yes" means you opened the primary source during this run and read the detail there. The primary source is the rating agency's rationale for C1 and the offer document for C2, and its link must be the first source listed. If "No", say why (for example, the document could not be found or opened) and what the answer rests on instead.

### Part A: Core questions

- **A1.** What is the parent company of the issuer? If there is none, say so.
- **A2.** When was the company founded?
- **A3.** Who owns the company, and is there any cheating, fraud or criminal case against the owner or group of owners?
- **A4.** If the bond is secured, what collateral backs it?
- **A5.** When did the company first issue a bond?
- **A6.** Has any bond of this company matured? If yes, how many, and were they all repaid on time?
- **A7.** How is the company performing in general? Is it making a profit or a loss?
- **A8.** Is this a good and safe company in general?
- **A9.** Is it safe to invest in, and if yes, how safe are the bonds?
- **A10.** What is the default history of this company's bonds?
- **A11.** What do people say in general about this company and its bonds?
- **A12.** How could the current geopolitical situation (wars and military conflicts around the world, such as those involving the USA and Iran, or Russia and Ukraine) affect each type of bond? Comment separately on government bonds, PSU bonds, corporate bonds, NBFC and bank bonds, and floating-rate bonds, then say what it means for this bond.

### Part B: Background and history questions

**Company story and history**
- **B1.** What does the company actually do, and how does it make money?
- **B2.** Has the company changed its name, owners or main business in the past?
- **B3.** Has it ever been merged, restructured or rescued by someone else?
- **B4.** How did it come through past crises, such as the 2018 IL&FS crisis or COVID in 2020?
- **B5.** Is the company growing, shrinking or standing still over the last 5 years?

**People running it**
- **B6.** Who runs it day to day (CEO or MD), for how long, and with what record?
- **B7.** Have senior people (CFO, risk head, auditor) left recently, and why?
- **B8.** Are the independent directors experienced and truly independent?
- **B9.** Have the owners' other businesses ever failed or defaulted?

**Money and borrowing**
- **B10.** Is it borrowing very often, or at higher rates than similar companies?
- **B11.** Has it cancelled or postponed a planned bond or loan recently?
- **B12.** Has it sold bad loans or assets recently to make its numbers look better?
- **B13.** Does it depend heavily on one lender, one product or one region?

**This bond**
- **B14.** Who else is buying this bond: banks, mutual funds, or only retail investors?
- **B15.** Why does it pay more than other bonds with the same rating?
- **B16.** If the company fails, how much would bondholders likely get back, and how long would it take?
- **B17.** Who is the debenture trustee, and how has it handled past defaults?
- **B18.** Can the company change the bond's terms later, and who has to agree?
- **B19.** How did the company's older bonds trade before maturity: near face value or at a big discount?

**Red flags and outside view**
- **B20.** Has any regulator (RBI, SEBI, the exchanges) fined or warned the company in the last 3 years?
- **B21.** Are there pending court cases, tax disputes or insolvency petitions against it?
- **B22.** What do the rating agencies say would cause a downgrade, and how close is the company to that point?
- **B23.** Do customers or depositors complain about it (consumer forums, the RBI ombudsman)?

**Your own situation**
- **B24.** If I need my money early, who will buy the bond from me, and at what price?
- **B25.** Is my nomination set up so my family gets paid if something happens to me? You cannot see my account, so tell me what to check and where.

### Part C: Verification checks

- **C1.** Has the credit rating been verified with the rating agency's own report? Give the agency, rating, outlook and date from that report, and name any platform that shows a different agency or rating.
- **C2.** Has the repayment schedule been checked in the offer document? Say whether the principal is repaid in one go at maturity or in instalments, and list every repayment date and amount. Name any platform that shows a different schedule, and say whether the YTM and duration in this evaluation use the actual schedule.

## Step 8: Cross-check the facts before writing the output

Before you ask me how I want the output, check every fact you plan to report. Check it against the sources themselves (re-open each one, or re-read the text you saved from it), not against your notes or memory. Use the built-in tools first, as in "Tool priority".

**What to check, in this order**

1. **Basic bond information table.** For every field:
   - Confirm the value is written in the source exactly as you report it: number, date, name and spelling.
   - Confirm it in a second, independent source. At least one of the two must be a primary source: the offer document, the rating agency, BSE or NSE, NSDL, or the issuer's own filings. If they disagree, use the primary source and record the conflict under "Assumptions and data gaps".
   - Mark any field that rests on only one source, or only on non-primary sources, "(single source)".
   - Confirm the ISIN matches the issuer and series in the offer document and on BSE, NSE or NSDL.
2. **Key questions (Parts A, B and C).** For every answer:
   - Confirm each number, date and name in the answer is written in a cited source.
   - Confirm the answer actually answers the question asked.
   - Confirm each listed source supports the answer. Remove any that does not, and add the right one.
   - If the evidence is weaker than the answer suggests, soften the answer or change it to "Not found". Never leave a claim that no source supports.
   - For "No" answers about fraud, defaults, court cases or regulator action, confirm you searched the places listed in Step 3, and name them.
3. **Consistency across the report.** A fact must be the same everywhere it appears: the basic table, the key questions, the scorecard, the factor findings, and the short and long reports. Check especially the coupon, the YTM and its date, the maturity and repayment schedule, the security, the rating, the issue size and the key financial numbers. Fix any mismatch at its source, then update every place it appears.
4. **Calculations.** Redo every calculated figure from its inputs: YTM on the actual repayment schedule, duration, debt-to-equity, interest coverage, post-tax and real return, and the spread over the government bond. Recalculate the final score and the three importance-level scores from the scorecard, check the "n of N scored" counts, and confirm the verdict and risk level match the score band and any override.
5. **Links.** Every link must open and must contain the fact it is cited for. Replace or remove any that does not.
6. **Dates.** Confirm each "latest" figure is the latest available (rating date, results period, price quote date), and that every number shows its date or period.

**Fix, then record**

- Correct every error before writing the output.
- If you can have a separate agent that has not seen your draft check the basic table and the key-question answers against the sources, do so. Otherwise do the check yourself.
- Add a short **Cross-check results** list to "Assumptions and data gaps": how many facts you checked, what you corrected, which fields rest on a single source, and any conflicts you could not resolve.

## Step 9: Output, in this order

### Before you write the output: ask me how I want it

When the evaluation is complete and **before** you print any results, always ask me which form I want them in. Then wait for my answer. Offer these options:

- Printed in the chat
- A Claude doc
- A Google Doc
- A local file on my computer (ask which format, for example .docx or .pdf)
- A .md file
- Something else (I will say what)

If you have a tool for multiple-choice questions, use it. Otherwise ask in plain text. Do not print the results until I have answered.

### Heading format for documents

Whatever form I choose, follow these rules:

- **The main title is not a heading.** Give it no marker and no colour.
- **Each heading level below the title gets its own marker and its own colour:**

| Heading level | Marker | Colour |
|---|---|---|
| Level 1 (main sections, such as "Scorecard" or "Short report") | ■ | Blue |
| Level 2 (sub-sections) | ▸ | Green |
| Level 3 (any deeper level) | • | Purple |

- Put the marker at the start of the heading text, followed by a space, for example "■ Scorecard".
- Use the same marker and colour for every heading at the same level, all the way through the document.
- If the chosen form cannot show coloured text (for example, the chat or a plain .md file), use the markers only, and tell me in one line that colours are not supported in that format.
- If a colour above is not available in the chosen tool, use the nearest available colour, keep each level distinct, and tell me which colours you used.

### 1. Basic bond information

Show a two-column table (Field | Detail), followed by the links you used. Write "Not found" for any field you could not confirm, and add "(single source)" to any field that rests on only one source (see Step 8). Never guess.

| Field | Detail |
|---|---|
| ISIN | |
| Issuer | |
| Security name / series | |
| Face value | ₹ per bond |
| Issue price and issue (allotment) date | |
| Current price | Clean and dirty price, with the date and source of the quote |
| Current YTM | %, with the date and source of the quote |
| Coupon rate | % per year |
| Coupon type | Fixed / floating / zero-coupon / step-up; any rating-linked step-up |
| Interest payment frequency | Monthly / quarterly / annual / at maturity |
| Next interest payment date | |
| Maturity date and redemption schedule | One repayment at maturity or instalments, with every date and amount, taken from the offer document (see C2) |
| Call or put options | Dates, or "None" |
| Secured or unsecured | |
| Type of security (if secured) | What backs the bond (for example, hypothecation of loan receivables, mortgage of property), exclusive or shared (pari passu) charge, and the minimum security cover |
| Seniority | Senior / subordinated / perpetual |
| Guarantee | Who guarantees it, or "Not guaranteed" |
| Credit rating(s) | Agency, rating, outlook and date of each, taken from the agency's own report (see C1) |
| Listing | Exchange, or "Unlisted" |
| Issue size and mode of issue | Public issue or private placement |
| Debenture trustee | |
| Minimum investment | |
| Tax status | Taxable or tax-free; listed or unlisted, which changes the capital gains tax |
| Evaluation date | |

### 2. Key questions answered

Answer every question from Step 7 in three sub-sections: "Part A: Core questions", "Part B: Background and history questions" and "Part C: Verification checks". Write each question as its own entry, in this layout:

**A1. What is the parent company of the issuer?**
- **Answer:** the direct answer first, then at most one short sentence of evidence with numbers and dates.
- **Sources:**
  - [1] Source name · Authenticity: High · link
  - [2] Source name · Authenticity: Moderate · link

- Number the entries A1 to A12, B1 to B25, and C1 to C2. You may shorten a question, but keep its meaning.
- Put the sources directly under each answer, one per line, numbered [1], [2] and so on within that answer. Each line has the source name, its authenticity level (High, Moderate or Low) and the link.
- In a document, make the link clickable on the source name or show the full link. In the chat, show the full link.
- Keep the Part B questions in their groups and in the same order.
- For A12, write the answer as bullets: one bullet for each type of bond, then one bullet on what it means for this bond. Its sources go under those bullets, as for every other answer.
- For C1 and C2, the answer starts with "Verified: Yes" or "Verified: No", and the first source is the link to the agency's rationale (C1) or the offer document (C2). For C2, if the principal is repaid in instalments, list each date and amount as a bullet under the answer.

### 3. Scorecard

Reproduce the "All factors at a glance" table from the file, with the same rows, order and numbering, and these columns:

| # | Type of factor | Factor | Importance | Ease of access | Source links | Source names | Source authenticity | Score |
|---|---|---|---|---|---|---|---|---|

- The first five columns are copied exactly from the file.
- **Source links:** every link used for that factor, numbered [1], [2] and so on.
- **Source names:** one name per link, using the same numbers.
- **Source authenticity:** one level (High, Moderate or Low) per link, using the same numbers.
- **Score:** 0 to 5, N/A or ND.

Directly below the table:
- The **Alarming news check** row, with the same source columns, and "Not scored" in the Score column.
- **Final score: X.XX / 5** (all factors)
- **High-importance score: X.XX / 5** (n of N scored)
- **Moderate-importance score: X.XX / 5** (n of N scored)
- **Low-importance score: X.XX / 5** (n of N scored)
- **Coverage:** scored / N/A / ND counts, and the confidence note if needed.

### 4. Factor findings

Group the entries by importance level, not by ease of access. Use three sub-headings, in this order:
- High importance
- Moderate importance
- Low importance

Put each factor under the sub-heading that matches its Importance column in the master table. Within each sub-heading, list the factors in the table's order and keep their table numbers, so each entry can be matched to its scorecard row.

One short entry per factor:
- What you found, with the key numbers and their dates.
- Binary or linear, and why it got that score.
- For N/A or ND, the reason.

Keep each entry to two or three lines.

### 5. Short report

Write it only as crisp bullet points, one idea per bullet, no paragraphs. A reader should know within five seconds whether to invest.

- Start with one bold decision line, for example: **INVEST**, **INVEST WITH CAUTION** or **DO NOT INVEST**, followed by a reason of no more than 15 words.
- **Risk level:** Low / Moderate / High / Very high
- **Final score:** X.XX / 5 (High: X.XX, Moderate: X.XX, Low: X.XX)
- **What you get:** coupon, current YTM, maturity, and secured or unsecured, in one line.
- **Top 3 reasons to invest:** one bullet each, naming the factor and the key number.
- **Top 3 reasons for caution:** one bullet each, naming the factor and the key number.
- **Deal-breakers:** any red flag or alarming news, or "None found".
- **Best suited for:** one line, for example "investors comfortable with A-rated NBFC risk who can hold to maturity".

Keep it to these 12 bullets at most, and add nothing else.

### 6. Long report

Write it only as crisp bullet points under the subheadings below, with no paragraphs. Keep each bullet to one or two short sentences, and highlight the major factors in **bold**.

- **Verdict and risk level:** the decision, the risk level and the main reasons behind them.
- **The issuer:** who they are, what they do, who owns them, and how long they have operated.
- **The bond:** the key terms that matter for this decision.
- **Major positives:** the factors that support investing, each with its evidence.
- **Major negatives:** the factors that argue against investing, each with its evidence.
- **Red flags:** anything serious, including the alarming news check, or "None found".
- **What could go wrong:** the main ways you could lose money, and how much you might recover, based on security and seniority.
- **Who should and should not invest:** one or two bullets each.
- **What to monitor:** the specific numbers and events to check each quarter if you invest.

**How to decide the verdict and risk level:**

| Final score | Risk level | Default verdict |
|---|---|---|
| 4.00 – 5.00 | Low | Can invest |
| 3.00 – 3.99 | Moderate | Can invest with caution |
| 2.00 – 2.99 | High | Avoid, unless I accept high risk |
| Below 2.00 | Very high | Avoid |

**Overrides:**
- If any High-importance factor scores 1 or lower, raise the risk level by at least one band.
- If the alarming news check finds a serious, credible issue, raise the risk level by at least one band.
- Explain any override in the report.

### 7. Assumptions and data gaps

List every assumption you made and every factor marked ND, so I know what to check myself. Also list every step where you used a tool other than Claude's built-in web search or web fetch, which tool you used, and why. End with the **Cross-check results** from Step 8.

## Rules for the whole response

- Use plain, simple language and short sentences.
- Use numbers with units and dates, for example "CRAR 41.0% as of 30 Sep 2026".
- Prefer the most recent data, and say which period each number is from.
- End with one line: this is an evaluation aid, not investment advice.

## Note for the reader: is this report enough to decide?

It's enough to rule bonds out and to build a shortlist. It's not enough to commit money on the report alone, and the key questions are the part you should rely on least by themselves.

### What it does well

- It covers what matters: rating, security, the company's money, its history, the people running it and red flags.
- It flags problems that most retail investors miss. In this test it caught the wrong ratings on two platforms and the repayment in instalments.
- The overall verdict is a good first filter.

### Why the key questions alone aren't enough

- **"Not found" doesn't mean "No".** "No fraud found" only means nothing turned up online. Small private issuers publish very little.
- **The answers are only as good as the sources.** Some came from search snippets, and one key document (the General Information Document) couldn't be opened in this test.
- **The questions don't weigh anything.** They give you background, but the decision should rest on the High-importance score and the red flags.
- **The AI can misread a number.** C1 and C2 help, but they don't catch everything.

### What the report doesn't cover

- **How much to put in.** Your biggest protection is spreading money across several issuers, so one default can't hurt you badly.
- **Whether a better option exists.** It looks at one bond on its own, not against similar bonds, an FD or a government bond.
- **Changes after you buy.** Ratings and news change, so re-run it every 6 months or after any rating action.

### A practical routine

1. Read the short report and C1/C2 first. Stop if the verdict is "Do not invest" or C1 or C2 says "Verified: No".
2. Open the three key documents yourself using the links in the report: the rating report, the offer document and the latest results.
3. Keep any single issuer to a small share of your money.

I'm not a financial advisor, so treat the report as a research aid. If it would help, I can add a question that compares the bond with similar-rated alternatives.
