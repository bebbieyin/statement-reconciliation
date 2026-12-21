# Statement reconciliation — AI POC research

**As of:** 2026-12-21  
**Status:** Research complete for initial POC selection; implementation has not started.

## Executive recommendation

Build a **reusable transaction reconciliation engine**, independently testable and independent of the expense claim database, then integrate it into Expense Claim Agent as its first application. Demonstrate three profiles:

1. **Corporate card / bank statement ↔ receipts and expense claims.**
2. **Bank statement ↔ ledger or cashbook.**
3. **Supplier statement of account (SOA) ↔ accounts payable records (invoices, payments, credit notes).**

The user confirmed all three use cases, PDF statements and receipts plus Excel/CSV records, and a portfolio POC with independent product potential.

The first use case reuses the most existing infrastructure; the second proves portability; the third proves that grouped transactions, balance checks and different accounting semantics can be handled. Keep the engine in a separate Python package/module boundary, not a component of the current claim review graph. Do not provision a separate microservice until the POC demonstrates the boundary. Use a deterministic rules-first baseline, fuzzy matching plus global assignment as the primary candidate, and bounded group matching as the next extension. AI should improve extraction and hard-to-match textual records, not be entrusted with monetary arithmetic or final financial decisions.

**Hypothesis:** A single configurable engine can reconcile three independent document/record pairs with high precision, reduce reviewer work, and expose enough evidence to trust its results without three different matching codebases.

**Commercial assessment:** Reconciliation is a validated product category, but independent commercial viability for this particular product is not established. A focused wedge worth testing is a file-first reconciliation assistant for smaller teams using heterogeneous spreadsheets, Malaysian PDF formats and accounting exports. Competing products already implement generic data reconciliation, so this is a product hypothesis, not a claim of an unserved market.

## 1. Business and workflow discovery

### Existing project inspection (observed)

| Existing component | Reuse / gap |
|---|---|
| `README.md`, `app.py` | Streamlit claim submission, finance review and audit UI. Add an independent reconciliation workspace rather than conflating a claim decision with reconciliation. |
| `src/database/entities.py`, `src/database/operations.py` | Postgres + SQLAlchemy, claims, receipts, reviewer decisions and correction history. Reuse persistence patterns; create independent batches, source records, groups and review events. |
| `src/shared/schemas.py` | Pydantic claim and receipt models. Claim amounts are floats; reconciliation must instead normalize currency to exact integer minor units or Decimal and avoid float comparison. |
| `src/workflow/agents/claim_validation/validation.py` | Single claim versus its receipt, with amount/date/currency validation. Not a substitute for linking two record sets. Use real receipt/transaction dates, not claim submission date alone. |
| `src/workflow/agents/duplicate_check/agent.py` | Searches previous employee claims for potential duplicate receipts. Reuse the concept; reconciliation needs separate idempotency and allocation controls. |
| `src/workflow/agents/receipt_extraction/agent.py` | HTTP calls to sibling document-info-extraction service using receipt document type, with tracing. This is the natural extraction integration point. |
| `../document-info-extraction/src/api/schemas.py`, `src/engine/schemas.py` in sibling repo | Existing extraction supports receipt/invoice and provider-neutral OCR lines and tables. No bank statement or SOA document type at present. Extend the extraction API separately for multi-row statements, preserving page/row provenance. |
| `../document-info-extraction/src/engine/pdf_utils.py` | Existing helper renders the first page only; statements need explicit all-page processing and continuity checks. |
| Existing test, migration, deployment patterns | Reuse Python 3.12, uv, pytest, Alembic, Postgres, Docker, existing extraction service. No need to start a new infrastructure stack. |

No personal receipts, bank statements, secrets, Terraform state or customer records were examined or transmitted. No implementations, tests or deployments were run in research.

### Workflow profiles

| Profile | Left source | Right source | What reconciliation establishes | Common exceptions |
|---|---|---|---|---|
| Card expenses | Corporate card charges/credits | Existing expense claims and source receipts; or receipt batch / expense export | Which business card charges have valid supporting records | Missing receipt, duplicate claims, personal spend, fees, refund, posting-date drift, FX, split expense |
| Bank/cashbook | Bank statement debits/credits | Cash account ledger, payment/receipt vouchers or cashbook export | Correspondence and difference between recorded cash and settled bank activity | Unrecorded fees, outstanding cheques, deposits in transit, duplicate entries, lump sums, partial payments |
| Supplier SOA | Supplier invoice, payment and credit-note movements or open-item list | AP supplier ledger or invoice/payment/credit-note export for same supplier and period | Agreement on movements and outstanding items at cutoff | Missing invoice/credit, unapplied payment, timing gap, reference typo, opening balance difference, partial settlement |

