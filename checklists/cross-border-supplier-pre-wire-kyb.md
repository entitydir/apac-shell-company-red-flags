# Cross-Border Supplier Pre-Wire KYB & Shell-Company Red-Flag Checklist

Use this checklist before wiring T/T deposits, issuing L/Cs, or onboarding suppliers registered in Hong Kong, Singapore, Taiwan, Japan, or offshore holding jurisdictions (BVI / Cayman / Bermuda).

---

## 1. Statutory ID & Check-Digit Verification (Minute 0–1)
- [ ] **Hong Kong 8-Digit BRN vs. Legacy CR No.**: Strip any `-000-MM-YY-X` certificate suffix and extract the leading **8-digit BRN** (Unique Business Identifier since Dec 2023). Verify online at [EntityDir ID Validator](https://entitydir.com/hk/tools/id-validator).
- [ ] **Singapore ACRA UEN**: Confirm valid 9-char or 10-char UEN (`YYYYNNNNNC` post-2009) and verify entity status is `Live Company` (not `Struck Off` or `In Liquidation`).
- [ ] **Taiwan 8-Digit GUI**: Run the **2023 Ministry of Finance Modulo-5** check-digit test (remembering the 7th-digit `7` edge rule) and inspect MOEA paid-in capital vs. order size.
- [ ] **Japan 13-Digit Corporate Number (JCN)**: Verify the leading **Modulo-9 check digit** against the National Tax Agency register.
- [ ] **US 9-Digit EIN**: Reject unassigned IRS campus prefixes (`00`, `07–09`, `17–19`, `28–29`, `49`, `69–70`, `78–79`, `89`, `96–97`).

## 2. Address Clustering & Virtual Secretarial Mills (Red Flags)
- [ ] **Room Co-Tenancy Count > 50**: A registered suite sharing 50–2,000+ entities in Mong Kok, Sheung Wan, Wan Chai, or Central is almost always a **TCSP secretarial office**, not a factory or warehouse.
- [ ] **Verify Resident TCSP Licence**: Using a TCSP secretarial office is legal under Cap. 615, **provided** the buyer independently verifies the supplier's real physical warehouse/office and matches beneficiary bank account name = statutory registered name.
- [ ] **Cross-Check Building Profile**: Look up the building hub at [https://entitydir.com/hk/buildings](https://entitydir.com/hk/buildings) (or [https://entitydir.com/sg/buildings](https://entitydir.com/sg/buildings)) to inspect how many independent units vs. mass suites operate inside that tower.

## 3. Court Writs, Insolvency Gazettes & Blacklists (Deal-Breakers)
- [ ] **Hong Kong High Court Winding-Up (`HCCW`) & ORO Lists**: Verify `0` compulsory winding-up petitions or creditor meetings ([Watchlist Hub](https://entitydir.com/hk/directory/winding-up-watchlist)).
- [ ] **Hong Kong SFC Alert List & Customs MSO**: Confirm unlicensed counterparties are not posing as licensed brokers or money changers ([SFC Hub](https://entitydir.com/hk/directory/sfc) / [MSO Hub](https://entitydir.com/hk/directory/mso)).
- [ ] **Japan Official Gazette (`Kanpo`) 90-Day Window**: Check whether a Japanese partner filed statutory dissolution (`解散`), capital reduction (`減資`), or bankruptcy notice in `Kanpo` (which the Cabinet Office hides from search after 90 days) ([Kanpo Hub](https://entitydir.com/jp/regulators/jp-kanpo)).
- [ ] **Mexico SAT Art. 69-B / CySEC Watchlists**: Screen Latin American / FX counterparties for blacklisted phantom invoicing (`EFOS`).

## 4. Positive Economic Substance Signals
- [ ] **Taiwan**: Free public board director & shareholding tables (MOEA GCIS + MOPS ticker).
- [ ] **Singapore**: GeBIZ government procurement tender awards (`sg_gebiz_contracts`) & statutory auditor firms.
- [ ] **Hong Kong**: Active financial/professional licences (SFC, Law Society, AFRC CPA, Customs MSO) and Innovation & Technology Commission grants (D-Biz).
- [ ] **US**: DOL Form 5500 plan participant headcount & OSHA establishment work-hours.

---

Automate up to 20 suppliers at once with traffic-light risk scoring at **[EntityDir Batch KYB Screener](https://entitydir.com/hk/tools/batch-kyb)**.
