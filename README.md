# GNB / AMC knowledge base

Everything learnt so far across Claude sessions on GNB Property's AMC CRM work: client-money reconciliation, the AMC finance audit, and data migrations from Alto and AgentOS. Kept here so Graphify can index it and recall it in any session.

Last updated: 29.12.2026 (rent guarantee report added; full sweep of all sessions was 22.12.2026).

## Standing rules (from the user)

- **Read only on every live CRM.** "You only have permission to read" (AgentOS, 17.12.2026). "You dont have rights to add anything on live crm" (21.12.2026). Covers AgentOS, Alto and every AMC board (luxe, LADI, any other). Only GET reads; a guard aborts and logs any other request. Never submit forms, run imports or switch settings (such as AMC utility types). Tell the user what to change instead.
- **The deliverable is files.** Migration packs and reports for the user to review and import themselves. AMC is written to only after the user signs off the mapping, and then by the user.
- **The user signs in themselves** (Browser pane / Edge window, including one-time codes). Claude reuses the session.
- **Sign-in folders are like passwords.** Browser profiles and session cookies stay outside OneDrive (e.g. `C:\Users\GNB - 0016\agentos-harvester-private`).
- **Dev boards first for anything that changes data.** Changes reach about 1,000 live agencies; no guessing.
- **Continuity.** The user expects work to carry on in any chat: keep memory, handover files and (from 22.12.2026) Graphify up to date after every session.
- **Use Graphify** for durable knowledge from 22.12.2026 onwards.

## Machine and folders

