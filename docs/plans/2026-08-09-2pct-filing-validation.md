# Validation: 2% recipients who never filed the specification

**Date:** 2026-08-09
**Question:** How many recipients of more than €3,320 in *podiel zaplatenej dane* never published the required *špecifikácia použitia* in Obchodný vestník?
**Decision rule:** non-matches after spot-check correction under ~50 → no product, the existing system mostly works. Well above → build.

Not a game doc. Lives here because this repo is the working branch host.

---

## 1. Cohort — use income year 2023

The chain is: money received in year N → FS SR annual list published 31 Jan N+1 → specification due in Obchodný vestník 16 months after that publication, i.e. 31 May N+2.

| Cohort | FS list | OV deadline | Elapsed as of 2026-08-09 | Use |
|---|---|---|---|---|
| N=2023 | 31 Jan 2024 | 31 May 2025 | 14 months | **Primary — the decision number** |
| N=2024 | 31 Jan 2025 | 31 May 2026 | 10 weeks | Secondary trend read only |

N=2024 is technically past deadline but 10 weeks leaves no room for late filers or OV publishing lag. Report it separately; do not fold it into the number that decides.

## 2. Denominator — sum per IČO *before* thresholding

The OV obligation attaches only to recipients whose receipts in the year exceed €3,320. A recipient can appear on the FS list as several payment rows. Threshold per row and you undercount the denominator and manufacture non-filers who were never obliged.

```
denominator = recipients where SUM(amount) GROUP BY ico > 3320
```

## 3. Sources and access

| Side | Source | Access reality |
|---|---|---|
| FS list (recipients + amounts + IČO) | `data.slovensko.sk` open dataset per income year, or the XLS under financnasprava.sk → Informačné zoznamy | Free, no application |
| OV specifications | **Slovensko.Digital open API** — free, unauthenticated, 60 req/min per IP, covers obchodný vestník + RPO | Try this first; it routes around both the application and the time window |
| OV specifications | OV web search, chapter *Špecifikácia prijatého podielu zaplatenej dane z príjmov* | No registration, scrapeable |
| OV specifications | MS SR structured data | Registration → registration number delivered by post or collected in person in Bratislava. Downloads **19:00–07:00 on working days, unrestricted on non-working days** — so a weekend is the cheap window, not a 12-hour nightly squeeze |
| Dissolution / accounting cross-check | `api.registeruz.sk` | Free, open. Proves an org existed and filed accounts — does **not** prove the OV specification was filed |

DataHub and Autoform are Slovensko.Digital's paid tiers. The open API is the free one, and it is the tier that matters here.

## 4. The IČO join

Slovak IČO is 8 digits and routinely carries leading zeros. Excel strips them silently; a float round-trip is worse, turning `01234567` into `1234567.0`.

```python
import re

def ico(v):
    s = str(v or "").strip()
    if s.endswith(".0"):
        s = s[:-2]                       # float leakage from a read without dtype=str
    d = re.sub(r"\D", "", s)
    if not d or len(d) > 8:
        return None                      # >8 digits means a bad read, not a real IČO
    return d.zfill(8)
```

- Read **both** sides with `dtype=str`. Never let the column pass through Excel or untyped CSV inference.
- IČO is the only join key. Names differ by diacritics, legal-form suffix, and renames.
- Sanity gate before believing any result: take 100 random matched names, confirm they resolve. If the overall match rate looks catastrophic, assume the join is broken until proven otherwise.
- Log the count of rows where `ico()` returned `None`. That set is a data-quality bucket, not a finding.

## 5. Search discipline

Two ways to invent a non-filer:

- **Date filtering.** Search OV by IČO with no date bound. A late filing is a filing — count it, and report "late" as its own number.
- **Chapter filtering.** Some recipients publish under the wrong OV chapter. Filter by form type for the fast pass, then sweep the remaining non-matches by full-text IČO across all OV chapters before calling them non-filers.

## 6. Spot-check the non-matches (step 3)

Sample 30 non-matches (or all, if fewer). Resolve each to exactly one bucket:

| Bucket | Verdict |
|---|---|
| Dissolved, in liquidation, or deleted before the deadline | Legitimate |
| Merged; successor entity filed | Legitimate |
| Re-summed receipts ≤ €3,320 | Denominator error |
| Filed under a mangled or mistyped IČO | Join error |
| Published use on own website but not in OV | Non-compliant, but visible |
| Nothing found anywhere | **Real non-filer** |

```
corrected = non_matches × (real_non_filers_in_sample / sampled)
```

Report a range, not a point estimate — n=30 on a few thousand is wide. If the corrected range straddles 50, widen the sample rather than picking the flattering end.

## 7. Blocker for whoever runs it

Every source above is blocked by this session's egress proxy (403 on CONNECT: `data.slovensko.sk`, `www.financnasprava.sk`, `obchodnyvestnik.justice.gov.sk`, `datahub.ekosystem.slovensko.digital`). The pull needs a machine with open outbound HTTPS.

---

## Sources

| Source | Claim used |
|---|---|
| [MS SR — Zverejňovanie špecifikácie použitia](https://www.justice.gov.sk/sluzby/obchodny-vestnik/zverejnovanie-specifikacie-pouzitia-prijateho-podielu-zaplatenej-dane-z-prijmov/) | >€3,320 threshold; 16 months from FS SR list publication; required contents |
| [MS SR — Sprístupnenie štruktúrovaných údajov](https://www.justice.gov.sk/sluzby/obchodny-vestnik/spristupnenie-strukturovanych-udajov/) | Registration number by post/in person; 19:00–07:00 working days, unrestricted on non-working days |
| [FS SR — Ročný prehľad prijímateľov](https://podpora.financnasprava.sk/522693-Ro%C4%8Dn%C3%BD-preh%C4%BEad-prij%C3%ADmate%C4%BEov) | List published by 31 January for the preceding year |
| [data.slovensko.sk — Zoznam prijímateľov 2023](https://data.slovensko.sk/datasety/zoznam-prijimatelov-podielu-zaplatenej-dane-pre-rok-prijmu-2023) | Free open dataset per income year |
| [Slovensko.Digital — Otvorené API](https://ekosystem.slovensko.digital/otvorene-api) | Free unauthenticated tier, 60 req/min per IP, covers obchodný vestník and RPO |
| [Slovensko.Digital — Prémiové API](https://ekosystem.slovensko.digital/premiove-api) | DataHub and Autoform are the paid tiers |
| [rozhodni.sk — Zverejnenie v Obchodnom vestníku](https://rozhodni.sk/prijimatel/zverejnenie-v-obchodnom-vestniku/) | Practitioner restatement of the obligation and deadline |
