# Who actually sponsors

Measured notes from the US Department of Labor's own H-1B wage record:
**569,555 certified filings in fiscal year 2025**, plus the whole of
fiscal 2024 for comparison and the latest published quarter -
1,240,709 filings read in total.

**Read it:** <https://alexenabled.github.io/who-actually-sponsors/>

The short version: every "top H-1B sponsors" list ranks companies by filing volume, and
**only 49.4% of certified filings are an actual hire** - 33.4% new
employment plus 16.0% arriving from another sponsor. The remaining
50.6% renew or amend the terms of someone already in post, and nobody could have
applied for them. Separately, **36.9% of filings offer exactly the legal minimum**
for the role: the prevailing wage and the offered wage are the same number.

| The filing is for | Filings | Share |
|:---|---:|---:|
| New employment | 190,362 | 33.4% |
| Continued employment (a renewal) | 147,513 | 25.9% |
| Amended petition | 95,604 | 16.8% |
| Change of employer (a transfer in) | 91,189 | 16.0% |
| None of those boxes filled in | 44,887 | 7.9% |

Also in here:

- **The wage level moves pay 2.0x** - median $82,000 at level I against
  $165,400 at level IV, across the same occupations - and the level is picked by the
  employer on the form, so two filings with the same job title are often not the same job.
- **The biggest sponsors and the best payers are almost disjoint sets.** Ranked by volume
  the list is IT services firms; ranked by what they pay above the government's own floor
  it is different companies entirely.
- Why a salary figure alone tells a candidate nothing, and which single ratio does.
- Why counting only the "new employment" box is the mirror-image mistake to counting
  every filing, and what the honest number is.

## Method, in one paragraph

Nine quarterly workbooks from
<https://www.dol.gov/agencies/eta/foreign-labor-certification/performance> (free, no
registration, about 820 MB). Stream roughly 5 GB of worksheet XML with the Python standard
library - no pandas, no Excel. H-1B only, certified filings only, four consecutive quarters
for any annual figure because the programme is seasonal around the March cap lottery. Wages
normalised to an annual amount before anything is compared, since the source mixes hourly,
weekly, bi-weekly, monthly and annual rates in one column; the figure used is the bottom of
the stated range, which is what the employer is legally bound to pay. Employers grouped by
filed name with company-form suffixes removed, subsidiaries deliberately not merged. The
source's personal columns - every employer contact and attorney name, phone and work email -
are never read into the pipeline.

## What it cannot tell you

Whether you will be sponsored. Whether anyone was hired: certification means a form was
checked, and denials are a fraction of one percent. Whether a role was open to outside
applicants. Total compensation - the wage is a binding floor with no bonus, equity or
overtime.

## The paid version

The 80 occupations that file most with every employer under each, wage quartiles by
occupation, level, state and the 50 largest metros, every large sponsor ranked by what it
pays above the floor, the 60 biggest entry-level filers, new-vs-renewal for the 80 largest
sponsors, fiscal 2024 against 2025 for who grew and who pulled back, a job-title index, and
the eight scripts that produced all of it: <https://appenable.gumroad.com/l/who-actually-sponsors>

The method and every figure on the article page are free either way.