Do not compare a reimbursement amount to an employee's individual card purchase as if they were the same transaction. Corporate card expenses should be distinguished from reimbursable personal expenses, and reimbursement-payment matching is a separate profile. In AP, the same invoice appearing in both sources is reconciled as an invoice; payments and credits are separate movement types. A payment versus several invoices is a settlement-allocation task, not proof that the two ledgers agree. Statements can be movement-based or open-item snapshots; require the proper profile and as-of date.

Current workflow for potential target teams is **assumed**, not observed: obtain periodic statements and records, copy/clean columns, manually compare references, amounts, dates and names, chase discrepancies, then approve/export a reconciliation. Interview finance or AP staff and observe an actual month-end run before declaring an ROI.

### Desired workflow

Choose profile and reporting period → upload two sources (or use existing claims as the right source) → parse and preview → validate completeness and mapping → run match passes → review disputed, unmatched and grouped candidates with sources → approve or unmatch with reason → export reconciliation report and exception list.

For the initial POC: one organization, masked accounts, MYR-first, CSV/XLSX and PDF, English/Malay or mixed descriptions as a *proposed* Malaysian slice, one to three known layouts per document category. Structured data first to isolate matching quality, then PDF/receipt extraction. Scope includes no real bank connectivity, ERP posting, payment execution, audit certification or fraud verdicts. Clarify volumes, available authorized examples, precise tolerances, supported currencies, balance conventions, reviewer roles, and whether historical matches are available before implementation.

## 2. Market research