- Windows 10, user folder `C:\Users\GNB - 0016`. C: is nearly full; downloads pause under 3 GB free and OneDrive output folders are set to online-only.
- Projects live in `OneDrive - GNB TECH SOFTWARE SOLUTIONS PVT LTD\` (`agentos-harvester`, `alto-harvester`). Inputs often arrive in `Downloads\Telegram Desktop\`.

---

## 1. Leonards three-way reconciliation (Jun–Oct 2026)

Built 10.11.2026. Leonards is a letting agent on GNB CRM since 01.06.2026, migrated from Alto. Client contact Debbie; GNB contact Robin. The RICS auditor wants bank statement = bank reconciliation = client bank balance report, with no "difference" line, and an office ledger that is never negative.

- **Inputs** (Downloads): `Clientaccount{june,july,august,sept,october}26.csv` (bank), `leonards_CRM_bankstatements_2026-11-06_13-34-56.csv`, `leonards_CRM_Office Ledger_.csv`, `MANUAL SPREADSHEET - JUNE TO OCTOBER 2026.ods`, `Leonards_TrialBalance_06.11.2026.csv` (format only), `leonards email.txt`.
- **Output**: `Downloads\Leonards Reconciliation Jun-Oct 2026\` — `Leonards_ThreeWay_Reconciliation_Jun-Oct_2026.xlsx`, v2 pools workbook, `HANDOVER - Leonards reconciliation.md`, `scripts/`.
- **Results**: bank = CRM cash book = allocated at every month end. Opening 31.05 £249,243.00; 30.06 £249,180.57; 31.07 £255,172.26; 31.08 £274,272.87; 30.09 £285,272.33; 31.10 £302,686.73. All 3,017 bank lines agree to CRM (one payment + reversal on bank only; 21 date differences within the month).
- **Office ledger**: manual pool £570 / £2,010 / £4,449.36 (manual sheet says £3,519.36, closed 28/08) / £2,550 / £1,170. CRM office ledger is wrong because of (1) 20 "Amount return to Client A/C" debits, £17,200.71, with no bank movement (deposit releases); (2) opening £27,594.61 = £19,558.40 Alto payments cleared 01.06 + £8,036.21 manual b/f; (3) £7,133.11 tenant money inside it (£2,994.21 H/D & rents b/f + £4,318.90 receipt 03.06 coded "Survey Money" − £180 Copeland) = CRM "Unreconciled receipts".
- **Method**: each CRM bank row is assigned to one pool so the total ties by construction. Deposits = RECEIVED FROM CLIENT A/C + Offer Deposit − releases. Property funds = the rest, per property.
- **Pool split v2**: nine trial-balance pools from dev board `leonards.devs.gnbproperty.com` trial_balance_v2 (start 01.01.1900, end = month end; `load_trial_balance_report_v2.php` balance_type 1–15), saved in `scripts/dev_pools.txt`. Dev bank = live at 30.06, then £50/£100/£150/£150 lower. Pools don't equal bank; the gap is itemised per property in two lines. Harvest via detached async JS writing to `window`, then poll.
- **Open**: review the two per-property gap lines; make-up of £4,318.90; 17 overdrawn properties at 31.10 (£9,349.30); 8 landlord payments with no property (£19,945.28); no November or deposit-account bank statement; month-end locking is a CRM feature request.

## 2. AMC finance module audit (started 21.12.2026)

Goal: every money in/out path in AMC is a proper transaction type (no client workaround entries) and the Accounts Total Report ties to the bank for every agency. Findings go to the developer as one fix prompt per issue.

- **Plan** (`AMC_Finance_Audit_Plan.md`): phase 0 baseline dev change status (Changes 20–42, EFT fix); 1 money-movement register from code/schema; 2 classify Costello / SLD / Leonards / Mico workarounds; 3 read-only SQL invariants across agencies; 4 one prompt per fix; 5 dev proof on 4+ boards; 6 agency-approved historical clean-up.
- **Sources**: `Downloads/cmp-costello-sld-bank-reconciliation-handover-12nov.md`, `Downloads/eft_bacs_fix.md`, `claude memory/corpus` (`handovers/HANDOVER_cmp_trial_balance_27oct.md`, `knowledge/DEV_PROMPT_*`), `Client_account_findings_*` workbooks, skill `amc-client-money-dated-reporting`.
- **Property-to-property transfer**: Finance > `amount_transfers_property.php` → `update_property_transfer_amount.php`; delete via `delete_property_trans_amount.php` on the receiving side only. Test property 689 "2 TEST-AUDIT Street" on Costello dev. D2 passed (both sides delete together); D1 over-balance accepted (Critical), reverted. H1 skipped by the user.
- **Round 4 (21.12)**: receipt reversal. Unreconciled: only the agency sweep is reversed; contractor/landlord payments stay. All reconciled: receipt still deletes, reconciled agency transfer silently kept. User rule: a reversal must cascade, or be blocked with "reconciled" (spec 9m). Agency transfer delete = pass. Receipt ref LR1057303 reused 3x.
- **Round 5 (22.12)**: user OK'd dummy bank details on TEST-AUDIT contractor (id 23115) + £1 office ledger test (done, deleted). EFT race-safe; no void for a processed BACS batch. Reconciled office ledger entry is editable (Critical). Unpaid invoice hidden from payables + trial balance when the property is short. Server date lags UK after midnight. EFT queue is one session per board. Office ledger entries are board-wide, so they need a yes first. **Open**: a real £0.77 landlord payment was unreconciled at 14:16 21.12 during the G1 import test, not restored, awaiting the user's decision.
- **Sales / guaranteed rent**: not testable on Costello dev (no sales categories; edit_property save on 689 refused). Spec 9p. On **tetra dev**: sales receipt into client account invisible on trial balance (Critical); GR landlord paid from client account with property at 0 (Critical); GR schedule inflates client money held. Test records 916, 917 + TEST-AUDIT vendor/solicitor/GR landlord contacts.
- **Round 6 (22.12, tetra dev)**: user expects every money action tested without being listed; inventory of 194 data-changing endpoints done from page code; untested list in results file "Round 6". New Critical: Delete fee on landlord statement deletes a reconciled contractor payment; retention adds phantom cash with no limit; landlord advance payment can come from the deposit account; Add Credit can come from the deposit account. Add Credit and retention have no reversal. Tetra 917 now carries non-removable test entries.

## 3. Alto → AMC harvester (started 17.12.2026)

Folder: `OneDrive - GNB TECH SOFTWARE SOLUTIONS PVT LTD\alto-harvester` (README.md, REQUIREMENTS.md, FINANCE_MAPPING.md, harvest.py, mapping.py, finance.py). Requirements from a Teams recording with Madhan Manohar, 17.12.2026.

- **Scope**: for every property in the Alto "Current Stock Active" export (278 properties, `Telegram Desktop\Current Stock Active - 202611181146.xlsm`, column A = Alto ID, last 5 rows are a footer) harvest certificate dates (Management → Dates: Active + Completed) and files (Media → Other Files), split current vs historic, compare with AMC → property → Compliance Certificates (`add_utility_certificates.php`). AMC site used: `luxe.gnbproperty.com`.
- **Alto internals**: one navigation to `#properties/{id}/media` loads Dates rows (`tr.management-date`, `data-subtypeid` 2 Gas Safe, 11 PAT, 12 Fixed Wire/EICR, 13 EPC, 18 Selective License) and files (`li.file`, `data-url=/Document/GetMedia/{id}`). Alto uses POST for reads, so the guard allowlists read endpoints (`Get…`, `Main`, `Entry`). Media page "will be retired soon" — selectors may break.
- **Type mapping**: Gas Safe(2)→Gas Certificate(1); Fixed Wire(12)→EICR(12); EPC(13)→EPC(4); PAT(11)→PAT test(2); Selective License(18)→Selective License(24). Placeholder dates like Gas 20/08/2999 mean "no gas" — do not import.
- **Matching**: AMC stores no Alto refs, so match by address (exact, else house/flat numbers + postcode). File dates from file name, else earliest date in a text PDF.
- **Output**: `alto_amc_mapping.xlsx`, `FULL_LIST.md`, `amc_upload/<ref> <address>/<type>/CURRENT - … / HISTORIC <year> - …` (hard links).
- **Money (FINANCE_MAPPING.md)**: Alto transactions mapped to AMC landlord / tenant / agency / contractor statements. Cut-over 16.11.2026 (AMC took over client money); Alto keeps raising rent after it, showing false arrears (£3,500 on Kundra Court Apt 21). Alto records commission/contractor costs gross; AMC splits net + VAT (20% on commission; contractor VAT only if registered). Contractors matched by name to AMC's 59 suppliers. Usual migration = closing balances at cut-over + history file.

