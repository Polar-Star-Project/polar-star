# Weekly to-do, 2026-12-01

36 items. Nothing here changes the page by itself.

## Refresh steps that failed (3)

- `flights`: failed — 26-11-13/aa: got 1,195,376,640 of 2,000,000,000 bytes. Run again to resume. / paused (time is up for this run): 15 day(s) left to read (2026-11-14 to 2026-11-29); the next run carries on. / Flights not read for 2026-11-11, 2026-11-12, 2026-11-13; the refresh marks this step failed so the gap is seen
- `oflc`: failed — t out as private people / plain download refused (https://www.dol.gov/media/H-2B_Disclosure_Data_FY2026_Q4.xlsx returned 403); retrying in a browser / H-2B FY2026 4: 20,741 applications, 266,330 workers certified, 9,719 employers named, 513 left out as private people / oflc: 5 files read, 1 not read
- `tests`: failed — lda.gov: no LDA_API_KEY (15 requests a minute) /   ACME BRAVO INC: 1 reports, ICE 1, IMM 1 /   ACME ALPHA INC: 1 reports, ICE 1, IMM 1 / 8 of 8 contractors lobbied / ORGANIZATIONS WITHOUT A DESCRIPTION in social_orgs_desc.csv: Org A; Org B / 446 tests passed, 1 failed

## Disputes whose docket has filings the weekly step could not read yet (no docket text on CourtListener; they are retried each week) (5)

- `ca-2025-07-medicaid`: status on file 2026-03-27, docket's newest filing 2026-11-25 — [docket](https://www.courtlistener.com/docket/70687026/state-of-california-v-us-department-of-health-and-human-services/)<br>newest entry 2026-11-25: REPLY (re 202 MOTION to Clarify Preliminary Injunction and for Case Schedule ) filed byRobert F. Kennedy, Jr, Kristi Noem, U.S. Department of Health and Human Services, U.S. Department of Homeland Security. (Dibblee, Christian) (Filed on 11 ([document](https://storage.courtlistener.com/recap/gov.uscourts.cand.452203/gov.uscourts.cand.452203.206.0.pdf))
- `ct-2026-04`: status on file 2026-04-13, docket's newest filing 2026-11-20 — [docket](https://www.courtlistener.com/docket/73183416/united-states-v-state-of-connecticut/)<br>newest entry 2026-11-20: MAIL SENT: 100 Order Returning Submission, mailed to Andrew Hamilton Pritchard at 9 Sylvster Court, Norwalk, CT 06855 via U.S. postal service. (jp)
- `ut-2026-06`: status on file 2026-06-08, docket's newest filing 2026-10-19 — [docket](https://www.courtlistener.com/docket/73456083/salt-lake-city-corporation-v-mullin/)<br>newest entry 2026-10-19:  ([document](https://storage.courtlistener.com/recap/gov.uscourts.utd.164877/gov.uscourts.utd.164877.31.0_1.pdf))
- `de-2025-04-hsi`: status on file 2026-04-13, docket's newest filing 2026-08-10 — [docket](https://www.courtlistener.com/docket/70988035/in-re-united-states-of-america/)<br>newest entry 2026-08-10: 
- `nj-2025-08-voca`: status on file 2026-10-08, docket's newest filing 2026-10-26 — [docket](https://www.courtlistener.com/docket/71135488/state-of-new-jersey-v-united-states-department-of-justice/)

## Docket filings not read yet that look routine (lawyers joining or leaving, transcripts) (1)

- `wi-2025-04-dugan`: status on file 2026-07-09, docket's newest filing 2026-07-24 — [docket](https://www.courtlistener.com/docket/70255703/united-states-v-dugan/)<br>newest entry 2026-07-24: TRANSCRIPT of Sentencing Hearing as to Hannah C Dugan held on July 8, 2026, before Judge Lynn Adelman. Court Reporter/Transcriber Jennifer Stake, Contact at 414-290-2640. Transcripts may be purchased using the Transcript Order Form found on

## Dispute source links that did not load (2)

- https://www.mass.gov/executive-orders/no-650-protecting-access-to-essential-services-and-keeping-massachusetts-communities-safe (failed 2026-12-01)
- https://www.newarknj.gov/m/newsflash/Archive/Item/107?arcId=157 (failed 2026-12-01)

## Help lines checked by hand that need checking again (1)

- `hn`: hides in 5 days — check again on https://sreci.gob.hn/ and update the date in hotlines_manual.csv

## Help lines hidden this week (not confirmed, no check by hand) (4)

- `consular`: no source page could be reached
- `ffi_out`: not found on any source page
- `gt`: no source page could be reached
- `sv`: no source page could be reached

## Organizations hidden on the Organizations tab (fix the row in family_orgs.csv, or remove it) (8)

- Interfaith Immigration Coalition: fetch failed: website unreachable
- DHS Office of Inspector General Hotline: fetch failed: website unreachable
- Immigrant Defenders Law Center (ImmDef): fetch failed: phone page unreachable
- Americans for Immigrant Justice: fetch failed: website unreachable
- Advocates for Immigrants in Detention Northwest (AIDNW): fetch failed: website unreachable
- Interfaith Welcome Coalition: fetch failed: website unreachable
- FSU College of Law Farmworker and Immigration Rights Clinic: fetch failed: website unreachable
- Pima Monthly Meeting Migration Action Committee (Bond Fund for Immigrants): fetch failed: website unreachable

## Sources older than they should be (6)

- Contract type, guaranteed beds and inspection rating per facility (2026-07-20, 127 days; nothing newer posted, checked 2026-11-24)
- Population, solitary confinement and contract terms per facility (ICE detention statistics workbooks) (2026-07-20, 127 days; nothing newer posted, checked 2026-11-24)
- Removals, returns and expulsions by fiscal year (yearbook table 39) (2023-09-30, 1151 days; nothing newer posted, checked 2026-11-24)
- Alternatives to detention, book-ins, removals, length of stay, bond, segregation reasons, parents of US citizens and TPS countries (ICE detention statistics) (2026-07-20, 127 days; nothing newer posted, checked 2026-11-24)
- ICE detainers sent to jails and prisons (ICE records released to the Deportation Data Project) (2026-09-04, 81 days)
- Removals from detention by destination country (ICE detention records) (2026-07-31, 116 days; nothing newer posted, checked 2026-11-24)

## Court dockets not found yet (they are retried each week) (6)

- `il-2026-08-aamva`: vaed 1:26-mc-00019 not found on CourtListener yet
- `md-2026-03-lyons`: mdd 1:26-cv-01024 not found on CourtListener yet
- `or-2025-10-subp`: ord 3:25-cv-01784 not found on CourtListener yet
- `mi-2026-04-washtenaw`: mied 4:26-cv-11166 not found on CourtListener yet
- `nm-2026-05`: nmd 1:26-cv-01471 not found on CourtListener yet
- `fl-2026-01-miccosukee`: flsd 1:25-cv-22896 not found on CourtListener yet
