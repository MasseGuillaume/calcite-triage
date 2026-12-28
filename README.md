# Apache Calcite issue triage

Which open [Apache Calcite](https://calcite.apache.org) JIRA issues are already fixed, by which pull request, and roughly how much work is left on the others.

**Report: https://masseguillaume.github.io/calcite-triage/**

Unofficial, and not affiliated with the Apache Software Foundation. The answers were produced by AI agents and have not been reviewed by a person, so check the evidence before you close or start work on an issue. [How to read the report](#how-to-read-the-report) explains how each answer was checked.

JIRA data, pull requests and the mailing list archive are from 28 December 2026. Issues were checked against Calcite's main branch at [`6ffa08497`](https://github.com/apache/calcite/commit/6ffa08497) (26 December 2026). Issues and pull requests that changed on 28 December were updated from their discussion, without running queries again. Nothing here updates automatically.

## How to read the report

- **Status** is where the work on an issue stands. Each issue has exactly one status, and the links under it are the pull requests, commits or tickets it comes from.

  | Status | Meaning |
  |---|---|
  | No PR | no pull request found |
  | In review | open PR, active, with only minor comments left |
  | Needs work | open PR, but reviewers asked for real changes, or it fails its tests |
  | Stalled | open PR, inactive since before 2026 |
  | Rejected | reviewers did not want the change or the approach |
  | PR closed | the PR was closed without being merged |
  | Ready to merge | open PR, approved or only waiting for a merge |
  | Partly merged | something was merged, but part of the issue is left |
  | Merged | the fix is in |
  | Reverted | the fix was merged, then taken out again |
  | Untraced | it seems to work now, but the change that fixed it wasn't found |
  | Duplicate | another issue covers it |
  | Not needed | it no longer applies, could not be reproduced, or was resolved without a fix |

  The usual path is as follows. An issue can become *Duplicate*, *Not needed* or *Untraced* from any point.

  ```mermaid
  stateDiagram-v2
    [*] --> NoPR
    NoPR: No PR
    InReview: In review
    NeedsWork: Needs work
    PRClosed: PR closed
    Ready: Ready to merge
    Partly: Partly merged
    NoPR --> InReview
    InReview --> NeedsWork
    NeedsWork --> InReview
    InReview --> Stalled
    NeedsWork --> Stalled
    Stalled --> InReview
    InReview --> Rejected
    Stalled --> PRClosed
    Rejected --> PRClosed
    PRClosed --> InReview: new PR
    InReview --> Ready
    Ready --> Merged
    Ready --> Partly
    Partly --> InReview: next PR
    Merged --> Reverted
    Reverted --> InReview: new PR
  ```
- **JIRA state** is the issue's status in JIRA. *Unresolved*, the default, shows everything except Resolved.
- **Add columns** adds or hides columns. *Add all columns* shows every one, and *Default columns* goes back. When they don't fit, the table scrolls sideways. Each added column can be sorted, and most can be filtered. Number columns are filtered by dragging across a histogram, or by typing a minimum, a maximum or both. Its bars cover wider ranges as the numbers grow, and count the issues that pass the other filters. Date columns are filtered by a period such as *Last 30 days* or *Over 1 year ago*, by year, or by exact dates. Periods are counted back from the date of the data, not from today. The filters and this menu have a search box. A list filter can have several checked, and shows the issues with any of them. The page address remembers the choice, so a link shares it.
  - **JIRA**: *Reporter* opened the issue. *JIRA contributors* are its reporter, assignee and everyone who commented. *Last comment* and *Comments* leave out bots. JIRA's own “updated” date isn't used, because bulk edits changed it on many issues.
  - **GitHub**: these columns cover the pull requests linked under the status, whether open, merged or closed, and are empty when there is none. Names are GitHub logins, so one person can have a different name in the JIRA columns. *PR contributors* are the author, assignees, reviewers and everyone who commented, without bots. *PR last activity* is the last comment, review, commit or merge. *PR lines changed* is lines added plus lines removed.
- **Level of effort** is a rough estimate of the work left for a developer who knows Calcite, including tests and review. XS: under half a day. S: half a day to 2 days. M: 3–5 days. L: 1–3 weeks. XL: over 3 weeks, or needs design agreement first.
- **Confidence** is about the answer, not the effort. The report is sorted by answer, and within each answer high confidence comes first, then medium, then low. Check anything below high before closing an issue. Retest every “likely fixed” one.
- **Reason**: when an issue is fixed, *likely* fixed or *partly* fixed, the line under the answer says why. The Reason column shows it for every issue.
- **Basis** (only in the CSV) says what the answer mainly rests on: a commit, the code, a test, running a query on main, the ticket or PR discussion, or only the text of the ticket. 182 “not fixed” answers rest on ticket text alone, so some of those may already be fixed.
- **PR status** (only in the CSV) describes the most relevant pull request, whatever the answer about the issue. For issues with a usable PR, effort is what is left to get it merged.
- **Discussed on dev mailing list** says *Yes* when a thread names the issue or links to a pull request for it. *Yes* opens the first such message in the newest thread, and the numbers after it open older threads. They cover 19,990 messages from people since May 2014. Automated mail is left out, and so are discussions that never give an issue or PR number. The links were matched by a script and added after the answers were written, so the answers do not take them into account.
- AI agents read the full JIRA tickets and the full discussion on the 707 related pull requests. They looked at the pull requests’ code only where it could change an answer.
- A person has not reviewed these answers. In spot checks, 30 of 30 sampled fixes matched the commit given for them, but a second round of checking still changed 54 answers, so expect some mistakes.
- The 47 issues that were both “likely fixed” and *Untraced* were checked again, most of them by running the example from the ticket on older releases and on main. 24 turned out to be fixed, 5 partly fixed and 7 not fixed, 6 could not be reproduced or no longer apply, and 5 are still only “likely fixed”. The 66 *Untraced* issues that were already marked “fixed” were not checked again.
- Adapters that need a live server, such as Druid, MongoDB and Elasticsearch, were mostly checked by reading code.

## Contents

| Path | Contents |
|---|---|
| `docs/index.html` | the report, published as the website |
| `docs/triage.csv` | the same answers as a spreadsheet: one row for each of the 2,570 issues that are not closed |
| `data/index.tsv` | one line for each of the 8,102 Calcite issues, open and closed |
| `data/issues/` | the full JIRA record of each issue, with comments, links and worklogs (attachments are listed, not included) |
| `data/prs/` | description, comments, reviews and status of the 707 pull requests related to issues that were unresolved when first fetched |
| `data/diffs/` | the code changes of those pull requests |
| `data/mailing-list.tsv` | which [dev mailing list](https://lists.apache.org/list.html?dev@calcite.apache.org) threads name which issue, open or closed, with links (message text and addresses are not included) |

## Source and license

The issues come from the [Apache JIRA](https://issues.apache.org/jira/projects/CALCITE), and the pull requests from [apache/calcite](https://github.com/apache/calcite), [apache/calcite-avatica](https://github.com/apache/calcite-avatica) and [apache/calcite-avatica-go](https://github.com/apache/calcite-avatica-go). Calcite's code is under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Tickets and comments belong to their authors.

Apache Calcite, Calcite and Apache are trademarks of the Apache Software Foundation.