## 4. AgentOS → AMC harvester (started 17.12.2026)

Folder: `OneDrive - GNB TECH SOFTWARE SOLUTIONS PVT LTD\agentos-harvester` (README.md, FINDINGS.md, agentos.py, report.py, migration.py, audit.py, amc_module_fields.json). Sign-in kept in `C:\Users\GNB - 0016\agentos-harvester-private\browser-profile`. Needs `../alto-harvester` next to it.

- **Client is LADI, not Luxe** (user, 21.12.2026). Read LADI's dev AMC only: `https://ladi.devs.gnbproperty.com/admin` (22.12.2026, "use devs to read"). Matched 579 of 1,080 properties. LADI already has Legionella (6), Emergency Lighting (13), HMO (19), Asbestos (29) on; report.py CERT_TYPES remapped (selective licence → Property License 16, asbestos → 29, portable appliance → 30). Earlier luxe matching gave 0 matches and is obsolete.
- **AgentOS**: `login.agentos.com/rooftop`, branches Beech and Taplin + Mansfield Woodhouse. All reads are GET JSON: `/rooftop/{Entity}/Query?showArchived=true`, children via `parentOID`, full record via `/{Entity}/Index?OID=`, files via `/Document/Read?OID=`. Reports and the Accounts ledger grid (FinanceEntry) are POST, so not used.
- **Counts**: 1,080 properties, 74 blocks, 5,965 tenancies (~3,900 Closed), 7,594 tenants, 294 landlords, 334 contractors, certificates 2,128 incl. retired, inspections 1,002, staff 159, reminders 1,127, maintenance jobs 20,271, applicants 11,053 (read by name letters past the 10,000 cap), keys 10,201 / bunches 4,564, 83 e-sign envelopes.
- **Target template**: `Downloads\Telegram Desktop\Analysis_Report.V1.xlsx` — 41 modules GNB imports into AMC ("Analysis Report") and AMC fields per module ("Lists_Clean"); "Agility Accommodation" sheet is an earlier AgentOS export of the same agency showing what was missed then (media, letting notes, viewings, offers, audit trail, communications). Build one file per module in that order with those field names, plus a filled Analysis Report.
- **Migration pack** (`output/migration_pack/AgentOS_to_AMC_migration.xlsx`): landlords, properties, tenancies, tenants, contractors, certificates, opening balances (cut-over date to agree), other documents, notes & communications (full email/SMS text in CSV), appointments, checklists, key movements, addresses, AML/ID, maintenance jobs, rooms, balances, applicants, reminders, inspections, other tabs. `files/` sorted per property and person (hard links), photos full size. Email attachments not downloaded.

