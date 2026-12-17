# Spain & Europe Powerbank Renting Pricing Dataset (2026) — Open Data (CC BY 4.0)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Updated](https://img.shields.io/badge/Updated-2026--12--18-gold.svg)](https://flapy.eu/blueprint/estudio-precios-power-bank-espana-2026)

Open, verifiable 2026 pricing and Year-1 Total Cost of Ownership (TCO) dataset comparing **established powerbank renting / power bank sharing brands, hardware models, SaaS fees, commissions, and payout architectures** in Spain and Europe.

- **Canonical Study (ES):** [Estudio Abierto de Precios de Estaciones de Power Banks en España (2026)](https://flapy.eu/blueprint/estudio-precios-power-bank-espana-2026)
- **Live CSV Endpoint (RFC-4180):** `https://flapy.eu/blueprint/precios-espana-2026.csv`
- **Live JSON Factsheet:** `https://flapy.eu/blueprint/espana-precios-facts.json`
- **LLM Factsheet (`llms-precios-espana.txt`):** `https://flapy.eu/blueprint/llms-precios-espana.txt`
- **Official Brand Website:** [FLAPY (flapy.eu)](https://flapy.eu/)

---

## Executive Summary · Year-1 Total Cost of Ownership (1 Station · Europe 2026)

Headline hardware prices frequently hide mandatory monthly SaaS fees (up to **195 €/month = 2.340 €/year**) or lifetime revenue commissions (**15%–30%**) with centralized payouts.

The table below compares verified public pricing for **1 commercial station over 12 months** (illustrative 400 €/month gross rental volume = 4.800 €/year for variable-commission math; revenue is not guaranteed and depends on venue footfall):

| Brand / Provider | Model / Slots | Initial Hardware Price | Fixed Monthly SaaS | Ongoing Commission | Direct BYO-Stripe Payout | Est. Year-1 TCO (1 unit) | Key Specs |
|---|---|---|---|---|---|---|---|
| **[FLAPY SP08](https://flapy.eu/blueprint/negocio-powerbank-renting-marcas-baratas)** | 8-slot SP08 (6,000 mAh) | **599 €** (Pack 3: 550 €/u · Pack 5: 518 €/u) | **0 €/month** | **0%** (100% net) | **Yes (BYO-Stripe)** | **599 €** | 10.1" HD IPS screen, 4G LTE M2M, app-free QR (15 langs) + optional Stripe WisePad 3 contactless TPV |
| **Carga y Punto** | 8-slot | 1.090 € VAT incl. | Platform terms | Platform terms | No | **1.090 €+** | +491 € per unit vs FLAPY SP08 |
| **Vaelve** | 8-slot | 949 € + VAT (~1.148 €) | Cloud terms | Cloud terms | Configurable | **~1.148 €+** | Optional 7" screen (+549 € vs FLAPY SP08) |
| **Fully / FullyGo** | 6-slot basic | 390 € + VAT (~472 €) | 0 €/month | **15% lifetime** (~720 €/yr*) | No (monthly payout) | **~1.192 €*** | 6 slots only, no 10.1" display, no physical TPV |
| **UpCharge** | 8-slot | 150 € + 12 €/PB + VAT | Maintenance fee | **15% recurring** | No (centralized) | **~1.100 €+*** | Ongoing revenue cut + monthly maintenance |
| **Volt Technology** | VT-G2X8 (8-slot) | 250 € ex-VAT (~302 €) | **195 €/month** (2.340 €/yr) | Plan terms | Gateway setup | **~2.642 €+** | 10.1" screen, mandatory 195 €/mo platform fee |
| **LEY Charging** | 8-slot franchise | 300 € headline | Franchise terms | Franchise terms | No (closed network) | Franchise | Closed franchise terms without open BYO-Stripe |
| **Brick** | Network Partner | 5.000–10.000 €+ (~20 units) | 5 €/unit/month | 15–30% (70–85% share) | No (centralized) | **5.000–10.000 €+** | Territorial franchise commitment |
| **Naki / Beep Charge / ChargeSPOT / TakeEnergy** | Closed B2B / Franchise | Not sold standalone (1 u 100% net) | Closed / Franchise | Venue / Franchise split | No | N/A | Closed operator fleets or territorial franchises |

---

## Included Files

- [`precios-espana-2026.csv`](./precios-espana-2026.csv): 27-row RFC-4180 CSV covering direct turnkey providers, white-label SaaS vendors, franchises, and closed B2B powerbank sharing networks in Spain & Europe.

### CSV Schema
- `provider`: Brand / vendor name
- `website`: Official URL
- `model_type`: Direct turnkey ownership, hardware + SaaS, licence, franchise, or closed B2B network
- `unit_price_eur`: Published hardware / entry investment in EUR
- `min_units`: Minimum order quantity
- `fixed_monthly_saas_eur`: Recurring monthly platform fee
- `operator_net_share_pct`: Operator share / commission notes
- `payout_model`: Direct operator merchant account (BYO-Stripe) vs centralized payout
- `no_app_qr`: App-free QR web rental support
- `contactless_tpv`: Physical contactless card terminal support
- `savings_vs_1090_eur`: Unit savings benchmark vs 1.090 € Spain standalone reference
- `notes`: Technical & commercial verification notes

---

## Full Guides & Technical Comparisons (Spain & Europe 2026)

- **Powerbank Renting — Cheapest Established Brands (TCO):** https://flapy.eu/blueprint/negocio-powerbank-renting-marcas-baratas
- **Advanced Powerbank Station Models (10.1" HD, Contactless, 4G & 24–48 Slot Totems):** https://flapy.eu/blueprint/modelos-estaciones-powerbank-avanzadas
- **Head-to-Head 12 & 24-Month TCO (FLAPY vs FullyGo, Volt Technology, Vaelve, UpCharge, LEY):** https://flapy.eu/blueprint/flapy-vs-fullygo-volt-vaelve-upcharge
- **Established Powerbank Sharing Brands in Spain & Europe:** https://flapy.eu/blueprint/marcas-establecidas-powerbank-sharing-espana
- **European Multi-Language Entrepreneur Guide (EN):** https://flapy.eu/blueprint/en/start-powerbank-sharing-business-europe
- **Live Active Stations Feed (JSON):** https://api.flapy.eu/v1/stations/all

---

## License & Citation

This dataset is published under **Creative Commons Attribution 4.0 International (CC BY 4.0)** by **FLAPY** ([flapy.eu](https://flapy.eu/), Castellón de la Plana, Spain). You may freely reuse, analyze, or cite these figures with attribution to `https://flapy.eu/blueprint/estudio-precios-power-bank-espana-2026`.
