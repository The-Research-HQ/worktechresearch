# OKR template

From Work Tech Research: https://worktechresearch.com/okr/template/
Last updated 2026-12-24. Open the page for the newest version, the sources and the free file.

Download the template (.xlsx)

The file has a blank sheet with 12 rows, a filled example and a page of instructions. There are no macros. For Google Sheets, upload it to Google Drive and [double-click the file](https://support.google.com/docs/answer/6055139?hl=en). If OKRs are new to you, read [what OKRs are](https://worktechresearch.com/okr/what-are-okrs/) first.

## What is in the template

You fill in the white cells. The blue-grey cells calculate themselves.

| Column | Who fills it in | What it is for |
|---|---|---|
| Objective, Key result | You | Repeat the objective on each of its rows, spelled the same way |
| Owner | You | One name for each key result |
| Type | You | Committed or Stretch, chosen before the quarter starts |
| Start, Target | You | Without both there is no score |
| Weeks 1 to 13 | You, once a week | The newest value goes into the column for that week |
| Confidence | You | On track, At risk or Off track |
| Where the number comes from | You | The report or query, so that a colleague gets the same value |
| Current | The sheet | The latest week you filled in |
| Score, Objective score | The sheet | Share of the distance covered, and the average for the objective |
| Check | The sheet | Names what needs attention |

Check is the column to read first. It reports a missing owner, start or target, a value that is worse than at the start, a value that has stayed the same for three weeks and a target that equals the start. The last one is a number you want to hold, which makes it a KPI. Our guide to [OKRs and KPIs](https://worktechresearch.com/okr/okr-vs-kpi/) explains what to do with it.

## A filled example in week five

The objective is that new customers finish setup in their first week. The numbers are invented.

| Key result | Start | Target | Week 1 to week 5 | Score | Confidence |
|---|---|---|---|---|---|
| Raise week-one setup completion | 42% | 70% | 42, 44, 47, 50, 52 | 0.36 | On track |
| Cut the median days to the first report | 9 | 3 | 9, 7, 6, 6, 6 | 0.50 | At risk |
| Cut support tickets for each new account | 4.0 | 2.0 | 4.0, 4.1, 3.9, 3.7, 3.6 | 0.20 | At risk |

A sheet that stores only the current value would show the first report as the best of the three. The weekly values show that it gained everything by week 3 and nothing since. Setup completion has the lower score, but at the pace so far it would end week 13 at 72%, just above its target. Support tickets would end at 2.8, short of a target of 2.0. Two of the three need a decision now, and the average of 0.35 says nothing about that.

## Copy a small version without the file

Click cell A1 of an empty sheet and paste this. The columns are separated by tabs, so each value should land in its own cell.

```
Objective	Key result	Owner	Start	Target	Current	Score
New customers finish setup in week one	Raise setup completion (%)	Name	42	70	52	=IF(OR(D2="",E2="",D2=E2),"",MAX(0,MIN(1,(F2-D2)/(E2-D2))))
New customers finish setup in week one	Cut median days to first report	Name	9	3	6	=IF(OR(D3="",E3="",D3=E3),"",MAX(0,MIN(1,(F3-D3)/(E3-D3))))
```

The scores should read 0.36 and 0.50. If they do, copy the formula down. If your spreadsheet uses a semicolon between arguments, as in many European settings, replace the commas in the formula.

## How to write the objective

An objective says what should be different at the end of the quarter, in words a colleague from another team understands. Google's OKR playbook has a quick test: ["If your Objective doesn't fit on one line, it probably isn't crisp enough."](https://www.whatmatters.com/resources/google-okr-playbook)

- Describe a change. "Run customer support" is a job. "Customers get an answer before they chase us" is a change.
- Leave the number out. It belongs in the key results.
- Keep it to this quarter. A goal that could stay on the list every quarter is business as usual.

Two objectives are plenty for a first quarter. [Google](https://rework.withgoogle.com/en/guides/set-goals-with-okrs) says three to five, [Atlassian](https://www.atlassian.com/wac/team-playbook/plays/okrs) one to three.

## How to write key results that fit the sheet

The columns do half of the work. If you can't fill one in, the key result is not ready.

| Column you can't fill | Weak version | Better version |
|---|---|---|
| Target | Improve onboarding | Raise week-one setup completion from 42% to 70% |
| Start | Reach 70% setup completion | From 42% to 70%. Measure first if nobody knows the start |
| Week 1 to 13 | Launch a new email series | Cut the median days to the first report from 9 to 3 |
| Owner | Raise company revenue by 20% | Raise trial sign-ups that become customers from 8% to 11% |
| Where the number comes from | Make customers happier | Raise the setup survey score from 3.9 to 4.3 out of 5 |

The email series fails because it has only two values, launched or not. Google's guide gives a fast way to spot such rows: words like ["consult," "help," "analyze," "participate"](https://rework.withgoogle.com/en/guides/set-goals-with-okrs) describe activities. Revenue fails for a small team because no single owner can move it.

Aim for three key results for each objective. Let one of them protect quality, so that the others can't be met by cutting corners. Our [OKR examples](https://worktechresearch.com/okr/examples/) have measures with a start and a target for seven teams.

## How to score at the end of the quarter

The sheet scores the distance covered between start and target. What a score means depends on the type you chose at the start. Our guide to [OKR scoring](https://worktechresearch.com/okr/scoring/) grades one quarter on three scales.

| Type | Good result | If it falls short |
|---|---|---|
| Committed | [1.0](https://www.whatmatters.com/resources/google-okr-playbook) | Explain the miss |
| Stretch | About [0.7 on average, with a wide spread](https://www.whatmatters.com/resources/google-okr-playbook) | Ask what you learned and whether to go on |

Not everyone likes the second row. Tability, which sells an OKR tool, tells teams to [set a target they intend to hit and treat 100% as success](https://www.tability.io/okrs/how-to-score-your-okrs). Both rules work. Mixing them without a label does not, because one reader then sees 0.7 as a miss and the next as a success.

## How to run the weekly check-in

1. Each owner types the newest value into this week's column before the meeting.
2. Each owner sets the confidence. [Perdoo](https://perdoo.com/blog/okr-confidence-levels) puts the difference well: "Progress tells you where you are. Confidence tells you where you'll end up."
3. In the meeting, talk only about rows with a message under Check and rows that are not on track.
4. Write the next step into Notes. If nothing would change, say so and lower the confidence.

Do not let a row stay yellow out of politeness. Tability advises against marking a goal at risk for [three weeks in a row](https://guides.tability.io/docs/tutorials/track-progress-with-check-ins/check-ins-best-practices). At the third check-in, change the plan or call it off track.

## How 12 other templates compare

We read the template pages of 12 publishers and noted the fields they name.

No page describes a file with both a starting value and a calculated score. Asana comes closest. It explains the same formula with a worked sample, but tells you to copy the fields into your own document.

| Publisher | Format | Fields named, besides objective and key result | To get it |
|---|---|---|---|
| [Aha!](https://www.aha.io/roadmapping/guide/templates/okr) | Excel, Word, PowerPoint | Owner, score, confidence, weight | Direct link |
| [Airtable](https://airtable.com/articles/product/okr-templates) | Airtable base | Owner, progress %, confidence, due date | Opens in Airtable |
| [Asana](https://asana.com/templates/okr-objectives-key-results) | Field list, Asana project | Owner, start, target, source, current value, status | Copy the fields or use Asana |
| [Atlassian](https://www.atlassian.com/software/confluence/templates/okrs) | Confluence page | Owner, status | The button leads to a Confluence signup |
| [ClickUp](https://clickup.com/blog/okr-templates/) | ClickUp lists and boards | Owner, status, grade from 0.0 to 1.0 in one template | ClickUp account |
| [HubSpot](https://www.hubspot.com/resources/templates/okr) | Excel, Google Sheets, PDF | Progress | Contact form |
| [Plaky](https://plaky.com/learn/work-tools-and-templates/okr-templates) | Excel, Google Sheets, Word, slides, PDF | Assignee, progress %, status, weighted score | Direct link |
| [ProjectManager](https://www.projectmanager.com/blog/okr-template-google-sheets) | Google Sheets | Owner, % complete, priority, dates, cost | Direct link |
| [Sheetgo](https://www.sheetgo.com/?p=9372) | Google Sheets | Owner, metric, start, target, current value | Log in to Sheetgo |
| [Smartsheet](https://www.smartsheet.com/content/okr-templates) | Excel, Google Sheets, Word, slides, PDF | Owner, target and actual, score %, weight | Direct link |
| [Weekdone](https://weekdone.com/resources/templates) | Spreadsheet, document | None on the page | Not stated |
| [What Matters](https://www.whatmatters.com/resources/okr-templates) | Google Docs, Sheets, Slides | None on the page | Direct link |

Take Smartsheet or Plaky if you want a document or slides, and What Matters if you want prompts for the talks around the goals. Sheetgo suits several departments that each keep their own sheet, because it links them to one company file.

## When a sheet stops being enough

A sheet works while one person can check that every row is filled in. It gets hard once several teams depend on each other's key results, or when the weekly values take longer to collect than to discuss. Software can then pull numbers from other systems and remind the owners. The [OKR software directory](https://worktechresearch.com/directory/okr/) lists 14 tools, and our ranking shows [what OKR software costs for 50 people](https://worktechresearch.com/okr/#cost). Perdoo is free for up to 5 users and Weekdone for up to 3.