| Product / provider | Documented capability / integration | Technology evidence and implications |
|---|---|---|
| [Zoho Expense — managing cards](https://www.zoho.com/in/expense/help/cards/managing-cards/) | Card feeds matched to existing expenses by date and amount; users can choose multiple expenses totaling a charge, exclude non-business items and undo matches. | **Confirmed:** date/amount criteria, configurable filters and manual intervention. Internal ML is unknown. The starting expense profile is established, not novel. |
| [Expensify — reconciliation dashboard](https://help.expensify.com/articles/expensify-classic/connect-credit-cards/Reconcile-Company-Card-Expenses) | Statement-period import totals, card totals, missing charges and report approval tracking. | **Confirmed:** completeness check and expense approval tracking. Shows why record linkage alone is not a complete workflow. |
| [SAP Concur — e-receipts](https://help.sap.com/docs/concur-expense/concur-expense-standard-edition-end-user-help/e-receipts?locale=en-GB) / [support article](https://community.concur.com/t5/Support-and-FAQs/Why-Didn-t-My-Receipts-and-Credit-Card-Transactions/ba-p/23904) | Links different expense evidence sources; vendor, date, amount, currency differences can stop automatic matching. | **Confirmed:** multi-source evidence and human verification; exact scoring unknown. |
| [Xero — bank reconciliation](https://central.xero.com/0/article/Reconcile-your-bank-account?userregion=true), [Find & Match](https://central.xero.com/0/article/Reconcile-a-bank-statement-line-using-Find-Match?userregion=true) | Suggests account records; supports manual grouped matches, partial payments and fees; [balance reports](https://central.xero.com/0/article/Bank-Reconciliation-Summary). | **Confirmed:** suggestions and alternative candidates, not an exhaustive description of the production algorithm. |
| [Oracle Fusion Cloud Financials 26D](https://docs.oracle.com/en/cloud/saas/financials/26d/fairp/reconciliation-matching-rules.html) | Configurable rule sets, one-to-one, one-to-many, many-to-one, many-to-many, zero-amount; grouping, date/amount/reference criteria. | **Confirmed:** rule-based matching with configurable group attributes. Design model for profile configuration. |
| [AutoCount / iDynamics](https://idynamics.asia/autocount-plugin/bank-reconciliation/) and [AutoCount Cloud bank integrations](https://autocount.freshdesk.com/support/solutions/articles/69000859432-bank-integration-listing) | Malaysian accounting plugin accepts Excel/CSV, configurable mapping, amount/reference rules and reconciliation history; cloud support lists selected Malaysian banks and bank rules. | **Confirmed:** local alternatives exist. Plugin price is quotation-based. PDF-first, cross-accounting-system and mixed-file workflows are a potential differentiation to test, not proof that AutoCount lacks them elsewhere. |
| [Medius statement reconciliation](https://www.medius.com/solutions/medius-accounts-payable-automation/statement-reconciliation/) | AP/SOA extraction and matching; missing, duplicate and mismatched invoice exceptions; archive and review. | **Confirmed:** vendor describes AI extraction/matching and audit history. Specific model/accuracy unknown. |
| [Reconcil@](https://www.at-s.co.uk/en/software/reconcil/) | Supplier statement, remittance and intercompany matching using ledger exports and heterogeneous files, report exports. | **Confirmed:** direct evidence of existing independent file-first reconciliation products. Technology not disclosed in detail. |
| [BlackLine Transaction Matching](https://www.blackline.com/products/financial-close/transaction-matching/) | Enterprise multi-source matching across bank, AP/AR, cards, expense, vendor statements, with configurable sequential rules, exception handling, ERP connections. | **Confirmed vendor claim:** deterministic passes followed by AI suggestions for residual cases. Exact models and independent performance unknown. |
| [Duco process configuration](https://support.du.co/hc/en-us/articles/39936123181085-Overview-building-a-process), [Data Prep](https://support.du.co/hc/en-us/articles/39936360175005-Data-Prep-overview) | Generic file/API inputs, normalization, multi-pass matching, fuzzy rules, aggregations and exception workflow; PDF extraction through document processing capability. | **Confirmed:** closest product architecture to a generalized reusable engine. Full algorithms and comparable per-record pricing not established. |

Product URLs and evidence checked 2026-12-21. Vendor feature descriptions are not independent benchmarks. Enterprise pricing often needs a quote; no comparable contractual pricing, data retention, on-prem options or Malaysia data residency terms were verified here. Evaluate those directly if a buy decision becomes real.

**Market conclusion:** All three workflows exist; even generic multiprofile engines exist. A standalone asset is justified technically and makes a stronger portfolio piece, but not automatically a new business. Test a no-ERP-required file-first workflow with a local accountant or SME finance team. Gather 5–10 stakeholder interviews, 3 real (authorized) reconciliation sessions, estimates of existing time/errors/value, competing tool comparisons and willingness to pilot/pay. Independently useful outputs should be exportable Excel/CSV checklists with original evidence, not a locked-in accounting replacement.

## 3. Translate business requirements to technical tasks

| Requirement | Technical field | Input → output | Search terminology |
|---|---|---|---|
| Read statement rows | Document layout analysis, table structure recognition, OCR / KIE | PDF/image → typed rows with provenance | bank statement transaction extraction, multi-page table extraction, document understanding |
| Understand ledger exports | Schema mapping, data wrangling, normalization | XLSX/CSV → canonical records | reconciliation data standardization, schema matching, monetary normalization |
| Identify same transaction | Record linkage / entity resolution, pair classification, learning-to-rank | blocked pair of financial records → match score | probabilistic record linkage, financial transaction matching |
| Find candidates by merchant/reference | Approximate string matching, entity normalization, optional NER | noisy text → normalized evidence and candidate list | merchant name normalization, financial NER, fuzzy string matching, semantic retrieval |
| Prevent double allocation | Maximum-weight bipartite matching | scored candidate graph → consistent 1:1 groups or abstain | assignment problem, one-to-one record linkage |
| Identify a lump-sum payment | Subset sum, constrained integer optimization, set packing | bounded candidate collection → disjoint sum-matching groups | subset sum matching, grouped payment reconciliation, many-to-many transaction matching |
| Review unresolved records | Selective prediction / uncertainty, human-in-the-loop | candidates + constraints → reasons, manual resolution | selective classification, confidence calibration, exception management |
| Confirm financial consistency | Deterministic arithmetic and state control | statement and ledger openings/movements/closings → variances | reconciliation roll-forward, balance control, allocation invariants |

Matching transaction events is not the same as linking all records belonging to a merchant. NER helps extract names, but the same merchant, date and amount can occur multiple times; transaction identity requires additional evidence. Balance control is profile-specific. A balanced total is necessary in applicable contexts but is insufficient to prove that individual links are valid.

## 4. Technical research and field evolution

### 4.1 Data extraction and normalization

- Start with CSV/XLSX as loss-minimizing structured sources; explicit header and type mapping and preview. Preserve identifiers with leading zeros, both dates, sign, currency and raw values.
- For born-digital statements, [pdfplumber](https://github.com/jsvine/pdfplumber) extracts text and tables from machine-generated PDFs (MIT [license](https://github.com/jsvine/pdfplumber/blob/stable/LICENSE.txt)); coordinate-aware row reconstruction with page joins can outperform needless OCR in clean inputs. This is a candidate, not measured on your statements yet.
- For scanned/irregular PDFs, use the existing sibling extraction service and table-level OCR + typed schema as a baseline. Try managed Azure Document Intelligence Layout/custom extraction as an alternative. The [documented prebuilt bank statement model](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/bank-statement) is `prebuilt-bankStatement.us` v4.0 GA (2024-11-30); **do not assume it supports Malaysian statements**. Validate local variants, including multi-page continuity, and compare to a local parser. For local OCR, the sibling repo has PaddleOCR-VL and NuExtract3 experiments but not a ready multi-page statement pipeline; verify model licensing and runtime before commercial use.
- Record source hash, page, row, raw cell values, normalized amount sign, extraction provider/version, and uncertainty; reviewer correction creates a new version, not a destructive overwrite. Do not match a row if amount/date/currency cannot be reliably determined.
- Validate opening + signed movements = closing (where the document actually supplies comparable totals); for cards use liability conventions including refunds/payments; for SOA detect movement vs open-item format. Distinguish document completeness failures from genuine accounting breaks.

### 4.2 Pairwise matching

1. **Deterministic joins**: account/owner and currency gates, exact references, amount and appropriate date window; require a unique candidate. Fast, interpretable and no training data, but brittle to descriptions and missing IDs. Strong baseline.
2. **Fuzzy string metrics**: [RapidFuzz](https://github.com/rapidfuzz) supports edit-distance and token-based similarity ([MIT license](https://github.com/rapidfuzz/RapidFuzz/blob/main/LICENSE)). Combine those with reference equality, amount residual, date delta, counterparty alias and direction. Similarity is not a probability. Token transformations may incorrectly merge unrelated merchants or strip meaningful invoice characters.
3. **Probabilistic record linkage**: Fellegi & Sunter (1969) models how likely attribute agreements are for matches versus nonmatches; thresholds distinguish accepted, disputed and rejected pairs. See [U.S. Census methodology review](https://www.census.gov/content/dam/Census/library/working-papers/2014/adrm/carra-wp-2014-01.pdf) and [Splink documentation](https://moj-analytical-services.github.io/splink/index.html). Splink supports custom comparisons, blocking, term frequency and DuckDB/Spark execution ([MIT license](https://github.com/moj-analytical-services/splink/blob/master/LICENSE)). Correlated fields and sparse records can invalidate assumptions; it needs a separate transaction assignment layer. A calibrated logistic regression on labeled candidate pairs is another transparent option.
4. **Transformer pair scoring**: Li et al., [Ditto (2020)](https://arxiv.org/abs/2004.00584), serialize structured fields for transformer pair classification and fine-tune with domain knowledge/data augmentation. [Code](https://github.com/megagonlabs/ditto) covers Magellan and WDC e-commerce datasets, not bank reconciliation. Useful if descriptions are a proven bottleneck and sufficient labeled transactions exist; requires domain-specific validation and dependency/license review, so defer. Avoid embedding amounts as free text without hard financial constraints.
5. **Graph representation learning**: Munoz, Jalili & Tafakori, [Enhancing bookkeeper decision support through graph representation learning for bank reconciliation (2025)](https://doi.org/10.1016/j.jfds.2025.100170), represents prior reconciliations and transaction attributes in a graph, uses Attri2Vec embeddings with KNN/logistic regression/SVM link prediction, plus Top Boundary Ranking to suggest grouped matches. This is directly relevant to bank ↔ ledger but history-dependent.

### 4.3 Global and grouped assignment

Greedy best-match selection can reuse the same receipt or mishandle two same-amount charges. Treat eligible pairs as weighted bipartite edges; solve per independent candidate component, with an unmatched (dummy) alternative and invalid edges forbidden. Prefer a unique high-confidence solution over maximizing count at any cost. [The R Journal (2019)](https://journal.r-project.org/articles/RJ-2019-008/index.html) discusses one-to-one record linkage optimization; [SciPy linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html) documents rectangular weighted assignment. Rectangular alone does not guarantee safe abstention: model explicit unmatched options and threshold/margin criteria. The exact optimizer resolves conflicts, not uncertainty about the source.

One-to-many and many-to-one: after strong evidence 1:1 matches, group candidates using role, account, reference, currency and time; enumerate small feasible sums in integer minor units and score evidence. Avoid choosing arbitrarily between equal sums. Equal-sum combinations are necessary but insufficient. A set-packing/CP-SAT stage can enforce nonoverlapping groups, with explicit limits on group size and runtime. [Google OR-Tools CP-SAT](https://developers.google.com/optimization/cp/cp_solver/) supports integer constraints ([Apache-2.0 license](https://github.com/google/or-tools/blob/stable/LICENSE)); [Subset Sum Matching Problem (2026)](https://journals.sagepub.com/doi/full/10.3233/FAIA250892) describes an abstraction of financial reconciliation, but the full paper/benchmark was not adequately retrieved and is not used for performance claims. Many-to-many is a later extension. Real partial settlement requires explicit allocation amounts, outstanding balance and transaction types—do not mark fully reconciled based on partial sum overlap.

### 4.4 Evidence and benchmarks

| Method/study | Evidence | Limits / POC implications |
|---|---|---|
| Rules (Oracle, Zoho) | Production product docs confirm amount/date/reference rules and grouping features. | No comparable independent accuracy dataset; must benchmark locally. |
| Fellegi-Sunter, 1969; Splink | Statistical likelihood-ratio framework; unsupervised implementation, custom comparisons. | No verified benchmark for the three Malaysia profiles. No numeric claim for this POC. |
| Ditto, 2020 | Published transformer entity-pair method on general entity-matching benchmark datasets. | Different entity task and domain; excluded from numerical ranking. |
| Munoz et al., 2025, Table 2 | One medium-sized business, historical reconciliations from Xero API over 12 bank accounts, temporal train/test with final three months of 2021 held out. Xero reference: exact match accuracy 84.72% overall, 81.25% 1:many. Graph logistic regression with uniform extra negatives and $5 amount binning: 92.50% overall, 86.00% 1:many; mean of five training runs. | Paper-specific exact group accuracy, not auto-match precision or current product benchmark. Single business, historic system, domain-dependent, not a transferable forecast. Paper's reported training-month description appears inconsistent with stated overall date range; retain its reported test cutoff and note uncertainty. Dataset reuse rights/public availability not established. |
| Subset sum / assignment | Exact arithmetic and documented solver constraints. | Solver objective does not guarantee a correct real-world match. Test ambiguous sums and timeouts. |

There is no verified, openly licensed matched-statement/receipt/ledger/SOA benchmark covering all three target profiles in this investigation. Use permissioned real labels plus synthetic adversarial cases; receipt OCR datasets already referenced in the sibling repo are extraction baselines only, not reconciliation ground truth.

## 5. Candidate approaches and recommendation

| Candidate | Data / where it wins | Failure/cost/risk | Decision |
|---|---|---|---|
| A0: exact joins + uniqueness | No labels; strong reference/date/amount matches | Unmatched cases from messy descriptions; duplicate amounts can mislead | Required baseline |
| A1: rule gates + weighted fuzzy features + global assignment | Minimal labels to tune; handles names and date drift while preventing reuse | Requires careful rule profiles, score margins and ambiguity handling; SQL / CPU and bounded candidate sets | **Recommended core** |
| A2: calibrated pair classifier (logistic or gradient boosting); or Splink probabilities | Historical positives, hard negatives; adapts weights to actual likelihoods | Miscalibration, correlated evidence, per-profile drift; CPU; compare at same precision | Challenger if A1 underperforms |
| A3: constrained group matching, subset sums + CP-SAT | Supports batch payments, split expenses, combined settlements | Combinatorial growth, false equal sums; bounds and review essential | **Recommended incremental extension**, initially suggested-only groups |
| A4: embeddings / transformer cross-encoder | Noisy text in residual candidates; domain labels for fine-tuned reranker | GPU or API cost, privacy, numerics unreliable by themselves | Conditional experiment |
| A5: graph representation learning | Large, reliable historical reconciliations + recurring counterparties; promising paper evidence | Cold start, leakage, complex infrastructure and attribution | Later research, not initial architecture |
| A6: LLM-only reconciliation | Easy flexible demo | Nondeterministic allocations and arithmetic, hallucinations, high context costs, difficult audit | Reject as decision engine; optional evidence-grounded exception explanations |

### Matching procedure

- Normalize document/record types, signs, dates, amount units and account boundaries.
- Generate candidates via multiple blocking passes: exact reference, amount + date, constrained counterparty + amount/window; measure blocking recall. Never compare across organizations; require compatible account/supplier/profile/currency and economic direction.
- Match uniquely referenced reliable records first, otherwise compute feature scores and global non-overlap selection. Do not lock a candidate solely because only one current eligible row exists if input completeness is uncertain.
- Route low-margin, conflicting or low-confidence records to review. Suggested matches cannot be treated as final reconciled entries until human approval or an explicitly configured, tested auto-confirm policy.
- For unresolved groups, enumerate bounded same-supplier/card/account/currency candidates (provisional maximum group size 3; tune from data), verify amount residual and supporting evidence; propose but do not automatically approve group matches in POC. If amount/reference ambiguity remains, surface alternatives.
- Verify completeness, allocation uniqueness, group sums, period totals and any residuals before finalizing. Never invent missing lines, adjustments or FX rates; capture explicit reviewer reason.
- Produce evidence: source records, raw page/row, field comparisons, date/amount deltas, competing candidates, rule version, run ID, and reviewer action. Score is not probability unless calibrated.

## 6. Architecture and deployment options

```mermaid
flowchart TD
  A[PDF statements, receipts] --> EX[Document extraction service]
  B[CSV / XLSX ledger, AP or claims] --> MAP[Import and schema mapping]
  C[Existing expense claim records] --> MAP
  EX --> MAP
  MAP --> VALID[Completeness and normalization checks]
  VALID --> REC[Canonical records and source evidence]
  P[Card / Bank / Supplier profiles] --> MATCH
  REC --> MATCH[Reusable reconciliation engine]
  MATCH --> RULE[Exact reference and uniqueness passes]
  RULE --> FUZZ[Fuzzy pair scoring and global assignment]
  FUZZ --> GROUP[Bounded group matching]
  GROUP --> CTRL[Allocation and period controls]
  CTRL --> REVIEW[Review / match / unmatch / exception reasons]
  REVIEW --> REPORT[Reconciliation report and Excel / CSV export]
  REVIEW --> AUDIT[(Match evidence and append-only audit events)]
```

### Domain design — proposed, not implemented

- `SourceBatch`: source kind, account/supplier, organization, period/cutoff, input hash, parser/config version, source location, totals, completeness.
- `FinancialRecord`: ID, source batch/record ID, event and posting dates, amount in integer minor units, currency, economic direction, document type, original reference, normalized reference, counterparty, memo, source page/row, extraction version.
- `ReconciliationProfile`: source semantics, reference rules, date windows, compatible record types, currency/sign rules, grouping limits, scoring config, balance checks.
- `ReconciliationRun`: input snapshots, config and engine version, start/end, status.
- `MatchGroup` + `Allocation`: members of each side, specific matched amounts, residual, rationale, candidate scores, automatic suggestion or human-confirmed disposition. Support 1:1, 1:N, N:1 without baking in Claim IDs.
- `ReviewEvent`: accept/reject/unmatch, actor, time, reason, previous/next state; append-only revisions.
- Exceptions: missing on left/right, potential duplicate, amount/date/currency mismatch, ambiguous, extraction failure, excluded with reason, unresolved timing and balance differences.

The engine should take two normalized datasets plus configuration and return candidate groups, unmatched rows and checks. It must not import Streamlit, claim ORM entities, or OCR/LLM SDKs. DB, storage, adapters and UI live outside core. Use existing claim records through an adapter. Keep extraction service independent and extend schema for receipt/invoice/statement row evidence. Enforce uniqueness/idempotency for imports and match commits with transactions and constraints; repeated runs cannot consume already-confirmed records inadvertently. Corrected records trigger a new reviewed result.

### Project decision

| Option | Advantages | Drawbacks |
|---|---|---|
| Embed matching in current claim workflow | Fastest possible demo | Coupled to employee claims and one-record state; poor fit for bank/SOA; rework likely |
| Completely standalone new app from day one | Clear independent identity | Duplicates persistence, extraction UI and review functionality before validation |
| **Modular engine hosted in existing app initially** | Reuse extraction, database/test patterns and reviewer workflow; independent import API and profiles; later portable | Requires carefully enforced package boundaries | 

**Recommended:** between embedded and standalone. In this repository, keep a separate future `src/reconciliation/` domain with no claim dependency, a separate UI entry and adapters/repositories. A separate FastAPI wrapper in a future repo can host the same package; the expense application becomes a consumer. Extract into a distinct repository when a second independent workflow works with no claim-schema dependency and demand justifies separate release/operations. Build a multi-profile engine, not three separate agents. Use LangGraph only for durable orchestration if/when the flow needs it; functions and a batch state machine are sufficient for the matcher. Optional AI tools can ground exception summaries; deterministic constraints and humans retain decision authority.

### Hosting/build-vs-buy and rough cost framework

| Option | Components, data boundary | Effort / cost / governance |
|---|---|---|
| Local/self-host CPU matching + structured inputs | Python + local DB, CSV/XLSX, local native PDF parser; no external data transfer | Lowest setup for POC; no per-match model API fee. Illustrative 10k left / 10k right rows with 20 candidates each = 200k comparisons vs 100M all pairs. Measure wall time/memory; not a measured throughput claim. |
| **Hybrid (recommended)** | Existing extraction service for receipt and approved OCR fallback; local/controlled matching and review; provider-neutral adapter; native PDF first | Costs driven by pages, tokens and review effort rather than matching. Approve provider/region/retention before sending sensitive statements. Cache extraction versions; do not log raw account data to external traces. |
| Managed document extraction | Azure Layout/custom or suitable alternative; typed row extraction, validation, matcher remains local | [Azure pricing page](https://azure.microsoft.com/en-us/pricing/details/document-intelligence/) has per-usage tiers and regional filters; exact applicable contracted Malaysia/Asia-region rate not verified. Managed services still require Malaysian document validation. |
| Full managed reconciliation suite | BlackLine/Duco/Zoho/Xero/Medius as relevant, integrators, import/ERP setup | Fastest route when established business requirements are met; subscription/quote and onboarding cost; profile flexibility and residency/retention must be confirmed. Doesn't achieve portfolio engineering objective. |

For 1,000 PDF pages monthly, illustrative assumptions: 80% native PDF success, remaining 200 pages sent to OCR; at a hypothetical RM0.10/page (not a vendor quote), OCR = RM20, plus receipt extraction, LLM tokens, storage and labor. If all pages need OCR, RM100 at the same assumed rate. Matching CPU example: 10 runs × 5 minutes = 0.833 compute hours; at an illustrative RM1/hour, RM0.83 marginal compute, excluding always-on infrastructure, DB and operational labor. These are sensitivity examples, not measured costs. Actual model price, provider availability, token counts, latency and PDF fallback rates must be obtained from the approved deployment region and tests. For local laptop the marginal API charge can be zero for parsing/matching, but time and compute are not free.

Production requirements: authenticated roles and tenant/account isolation, least privilege, encryption, masking, retention/deletion, signed audit exports, retry/resume, versioned profile config, import integrity, monitoring/model drift, backups, access review and manual approval for high-risk or unresolved entries. No full card numbers or credentials are needed. No auto-posting/payments in POC. Apply an appropriate private data handling assessment before customer pilots.

## 7. POC experimental plan and handoff

### Prototype slices (time-boxed; provisional solo-engineer estimates)

| Milestone | Scope | Deliverable |
|---|---|---|
| M0: 1–2 days | Collect synthetic cases and authorized exports; map semantics and agree reviewer gates | Data contract, fixtures, expected matches, signed-off profile assumptions |
| M1: 3–5 days | Core structured import, rules baseline, fuzzy scoring, one-to-one assignment, exception output | Reusable Python engine + evaluation harness; all three profiles using CSV/XLSX |
| M2: 3–5 days | Source adapters and multi-page PDF/receipt extraction with provenance; compare native extraction and approved OCR on known layouts | Original-source previews, extraction metrics and integrity gates |
| M3: 3–5 days | Bounded group candidates, balance checks, review UI and audited export | One end-to-end runnable portfolio demo per profile, no ERP dependency |
| M4: 2–3 days | Compare candidates and failure slices on held-out examples, measure latency/manual effort, gather stakeholder feedback | Metric report, failure gallery, decision on package extraction and product wedge |

Estimated 12–20 focused engineering days (excluding stakeholder/data procurement, production security hardening and external approvals). If fewer data sources are available, prioritize fewer layout variants and honestly label synthetic-only demonstration. 

### Data/evaluation

- Minimum initial target: 100–300 records per side per profile and multiple statement periods, with a human-verified match-group label for each item where possible. Seek at least 1,000 labeled auto-eligible examples across the test phase before making a stronger auto-confirm assertion; small-sample confidence intervals must accompany results. Include both genuinely unmatched and correct matches. Synthetic data for unit tests and edge cases is not evidence of real performance.
- Split by complete batch/time period and hold out at least one bank/vendor layout where feasible. Never random-split candidate pairs from the same event across train/test; never leak verified joins/alias history from future periods. Tune rules and margins in validation, freeze before test. Evaluate both on manually verified normalized records (matching-only) and parsed documents (end-to-end).
- Edge cases: same date/amount/merchant repeated; amount signs, decimal separators, references with leading zero, OCR missing or duplicated page rows, truncated merchant, posting delay around cutoff, duplicate file imports; transfers, refunds, fees, partial payments, split expense, batch payment, multiple equal-sum combinations, AP credits/opening balances, unrelated vendor same invoice number, FX (review only), missing records on both sides and unsupported layouts.
- Measure exact record/group membership; group identification is correct only when all correct members and allocations match. Include amount and direction checks; 1:N and N:1 separate. Multiple plausible groups or incomplete extraction should abstain.

### Proposed go/no-go metrics (not promises)

| Metric | Definition | Initial gate |
|---|---|---|
| Candidate recall | True pairs/group members present after blocking / all true pairs/members | ≥98% on supported layouts and scope |
| Auto-confirm precision | Correct auto-confirmed exact groups / all auto-confirmed groups | ≥99% target, report confidence intervals and counts; no auto-confirm if sample inadequate |
| Correct suggestion coverage | Correct proposed exact groups / eligible true groups | ≥80% for 1:1 cases; grouped suggestions separately reported |
| Group top-k recall | True exact group present among top 3 proposed groups / eligible true group cases | ≥80% provisional; manual confirmation required |
| Extraction | Exact amount/date/sign/currency/reference fields and row recall against verified rows | ≥99% amount/sign accuracy and ≥98% row recall on supported layouts; document control failures routed to review |
| Allocation/balance integrity | Confirmed duplicate consumption, invalid sign/currency, invented adjustment or arithmetic failure | Zero; any violation blocks closing |
| Reviewer time | Timed completion using same paired cases manually vs POC | ≥40% median reduction while accuracy maintained; report number of reviewers and runs |
| Runtime / cost | Matching p95 for 1,000 records/side; document intake reported separately | ≤10 seconds CPU matching target on named hardware; no performance claim until measured |

Compare A0 vs A1 at fixed precision, then A2/A3 only if coverage gap warrants complexity. Also report unmatched row rate, review rate, false exclusions, amount-weighted error, count and value of residuals, per-profile precision and recall. Track false auto-confirmation separate from suggestions. A 99% point estimate with tiny denominators does not justify automated posting; POC can be fully review-first if reliability is insufficient.

### Example output (synthetic)

- Card: MYR 82.50 restaurant charge with receipt MYR 82.50 on preceding day, similar merchant and one eligible cardholder; suggested 1:1 with evidence. Another charge lacks a receipt; unresolved, not rejected as fraud.
- Bank: MYR 1,000 debit with same-account vouchers MYR 600 + MYR 400, matching remittance reference; propose 1:N. Two unrelated groups also total MYR 1,000: mark ambiguous and present alternatives rather than choosing by amount.
- SOA: Vendor A invoice INV-0105 MYR 550 and ledger INV-0105 MYR 550 matches. MYR 50 supplier credit note is missing in AP; report as unmatched movement rather than manufacture a journal to close the balance.

### Independence gate and next step

The engine is technically portable when all three adapters use the same core API and matching primitives with profile-specific configuration, no claim DB access from core, repeatable tests and auditable results. Product independence requires separate evidence: finance users can run it on their actual files without the expense app, total review time falls, export fits their workflow, customers see differentiated value over existing tools, and an approved deployment model is feasible. Start with a modular internal engine, then extract/package it if these gates support the direction. The next separate implementation request should specify: “Implement M0–M1 from the statement reconciliation research report, with the reusable engine and three structured-input profiles. Do not deploy or send data externally.” PDF work then follows after matching is measurable.

## Sources and research log

Local source inspection: expense-claim-agent README, database entities, shared schemas, claim validation, receipt extraction and duplicate check code, app tab structure, project dependencies; sibling document-info-extraction README, API/engine schemas and PDF utility. Read-only source inspection on 2026-12-21.

Primary online evidence links are adjacent to claims in Sections 2, 4 and 6. Key research references:
- Fellegi & Sunter (1969), mathematical linkage framework, contextualized by [U.S. Census working paper, 2014](https://www.census.gov/content/dam/Census/library/working-papers/2014/adrm/carra-wp-2014-01.pdf).
- [Optimization Routines for Enforcing One-to-One Matches in Record Linkage Problems (2019)](https://journal.r-project.org/articles/RJ-2019-008/index.html).
- [Li et al., Ditto (2020), arXiv:2004.00584](https://arxiv.org/abs/2004.00584).
- [Munoz, Jalili & Tafakori (2025), Journal of Finance and Data Science, 100170](https://doi.org/10.1016/j.jfds.2025.100170), Sections 4–5 and Table 2.
- [Subset Sum Matching Problem (2026)](https://journals.sagepub.com/doi/full/10.3233/FAIA250892), limited evidence retrieved.
- Official documentation: Oracle Fusion 26D rule types, Duco process and data preparation, Xero reconciliation, Microsoft bank statement v4.0 extraction, SciPy assignment, OR-Tools CP-SAT, Splink and RapidFuzz, pdfplumber. Checked 2026-12-21; pin and reverify package versions and model weights before implementation.

Queries (non-confidential): corporate card receipt matching reconciliation; bank to GL/cashbook transaction matching; supplier statement of account matching invoices payments credit notes; AutoCount Malaysia reconciliation; generic two-sided reconciliation platform; probabilistic record linkage Fellegi Sunter; financial reconciliation graph representation learning; one-to-one record linkage assignment; subset sum matching; RapidFuzz/Spl​ink/CP-SAT documentation and licensing; native PDF tables and Azure bank statement/layout extraction/pricing. No confidential source data in searches.
