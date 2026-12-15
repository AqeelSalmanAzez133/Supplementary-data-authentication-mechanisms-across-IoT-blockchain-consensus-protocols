# Supplementary data: authentication mechanisms across IoT blockchain consensus protocols

Data, coding sheets and scripts that accompany the manuscript

> **Authentication Mechanisms Across IoT Blockchain Consensus Protocols: A PRISMA-Guided Systematic Review and Taxonomy** (2022-2026)


The repository contains everything needed to audit and reproduce the numbers in the manuscript: the full PRISMA ledgers, the 1,364 coded studies, the disagreement and reliability records of the three coders, the sensitivity analyses, and a script that recomputes the headline statistics from the workbook.

- Searches were run on **7 December 2026** (two rounds, twelve sources; see `Search_log`); records from **2022 to 2026**.
- Records: 15,972 retrieved, 10,936 after de-duplication, 2,879 screened on the abstract, **1,364 included** (see `PRISMA_counts`).
- Coding was done on **titles and abstracts only**, by researcher C1 (all studies), researcher C2 (independent re-coding and audit) and researcher C3 (blinded adjudication of every disagreement). All three coders belong to the same research team; agreement may be higher than between independent teams.

## Repository layout

```
.
├── README.md
├── LICENSE                         (add: CC BY 4.0 for data, MIT for code; see "Licence")
├── CITATION.cff                    (add after acceptance / Zenodo DOI)
├── requirements.txt
├── data/
   ├── ICT_Express_supplement_v3_clean.xlsx   main workbook (29 sheets)
   └── csv/                                   one UTF-8 CSV per data sheet

```



## Workbook guide

Open the sheet `README` of the workbook for a clickable index with live row counts. Short version:

| Group | Sheets | What they hold |
|---|---|---|
| Orientation | `README`, `Data_dictionary`, `Changelog`, `Known_issues`, `Reproducibility_checks` | Index, column definitions, version history, open issues, checks of manuscript numbers against the data (live formulas) |
| Search | `Search_log`, `Not_searched` | Per-source endpoint, term groups, dates, hits; sources that could not be searched |
| PRISMA flow | `PRISMA_counts`, `Identified_itemised`, `Abstract_stage_auto_excluded`, `Raw_external_rows`, `Abstract_coding`, `Excluded_no_abstract`, `Verification_excluded` | Counts with arithmetic checks, and the ledger behind every stage |
| Corpus | `Included_1364`, `Related_reviews_314`, `Ext_title_reviews` | The 1,364 included studies with final codes; review-type records held apart |
| Reliability | `Dual_coding_disagreements`, `Sample155_disagreements`, `Reliability`, `Exclusion_audit`, `Rule_validation`, `Confirmatory_audit_50` | Every C1/C2 disagreement with C3's adjudication, kappa statistics, audits of exclusions and of the automatic title rule, and the 50-study three-coder audit |
| Analyses | `RS_by_family`, `Stratified_sensitivity`, `Threat_patterns`, `Threat_claims`, `Threat_check` | Reporting score by consensus group, sensitivity to corpus definition and retrieval stratum, attack-class vocabulary and its precision check |
| To do | `TODO_node_recode` | The 143 MULTI-level studies that must be re-coded for a node-specific flag |

### Coding scheme (summary; full list in `Data_dictionary`)

| Field | Codes |
|---|---|
| `family` (consensus) | POW, POS, POA, BFT, CFT, REP, AUTHN, DAG, HYB, MULTI, AGN, NOC, OTH, UNSP |
| `beta` (identity binding) | PKI, IBC, DID, PUF, SYM, KA, ECC, SIG, ZKP, PLA, ML, REPB, THR, PQC, TEE, RING, LWC, MCR, UNSP |
| `evidence` (highest stated) | F formal proof > T testbed > S simulation > U unspecified experiments > A analytical > N none |
| `sybil`, `keymgmt`, `onboard`, `pq`, `cost` | 0/1 flags from the abstract |
| `level` | DEV, NODE, USER, DATA, MULTI (two or more levels), UNSP |
| `RS` | 0-6 reporting score (named binding + Sybil + key management + onboarding + F/T evidence + quantitative cost) |

Derived columns added in v3 of `Included_1364`: `family_group` (Table 6 grouping), `named_consensus`, `mech_class` (the eight binding classes of Fig. 3 / Table 7), `node_level_status`, `dup_doi_flag`.

**Binding classes used for the family x mechanism test:** DID/ZKP = DID, ZKP; PQC/ring = PQC, RING; Behavioural/reputation = ML, REPB; Hardware/physical-layer = PUF, PLA, TEE; Signature/symmetric/ECC = SIG, SYM, ECC, LWC; Key agreement/threshold = KA, THR; Certificate/identity-based = PKI, IBC; Multi-credential = MCR. The hybrid family combines HYB and MULTI; CFT (n < 5) and studies without a named binding mechanism are left out (156 studies).

## Reading the node-level result correctly

The level code `MULTI` means that **two or more levels are explicit** (usually device and user); it does **not** imply that consensus nodes are authenticated. The manuscript therefore reports node-level authentication as a range: **1.2 %** (17 studies coded `NODE`, Wilson 95 % CI 0.8-2.0) as lower bound and **11.7 %** (`NODE` or `MULTI`, 160 studies, CI 10.1-13.5) as upper bound. Sheet `TODO_node_recode` lists the 143 `MULTI` studies for a node-specific second coding pass.


## Licence

Suggested: data and documentation under **CC BY 4.0**, scripts under the **MIT** licence.