---

## 5. Who and where

- **User:** Robin (Edward Paul Robinson), product & operations at GNB Property, Chennai. AMC = Agency Management Console, CRM for ~1,000 UK letting/estate agencies; partner/public name Acquaint Cloud. His corrections about AMC have always been right — treat them as authoritative. Style: to the point, tables and bullets.
- **Team:** Alfiya, Arindam, Chandra, Madhan Manohar, Meena, Mikael (AM, QA), Naveen, Nishandh, Peter, Prasanth, Saby (team lead/SME), Sajith, Suhail.
- **Boards:** production `<agency>.gnbproperty.com/admin`, dev `<agency>.devs.gnbproperty.com/admin`. Dev boards used: tetra, costello, leonards, lrss, ladi, cribs, addison, ad2, mrc, g8property, dave, luxe.
- **Knowledge on disk:** `C:\Users\GNB - 0016\claude memory\corpus` (handovers, knowledge, code, skills) and handovers in Downloads.

## 6. Client-money rules (apply to every report)

- `pot(D) = Σ dated state changes WHERE date <= D`. No snapshots in dated reports; test at today / past month end / before any data.
- Zero tolerance; never adjust to pass; negatives gross, never netted or floored; residual reported, never hidden.
- No client PII in deliverables; UK locale; formula-driven workbooks; don't "fix" configured settings; deleting live client-money records needs Robin's sign-off; label coverage and derivation on every figure.
- Accounts Total Report: Property Balance is the parent (Landlord/Agency/Contractor are inside it); expected bank = Property + Unallocated + Tenant + Offer Progression + Float; never use the Total column; DPS deposits excluded. The CRM reconciliation flag is the only authority; matching only proposes.

## 7. Client-money projects

- **CMP report engine** (Sep 2026, LRSS dev) — trial balance, client account report, discrepancy schedule for any client at any date. Handovers CMP_project_handover.md, CMP_reporting_handover.md.
- **Trial balance v2 Changes 1–42** (Oct 2026, HANDOVER_cmp_trial_balance_29oct.md). Writable: trial_balance_v2.php, load_trial_balance_report_v2.php (+ date-filter only in office_ledger.php, expenses_report.php, include_deposit_report.php); clients_account_report_v3.php not authorised. Deposit status 0–5 (Pending, Received, Transferred, Return initiated, Transfer To Letting, Settled).
- **Trial balance performance** (cribs dev, Dec 2026): 120s proxy timeouts; N+1 fixed; first-line log, SHOW FULL PROCESSLIST, KILL QUERY only on SELECTs > 300s after Robin approves the list; nginx 300s not 0.
- **Costello / SLD** (12nov handover): Costello period 30.04–29.10.2026 only; pending £39,537.01 vs CRM £21,947.84, £17,589.17 unexplained; £16,744.90 pre-period ownership open.
- **Light Intervention** monthly tool (May 2025–Jul 2026): legally sensitive, never say "court"; derive from dated property statements; Bengough £750 retained per property; need real Barclays statement.
- **LRSS variance tool v10** and **Statement Reconciler v3.22**: one portfolio per run, same-moment exports, regression-test on real files, never rebuild from memory.
- **EFT/BACS fix** (addison dev): `Downloads\eft_bacs_fix.md` — atomic pay + BACS flag, already-paid items flagged for BACS, sort-code cleaning, read-only clean-up query.
- **Finance audit later round** (Costello 688): NRL refund with no tax withheld accepted (Critical, spec 9t); totals 30 Critical / 29 High / 18 Medium.
- **Rent period check:** SELECT-only prompt flags too few/too many days and duplicates (e.g. R197050, 51 days on monthly).

## 8. Sales

- **Sales Progression v2 + Sale Pipeline** (spec v121): pipeline = Under Offer, SSTC, Exchanged only; Completed leaves pipeline; portal push user-confirmed; conditional milestones (probate, management pack, survey); cash hides mortgage milestones; health Overdue / Needs Attention (14 days) / On Track; "Vendor" not "Seller"; Memorandum of Sale separate from Generate Letter; Funding type on Add Offer; Robin's milestone order corrections.
- **Automation regression** (tetra, 08.12.2026): 12 pass / 5 fail — unreviewed sales chased, wrong chase counts, exchanged sales chased, no weekly updates; receivables #16692–#16695 need voiding.
- **Full QA** (22.12.2026): artifact "Tetra sales module – QA test report", 70 items in Missing / Built-not-working / Bugs, each Where / Steps / Expected / Actual.
- **Progression redesign** (mrc dev): favourite variation 4 "workflow" stage map; **Smart offer progression prototype** artifact turns a client checklist into checks, diary tasks and automations.

