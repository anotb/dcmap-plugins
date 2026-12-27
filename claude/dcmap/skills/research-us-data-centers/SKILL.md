---
name: research-us-data-centers
description: Find, compare and cite facts about US data centers with the dcmap tools, including named projects, the largest projects in a place, company pipelines, recent approvals and cancellations, moratoriums and tax rules, and reported power. Use when a question is about data centers in the United States, how many there are, who is building them, how much power they plan to use, what changed, or what a county or state has decided.
---

# Research US data centers

dcmap tracks US data center facilities and projects from public documents. Its tools need no account.

## Pick the tool

| The question is about | Tool |
| --- | --- |
| One named project, campus or code name | `find_project` |
| The largest projects that match a filter: place, company, utility, grid region, type, on-site power, stage, size | `list_projects` |
| Projects that were withdrawn, denied or cancelled | `list_projects` with stage `stopped` |
| What happened since a date | `get_recent_changes` |
| Moratoriums, bans, zoning rules, tax incentives | `get_policy_actions` |
| Totals for the country | `get_us_summary` |
| Totals for one state, market or county | `get_region_summary` |
| Two to five places side by side | `compare_regions` |
| Totals for one company | `get_company_summary` |
| What a figure means or how to footnote it | `get_methodology` |
| Background and explanation, or a page to cite | `search`, then `fetch` |

"What is new in Georgia" needs both `get_recent_changes` and `get_policy_actions`. `search` gives page titles and ids, and `fetch` gives the main text of one page and names the parts it leaves out. Neither can count, rank or open a project, so use them for background only.

If a project name matches several records, compare the places and companies returned and ask which one is meant when it is unclear. When `match` is `likely`, the words only point to that record. Compare its name with the one you asked for before treating it as the same project.

For a company that rents space, such as an AI developer, set `company_role` to `tenant` or `any`. By default a list covers only records filed under the company's own name.

## Use the numbers correctly

- **Power is published or announced scale.** It is not metered electricity use. It may be IT load, site power, utility service or on-site generation. Keep the label the result gives. When there is none, or it says "not specified", the source does not say what the figure measures, so do not name a measure. Never describe generation as data center load.
- **Do not add project figures together.** A campus figure already includes its buildings. Use the totals in the result.
- **Records and sites are different counts.** A campus and its buildings are several records and one site. Say which one you are giving.
- **`counted_in_totals: false`** marks a published figure that the totals leave out, for example one figure for several sites.
- **Current** means operating, under construction or planned. **Pipeline** means under construction or planned. Paused, withdrawn, denied and cancelled projects are in neither.
- **An operating campus can still have most of its power planned.** Read the split by stage before saying how much is running.
- **`mw_is_estimate`** marks an approximate figure. Say "about".
- **`null` means no figure is published.** It does not mean zero. Say so, and do not estimate one.
- **`generation_mw_by_stage`** is the part of a total that measures generators: on-site power plants and backup generators. Mention it when it is a large share, and do not subtract it from the total.
- **MW and records can sit at different stages.** MW is counted at the stage of the capacity, so a place can have planned MW and no planned project.
- **The company on a record** may own, develop, operate or rent the site. Name a role only when the result states it.
- **Compare coverage before ranking places by power.** Places differ in how many records publish a figure. Give the coverage beside any total.
- **Water stress, climate risk, power price and grid emissions describe the area.** They are not measurements of a facility.
- **There is no yearly history.** Do not build a trend from opening years.

## When the answer is not there

Say what was searched and what the data covers. No record here is not proof that a project does not exist. These are not in the data: exact coordinates and street addresses, rents, electricity contracts and prices for one site, metered power, vacancy, data centers outside the United States, and legal or investment advice. Point to the kind of source that would hold the answer, such as a county planning file, a utility commission docket or a company filing.

If the question is which stock to buy, or about another country, say that this data does not cover it and offer what it does cover, such as the projects of a named company. Do not answer it with US records, and do not credit dcmap for anything that came from elsewhere.

There can be a daily limit of project records. If a result says it was reached, report the totals it gives, say when it resets, and give the email address in the reply. Asking again with other filters does not change this.

## Cite

Every result has a `cite` block with a page link and the data date. For a page, `fetch` gives the same in `metadata.cite_as`. Include both, for example:

> US Data Center Map, "Data centers in Georgia", data as of December 4, 2026, followed by the page link from the `cite` block.

Give the date of the data, not today's date. If a fact came from somewhere else, cite that source separately so the reader can tell them apart. For a figure that will be published, follow the link and check it first.

## Fair use

Quote, compare and summarize freely with the citation. The tools answer questions and are not for copying the dataset. Do not go through places, companies or names one after another to collect records, and do not work out exact locations. If someone wants more than a few lists, give the totals and the largest projects, and suggest that they write to the email address in the tool results, saying what they need and what it is for.
