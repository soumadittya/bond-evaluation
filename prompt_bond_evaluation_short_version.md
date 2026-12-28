# Bond evaluation lite prompt

Copy everything below the line into a new chat. Replace `<ISIN>` with the bond's ISIN.

---

Evaluate the Indian bond with ISIN **<ISIN>**. This is a focused check, not a full scoring exercise, so work efficiently.

## 1. Pull the GitHub files, every time

Fetch these three files fresh at the start of every run. Never use a copy from memory, from an earlier run or from this prompt.

| File | What it gives you | Raw link |
|---|---|---|
| Bond details fields | The rows of the basic information table | https://raw.githubusercontent.com/soumadittya/bond-evaluation/master/bond_details_feilds.md |
| Question list | The questions, their numbers and their headings | https://raw.githubusercontent.com/soumadittya/bond-evaluation/master/question_list_important.md |
| Re-check list | The question numbers to cross-check | https://raw.githubusercontent.com/soumadittya/bond-evaluation/master/Re-check%20List.md |

- Add a cache-busting query to each link, for example `?nocache=` followed by the current date and time, so you get the live file and not an old cached copy.
- If a fetch fails, try the page view (replace `raw.githubusercontent.com/soumadittya/bond-evaluation/master/` with `github.com/soumadittya/bond-evaluation/blob/master/`), then a live fetch with another tool (see section 2).
- If the Re-check list comes back empty, confirm on its page view that the file really is empty. If it is, skip the cross-check (section 7) and say so in the doc.
- If you cannot get a file at all, stop and tell me. Do not work from memory.

## 2. Web research rule (strict)

- Use Claude's own web search and web fetch first, for everything.
- Use an external tool (for example Firecrawl or Apify, whichever is available in this session) only when the built-in tools cannot get the information: a page that is blocked or fails, a PDF that comes back unreadable, or a page that needs rendering.
- Note each use of an external tool for the "Notes" section: what it was for and why.

## 3. Work efficiently

- Start with the core documents, which answer most questions at once:
  - the rating agency rationale(s) for the issuer (CRISIL, ICRA, CARE, India Ratings, Acuité, Infomerics, Brickwork)
  - the bond's offer document (Key Information Document, Information Memorandum or prospectus)
  - the latest financial results and recent exchange filings (BSE, NSE)
  - one or two bond platforms that list the ISIN (for example IndiaBonds, Groww, Wint Wealth, GoldenPi)
- Answer everything you can from these, then search only for what is still missing.
- Read each source once and note what it says. Reuse it across the table and the answers. Re-open a source only for the cross-check.
- Do not load or score the 60-factor framework. It is not part of this prompt.

## 4. Basic bond information table

Put this table at the start of the doc. Use the fields from the bond details file, in its order, one row per field.

| Field | Detail | Source link | Source name | Authenticity |
|---|---|---|---|---|

- **Detail:** the value with units and dates, for example "₹10,000 per bond" or "10.16% on 11 Dec 2026".
- **Source link:** the page or document the value comes from. **Source name:** a short name, for example "CRISIL rationale, 26 Oct 2026".
- If you calculated a value, write "My calculation" as the source name and link to the source of the inputs.
- Take the credit rating from the rating agency's own report and the repayment schedule from the offer document, never from a platform alone. If a platform shows something different, note the conflict in the Notes section.
- Write "Not found" for anything you could not confirm. Never guess.
- **Evaluation date:** today's date.

Authenticity levels, for the table and the answers:
- **High:** primary or official sources: the offer document, rating agencies, BSE, NSE, NSDL, SEBI, RBI, MCA, and the company's own filings and results.
- **Moderate:** established bond platforms and reputable news media.
- **Low:** blogs, forums, aggregators and unknown sites.

## 5. Ratings table

Put this table right after the basic bond information table, under the heading "Ratings". Search every rating agency that might rate this bond: CRISIL, ICRA, CARE, India Ratings, Acuité, Infomerics and Brickwork. Add one row for each agency that rates it.

| Rating Agency name | Rating | Link to the source | Authenticity level |
|---|---|---|---|

- **Rating:** the rating, outlook and date, for example "A+ / Positive, 26 Oct 2026".
- **Link to the source:** the agency's own rationale or rating page, so the authenticity is High wherever you can find it. Use a platform or news page only if the agency's own page cannot be found, and give it a lower authenticity level.
- Rate the link's authenticity with the levels in section 4.
- List only ratings for this bond. If an agency rates the issuer but you could not confirm that it rates this ISIN, add the row anyway and say so in the Rating cell.
- If a rating was withdrawn or is on watch, say so in the Rating cell.
- If no agency rates the bond, write one row: "No rating found", with the places you checked.
- Keep the "Credit rating(s)" row in the basic table consistent with this table.

## 6. Answer the questions

