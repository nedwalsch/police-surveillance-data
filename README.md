# Police surveillance data

18 tables on police plate readers and other surveillance in the United States. They're CSV files, so they open in any spreadsheet.

These are the tables behind the reporting on [Max Intel](https://maxintel.org). We build them from public records, court filings, news reports and released police logs.
Each one has a page that explains how it was made and what it leaves out.

Copied from the site on December 30, 2026. The pages may be newer than the files here.

The tables use three different licenses, because some of them include other people's data. The folder tells you which one applies.

## CC BY 4.0

These are in `cc-by/`. Reuse them for anything. Credit Max Intel and link to the page. [Read the license](https://creativecommons.org/licenses/by/4.0/).

| File | Rows | What's in it | More |
|---|---|---|---|
| [alpr-misuse-documented-cases.csv](cc-by/alpr-misuse-documented-cases.csv) | 293 | Police misuse of plate readers: charges, discipline, lawsuits and audits | [Page](https://maxintel.org/alpr-misuse-documented-cases.html) |
| [alpr-wrong-stops-dataset-2026.csv](cc-by/alpr-wrong-stops-dataset-2026.csv) | 28 | People stopped after a plate reader mistake. The people aren't named | [Page](https://maxintel.org/alpr-wrong-stops-dataset-2026.html) |
| [flock-vendor-switches-2026.csv](cc-by/flock-vendor-switches-2026.csv) | 23 | Places that replaced Flock with another company | [Page](https://maxintel.org/flock-vendor-switches-2026.html) |
| [alpr-bills-2027.csv](cc-by/alpr-bills-2027.csv) | 59 | State plate reader bills for the 2027 sessions | [Page](https://maxintel.org/alpr-bills-2027-tracker.html) |
| [alpr-bills-2025-2026-outcomes.csv](cc-by/alpr-bills-2025-2026-outcomes.csv) | 133 | State plate reader bills from 2025 and 2026, and what happened to them | [Page](https://maxintel.org/alpr-bills-passed-failed-2025-2026.html) |
| [alpr-model-policies-compared-2026.csv](cc-by/alpr-model-policies-compared-2026.csv) | 9 | Model plate reader policies, side by side | [Page](https://maxintel.org/alpr-model-policies-compared-2026.html) |
| [alpr-public-reports-2026.csv](cc-by/alpr-public-reports-2026.csv) | 29 | Plate reader reports that agencies publish | [Page](https://maxintel.org/police-transparency-portals-alpr-reports-2026.html) |
| [police-surveillance-oversight-laws-2026.csv](cc-by/police-surveillance-oversight-laws-2026.csv) | 28 | Local laws on police surveillance | [Page](https://maxintel.org/police-surveillance-oversight-laws-2026.html) |
| [police-radio-encryption-2026.csv](cc-by/police-radio-encryption-2026.csv) | 54 | Which police agencies encrypt their radios, and since when | [Page](https://maxintel.org/police-radio-encryption-tracker-2026.html) |
| [robotaxi-footage-police-cases.csv](cc-by/robotaxi-footage-police-cases.csv) | 15 | Police cases that involved robotaxi video | [Page](https://maxintel.org/robotaxi-cameras-police-footage-2026.html) |
| [police-surveillance-patents-2026.csv](cc-by/police-surveillance-patents-2026.csv) | 490 | Patents from police technology companies | [Page](https://maxintel.org/police-surveillance-patents-2026.html) |

## CC BY-SA 4.0

These are in `cc-by-sa/`. Reuse them for anything, but if you change a table and share it, use this license too. Credit Max Intel and [Eyes On Flock](https://eyesonflock.com/). [Read the license](https://creativecommons.org/licenses/by-sa/4.0/).

| File | Rows | What's in it | More |
|---|---|---|---|
| [does-my-town-use-flock-2026.csv](cc-by-sa/does-my-town-use-flock-2026.csv) | 9,142 | Towns and counties, and what public records say about Flock there. Includes Eyes On Flock data | [Page](https://maxintel.org/does-my-town-use-flock-2026.html) |
| [flock-transparency-portals-2026.csv](cc-by-sa/flock-transparency-portals-2026.csv) | 1,705 | Flock transparency portals. Includes Eyes On Flock data | [Page](https://maxintel.org/police-transparency-portals-alpr-reports-2026.html) |

## ODbL 1.0

These are in `odbl/`. Reuse them for anything, but if you change a table and share it, use this license too. Credit Max Intel and the source named beside the table. [Read the license](https://opendatacommons.org/licenses/odbl/1-0/).

| File | Rows | What's in it | More |
|---|---|---|---|
| [alpr-cameras-by-state-2026.csv](odbl/alpr-cameras-by-state-2026.csv) | 51 | Plate readers mapped in each state. Data © OpenStreetMap contributors | [Page](https://maxintel.org/alpr-cameras-by-state-2026.html) |
| [alpr-audit-findings-2026.csv](odbl/alpr-audit-findings-2026.csv) | 804 | Numbers from audits and released logs, each with a source | [Page](https://maxintel.org/alpr-audit-logs-dataset-2026.html) |
| [alpr-audit-logs-released-agencies-2026.csv](odbl/alpr-audit-logs-released-agencies-2026.csv) | 151 | Agencies whose Flock logs have been released. Includes Have I Been Flocked data | [Page](https://maxintel.org/alpr-audit-logs-dataset-2026.html) |
| [alpr-audit-searching-agencies-2026.csv](odbl/alpr-audit-searching-agencies-2026.csv) | 6,688 | Agencies that show up in released logs, and how many searches they ran. Includes Have I Been Flocked data | [Page](https://maxintel.org/alpr-audit-logs-dataset-2026.html) |
| [alpr-audit-flagged-reasons-2026.csv](odbl/alpr-audit-flagged-reasons-2026.csv) | 630 | Agencies whose searches named immigration, and out-of-state agencies that searched California data. Includes Have I Been Flocked data | [Page](https://maxintel.org/alpr-audit-logs-dataset-2026.html) |

## Before you use them

- A blank cell means we don't know. It doesn't mean no.
- Being in a released log only shows that an agency searched. It doesn't show that anyone did something wrong.
- A place that isn't listed may still use the technology.
- An accusation isn't a finding. Check the outcome column and the source before you repeat a case.

## Fix something

Open an issue with the row and a link that shows the right answer. Or email nedwalsch@gmail.com.

Need to clean a police search log before you share it? See [ALPR Log Cleaner](https://github.com/nedwalsch/alpr-log-cleaner).

## How to credit it

> Max Intel, Police surveillance data, https://github.com/nedwalsch/police-surveillance-data

Max Intel has no connection to Flock Safety or any police agency.