## 9. Prototypes and other work

- **RRA Phase 2 / PRS Database:** `Downloads\AMC RRA Phase 2\` prototype (20 tests) + report; reuses Country, Council, Property Type, Tenure, Bills included, Bulk Emails; adds landlord DOB/address, acting-under-capacity, licences, registrations, ombudsman complaints; draft regs, regional opening 15.12.2026 → 15.09.2027.
- **Design rule:** replicate real AMC pages page by page, AMC CSS/classes, tag NEW/EXTENDED/EXISTING, no AI slop.
- **Stationery & Branding setting** (tetra): website + logo → invoices, statements, documents, reports; window cards/brochures excluded; email signatures (image or branded).
- **Property onboarding** v9/v10, **Inspections** v2 (Saby; never auto-merge legacy duplicates), **PropCare** portals, **KPI Reporting Centre** (g8property; never delete files; fixed md5 on kpi_performance_report.php), **Development Pipeline** app, **Template Auto-Builder** (Scan mode).
- **Reviews:** CalendarAPI (rotate leaked .env secrets; launch one-way sync); **AMC ticket report** for head of ops; **Acquaint Cloud Integrations PDF**.
- **Reports for developers:** only bugs and not-built items.

## 10. Rent guarantee report (29.12.2026)

Prototype from a client's mock-up, read only from the xchange and upper dev boards: `Downloads\rent-guarantee-report\index.html` (Report, Scheduled Receivables, Payables to Landlords and Build notes), with `HANDOVER.md` beside it. All figures are dev board figures to 29.12.2026; check live before raising with a client.

- **How guaranteed rent works:** Edit property holds Guarantee Rent, amount, frequency and payment day. It creates RG rows on the landlord statement, where landlord-borne expenses are deducted. The property ledger shows the money actually paid.
- **Agency income (Robin's decision):** rent received + other money in + the agency's own charges to the landlord − guaranteed rent due − expenses the agency pays. Jobs the landlord pays for count neither way. VAT on the rent is not income: show rent without it, and show the VAT separately as "not included" with what it is for. Money moved to the agency is neither a cost nor the income figure. Do not add "Agency Commission" rows: they are already in the gap between the landlord charge and the job cost.
- **Other decisions:** return = agency income ÷ guaranteed rent for now (it is not a true yield; the client's 6.22% formula is unknown). Opens on money received. Guaranteed rent counts in full on its due date. Occupancy rate covers every property on guaranteed rent, not only HMO: count rooms if set up, otherwise the property is one unit. New reports follow the KPI dashboard style.
- **Scheduled Receivables:** add a guaranteed rent filter (All, Guaranteed, Not guaranteed) and link it to the report both ways. The guaranteed rent is owed to the landlord, so it is shown beside the rent and never added to the receivables total. The page loads 100 rows at a time, so read every page.
- **Payables to Landlords:** same filter, with each guaranteed rent shown as paid, part paid, late or not created on AMC. On xchange dev this page and Payables to Contractor open blank; Payable to Landlord - Consolidated works, but it nets all of a landlord's properties, so its amount can be lower than one property's own statement.
- **Agency statement fault:** it credits all rent and never takes off the guaranteed rent. GNB will correct it.
- **Too much moved to the agency:** 29 of 105 guaranteed properties. The property list and amounts are in Build notes.
- **Current report faults:** transfers to the agency counted as spending; property search ignored; ended tenancy loses its room; no receipt dates; supplier and transaction number blank; expenses marked Paid can be missing from the ledger.

## Open decisions / to-dos

- Leonards: items listed in section 1.
- Finance audit: £0.77 landlord payment restore decision; remaining Round 6 untested endpoints; fix-prompt specs (9m, 9p, …).
- Alto: cut-over and VAT rules sign-off before any money is loaded.
- AgentOS/LADI: cut-over date for opening balances; user to import the pack.
- Rent guarantee report: client's yield formula; check the 29 over-moved properties on the live boards; data queries in Build notes.
