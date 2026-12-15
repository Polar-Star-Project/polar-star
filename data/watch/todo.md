# Weekly to-do, 2026-12-15

47 items. Nothing here changes the page by itself.

## Refresh steps that failed (2)

- `flights`: failed — 26-11-19/aa: got 1,646,264,320 of 2,000,000,000 bytes. Run again to resume. / paused (time is up for this run): 24 day(s) left to read (2026-11-20 to 2026-12-13); the next run carries on. / Flights not read for 2026-11-17, 2026-11-18, 2026-11-19; the refresh marks this step failed so the gap is seen
- `oflc`: failed —     return await func() /            ^^^^^^^^^^^^ / playwright._impl._errors.TimeoutError: Page.goto: Timeout 30000ms exceeded. / Call log: /   - navigating to "https://www.dol.gov/agencies/eta/foreign-labor/performance", waiting until "domcontentloaded"

## Disputes whose docket has filings the weekly step could not read yet (no docket text on CourtListener; they are retried each week) (4)

- `ca-2025-07-medicaid`: status on file 2026-03-27, docket's newest filing 2026-12-11 — [docket](https://www.courtlistener.com/docket/70687026/state-of-california-v-us-department-of-health-and-human-services/)<br>newest entry 2026-12-11: 
- `ut-2026-06`: status on file 2026-06-08, docket's newest filing 2026-10-19 — [docket](https://www.courtlistener.com/docket/73456083/salt-lake-city-corporation-v-mullin/)<br>newest entry 2026-10-19:  ([document](https://storage.courtlistener.com/recap/gov.uscourts.utd.164877/gov.uscourts.utd.164877.31.0_1.pdf))
- `de-2025-04-hsi`: status on file 2026-04-13, docket's newest filing 2026-08-10 — [docket](https://www.courtlistener.com/docket/70988035/in-re-united-states-of-america/)<br>newest entry 2026-08-10: 
- `nj-2025-08-voca`: status on file 2026-10-08, docket's newest filing 2026-10-26 — [docket](https://www.courtlistener.com/docket/71135488/state-of-new-jersey-v-united-states-department-of-justice/)

## Docket filings not read yet that look routine (lawyers joining or leaving, transcripts) (2)

- `ct-2026-04`: status on file 2026-04-13, docket's newest filing 2026-12-11 — [docket](https://www.courtlistener.com/docket/73183416/united-states-v-state-of-connecticut/)<br>newest entry 2026-12-11: MOTION for Attorney(s) Katherine Hubbard to be Admitted Pro Hac Vice (paid $200 PHV fee; receipt number ACTDC-8869886) by City of New Haven, Justin Elicker. (Attachments: # 1 Exhibit Certificate of Good Standing)(Antaya, Colin) (Entered: 12 ([document](https://storage.courtlistener.com/recap/gov.uscourts.ctd.170255/gov.uscourts.ctd.170255.101.0.pdf))
- `wi-2025-04-dugan`: status on file 2026-07-09, docket's newest filing 2026-07-24 — [docket](https://www.courtlistener.com/docket/70255703/united-states-v-dugan/)<br>newest entry 2026-07-24: TRANSCRIPT of Sentencing Hearing as to Hannah C Dugan held on July 8, 2026, before Judge Lynn Adelman. Court Reporter/Transcriber Jennifer Stake, Contact at 414-290-2640. Transcripts may be purchased using the Transcript Order Form found on

## Statuses updated this week from the court's own docket (shown on the page as quoted; nothing to do) (1)

- `ny-2025-07-nyc`: 2026-12-14: NOTICE OF APPEAL as to 80 Clerk's Judgment, 79 Order on Motion to Dismiss for Failure to State a Claim, Memorandum & Opinion by United States of America. (Lindefjeld, Robert) (Entered: 12/14/2026) ([record](https://www.courtlistener.com/docket/70906146/united-states-v-city-of-new-york/#entry-81))

## Dispute source links that did not load (6)