- Use the question file's headings exactly: its top heading as a level-1 heading, then each section heading (A., B., C. and so on) as a level-2 heading, in the same order.
- Under each section, answer every question in order. Start with the question number and text in bold, exactly as in the file, including sub-questions (for example A.8.1).
- **Length:** aim for 7 to 8 short bullet points, one sentence each. Use fewer for a simple fact, such as a date or a name, and more for a hard question.
- If a question itself asks for a length or level of detail (for example "answer in a detailed manner"), follow the question instead of the default length.
- If a question applies only in some case and that case does not hold (for example, A.8's sub-questions when there is no parent company), write "Not applicable" and the reason in one line.
- If two questions overlap, answer both; keep the second answer short.
- If you could not find something, write "Not found" and list the places you checked. "Not found" never means "No".
- **Public and private bonds:** when a question asks about public and private bonds separately, use these meanings:
  - A public issue is offered to retail investors through a prospectus.
  - A private placement is sold to selected investors through a Key Information Document or Information Memorandum. It can still be listed on an exchange, so "listed" does not mean "public".
- **The company's past bonds:** to find all of them, including those already repaid, check NSDL's ISIN search or SEBI's Bond Central (every ISIN the issuer has issued, with its status), the list of rated instruments in the rating agencies' reports (repaid bonds often appear there as withdrawn ratings), and the issuer's exchange filings on interest and principal payments. To see whether a bond that was due to be repaid in one go was actually paid in parts, compare its original redemption terms in its offer document with those payment filings.
- **Risk questions:** for questions about the risks of investing in the company or in this bond, start with the risk factors section of the offer document and the weaknesses and downgrade triggers in the rating reports. Then add the risks you found while answering the other questions.
- Under every answer, list its sources in this layout:

  **Sources:**
  - [1] Source name · Authenticity: High · link
  - [2] Source name · Authenticity: Moderate · link

## 7. Cross-check only the questions in the Re-check list

- Cross-check only the question numbers in the Re-check list. Do not cross-check anything else.
- For each listed question:
  - Re-open every cited source and confirm that each number, date and name in the answer is written there.
  - Confirm the answer with at least one more independent source, preferably a High-authenticity one. If sources disagree, use the most authentic one and say so in the answer.
  - Confirm the answer actually answers the question. Correct or soften anything the sources do not support.
  - Add "(re-checked)" after the question number in the doc.
- If a listed number does not exist in the question file, say so under "Cross-check results".

## 8. Alarming news check

After answering the questions, search the news for anything bad an investor should know about this bond, the issuer, its owners and its parent company:
- defaults or delayed payments, rating downgrades or rating watches
- fraud, raids or criminal cases, and action by regulators
- insolvency petitions and large lawsuits
- exits of auditors or senior management, and sudden business trouble

Search the last 12 months first, then older major events.
- Report each finding in one or two bullets with its date, source link and authenticity.
- If something is serious, say so clearly at the top of this section.
- If you find nothing, write "No alarming news found" and list what you searched.

## 9. Link To Buying Platforms

Build this section last, after everything else is done. In the doc, place it at the very beginning, before the basic bond information table (see section 10).

Find the pages where this bond can be bought on online bond platforms, for example IndiaBonds, GoldenPi, Wint Wealth, Groww, Upstox, Jiraaf, Grip Invest, Altifi, Aspero, BondsIndia, Stable Money and BondBazaar.

| Platform | Link to this bond's page | Note |
|---|---|---|

- Reuse the platform pages you already opened; search only for the other platforms.
- Link to the page for this exact bond, not the platform's home page. Confirm the page shows this ISIN.
- **Note:** what the page shows, in a few words: price or YTM with its date, or "Sold out" or "Not available to buy" if the page says so.
- Leave out platforms that do not list this bond. Under the table, add one line naming the platforms you checked where it was not listed.
- If no platform lists it, write "Not found on any platform checked" and name the platforms you checked.

## 10. Save to a Claude Doc

Create a new Claude Doc titled "Bond evaluation: <ISIN> – <issuer short name>", with the content in this order:
1. One line under the title: issuer, bond name and evaluation date.
2. Link To Buying Platforms (the table from section 9). It goes first, before the basic table, even though you build it last.
3. Basic bond information (the table from section 4).
4. Ratings (the table from section 5).
5. The question file's headings with the answers (section 6).
6. Alarming news check (section 8).
7. Cross-check results: which questions were re-checked and what changed, or "The Re-check list is empty, so nothing was cross-checked."
8. Notes: conflicting data, external tools used and why, and the line "This is an evaluation aid, not investment advice."

Heading format:
- The doc title is not a heading.
- Level-1 headings start with "■ ", level-2 headings with "▸ " and level-3 headings with "• ".
- If the doc tool supports text colour, make level 1 blue, level 2 green and level 3 purple.

Then reply in chat with the doc link and at most 3 lines: the issuer, and anything alarming you found.

## Writing rules

- Use plain, simple language and short sentences.
- Give numbers with units and dates, and say which period each number is from.
- Prefer the most recent data.