- https://cityattorney.lacity.gov/updates/court-grants-motion-dismiss-trump-lawsuit-challenging-las-sanctuary-city-ordinance (failed 2026-12-15, last loaded 2026-12-08)
- https://cityofrochester.gov/news/statement-mayor-city-council-president-city-rochester-regarding-legal-filing-us-department (failed 2026-12-15, last loaded 2026-12-08)
- https://indianz.com/News/wp-content/uploads/2026/01/13/miccosukee011326.pdf (failed 2026-12-15, last loaded 2026-12-08)
- https://mayor.lacity.gov/news/mayor-bass-signs-executive-directive-17-bolstering-las-defense-against-escalating-ice-raids (failed 2026-12-15, last loaded 2026-12-08)
- https://www.mass.gov/executive-orders/no-650-protecting-access-to-essential-services-and-keeping-massachusetts-communities-safe (failed 2026-12-15)
- https://www.newarknj.gov/m/newsflash/Archive/Item/107?arcId=157 (failed 2026-12-15)

## Help lines checked by hand that need checking again (3)

- `dril`: expired 1 days ago — check again on https://www.ice.gov/enforcementconcerns and update the date in hotlines_manual.csv
- `ciam`: expired 1 days ago — check again on https://embamex.sre.gob.mx/eua/index.php/en/telefonos-utiles and update the date in hotlines_manual.csv
- `hn`: expired 9 days ago — check again on https://sreci.gob.hn/ and update the date in hotlines_manual.csv

## Help lines hidden this week (not confirmed, no check by hand) (4)

- `consular`: no source page could be reached
- `ffi_out`: not found on any source page
- `gt`: no source page could be reached
- `sv`: no source page could be reached

## Organizations hidden on the Organizations tab (fix the row in family_orgs.csv, or remove it) (11)

- Global Refuge (formerly Lutheran Immigration and Refugee Service): the phone is no longer on the page named
- Interfaith Immigration Coalition: fetch failed: website unreachable
- Jesuit Refugee Service/USA: the phone is no longer on the page named
- DHS Office of Inspector General Hotline: fetch failed: website unreachable
- Immigrant Defenders Law Center (ImmDef): fetch failed: phone page unreachable
- Georgia Asylum and Immigration Network (GAIN): the phone is no longer on the page named
- Americans for Immigrant Justice: fetch failed: website unreachable
- Advocates for Immigrants in Detention Northwest (AIDNW): fetch failed: website unreachable
- Interfaith Welcome Coalition: fetch failed: website unreachable
- FSU College of Law Farmworker and Immigration Rights Clinic: fetch failed: website unreachable
- Pima Monthly Meeting Migration Action Committee (Bond Fund for Immigrants): fetch failed: website unreachable

## Sources older than they should be (8)

- Contract type, guaranteed beds and inspection rating per facility (2026-07-20, 148 days; nothing newer posted, checked 2026-12-15)
- Flights (2026-11-16, 29 days)
- Population, solitary confinement and contract terms per facility (ICE detention statistics workbooks) (2026-07-20, 148 days; nothing newer posted, checked 2026-12-15)
- Removals, returns and expulsions by fiscal year (yearbook table 39) (2023-09-30, 1172 days; nothing newer posted, checked 2026-12-15)
- Records that stopped being published (checked by hand) (2026-10-08, 68 days)
- Alternatives to detention, book-ins, removals, length of stay, bond, segregation reasons, parents of US citizens and TPS countries (ICE detention statistics) (2026-07-20, 148 days; nothing newer posted, checked 2026-12-15)
- ICE detainers sent to jails and prisons (ICE records released to the Deportation Data Project) (2026-09-04, 102 days)
- Removals from detention by destination country (ICE detention records) (2026-07-31, 137 days; nothing newer posted, checked 2026-12-15)

## Court dockets not found yet (they are retried each week) (6)

- `il-2026-08-aamva`: vaed 1:26-mc-00019 not found on CourtListener yet
- `md-2026-03-lyons`: mdd 1:26-cv-01024 not found on CourtListener yet
- `or-2025-10-subp`: ord 3:25-cv-01784 not found on CourtListener yet
- `mi-2026-04-washtenaw`: mied 4:26-cv-11166 not found on CourtListener yet
- `nm-2026-05`: nmd 1:26-cv-01471 not found on CourtListener yet
- `fl-2026-01-miccosukee`: flsd 1:25-cv-22896 not found on CourtListener yet
