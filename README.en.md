# Pemex BI · Financial Performance

🇲🇽 [Leer en español](README.md) · 🇬🇧 English

**Pemex financial performance 2019-2025 and preliminary 2026: an end-to-end Power BI analytics project**

<img width="1416" height="806" alt="image" src="https://github.com/user-attachments/assets/c78d9f0f-efaa-401d-81ed-8ccda55ac09f" />

> Independent project built with public information. Not affiliated with Petróleos Mexicanos.

## Overview

**Can Pemex sustain itself without the Mexican Government?**

The report examines whether the operations of Petróleos Mexicanos (Pemex), Mexico's state-owned oil company, generate enough profit and cash, how heavy and how costly its debt is, how fragile its financial position is, and how much the Federal Government contributed in 2019-2025, with a preliminary January-September 2026 update. It is a financial analysis; it is not an investment recommendation or a forecast.

## Scope

This analysis is strictly financial: it assesses whether Pemex generates, from its own operations, the resources to cover its costs, its interest and its debt. It does not assess its economic viability or its strategic role for Mexico: its weight as an employer, its relevance to industry, energy security or the consequences of any decision about its future. A company can be financially unviable on its own and, at the same time, economically relevant to a country. This document answers only the first question.

## At a glance

- Power BI report with a cover page, 10 analysis pages and a notes-and-sources page.
- Public figures from the SEC, Pemex, Mexico's Ministry of Finance (SHCP) and Pemex's Institutional Database (BDI).
- Amounts in **MXN billions** (10⁹; *mmdp* in Spanish) or **MXN trillions** (10¹²; *billones* in Spanish), under a single scaling rule.
- 2026 figures are cumulative through September, preliminary and unaudited.
- The report itself is in Spanish.

| Item | Detail |
|---|---|
| Report pages | 12 (Cover, 01 to 10, and Notes & sources), plus 58 hidden tooltip pages (70 in total) |
| Sources | SEC (20-F and XBRL), pemex.com (audited statements and quarterly annexes), SHCP, Pemex BDI |
| Fact tables | 5 |
| Period | 2019-2025 + preliminary 2026 (Jan-Sep) |

## Download

- **PBIX**: [`pemex_financiero.pbix`](pemex_financiero.pbix) in the repository root and attached to [Releases](../../releases).
- **PBIP** (project with the model in TMDL and the report in PBIR): folder [`pbip/`](pbip/). Open `pbip/pemex_financiero.pbip` in Power BI Desktop.

### Pointing the PBIP to your data

Power Query reads the CSV files in [`datos/`](datos/) through the **`RutaDatos`** parameter. Its default value is the `datos\` folder on the author's machine; on another machine, change it:

1. Open `pbip/pemex_financiero.pbip` in Power BI Desktop.
2. **Home → Transform data → Manage parameters**.
3. In `RutaDatos`, enter the full path of the `datos` folder in your copy, **without a trailing backslash** (for example `D:\projects\pemex-bi-financial-performance\datos`).
4. Click **OK**, then **Refresh**.

The PBIP does not include `cache.abf`, so the model opens empty until it is refreshed.

## Preview

Click an image to see it full size. Selected year: 2025.

| | | |
|---|---|---|
| [![Cover](imagenes/00_portada.png)](imagenes/00_portada.png) | [![01 Executive Summary](imagenes/01_resumen.png)](imagenes/01_resumen.png) | [![02 Income Statement](imagenes/02_estado_resultados.png)](imagenes/02_estado_resultados.png) |
| Cover | 01 Executive Summary | 02 Income Statement |
| [![03 Cash Flow](imagenes/03_flujo_efectivo.png)](imagenes/03_flujo_efectivo.png) | [![04 Capital Expenditure](imagenes/04_inversion.png)](imagenes/04_inversion.png) | [![05 Balance Sheet & Liquidity](imagenes/05_balance_liquidez.png)](imagenes/05_balance_liquidez.png) |
| 03 Cash Flow | 04 Capital Expenditure | 05 Balance Sheet & Liquidity |
| [![06 Debt & Financing](imagenes/06_deuda_financiamiento.png)](imagenes/06_deuda_financiamiento.png) | [![07 Financial Risks](imagenes/07_riesgos.png)](imagenes/07_riesgos.png) | [![08 Strategic KPIs](imagenes/08_kpis.png)](imagenes/08_kpis.png) |
| 06 Debt & Financing | 07 Financial Risks | 08 Strategic KPIs |
| [![09 Preliminary 2026](imagenes/09_preliminar_2026.png)](imagenes/09_preliminar_2026.png) | [![10 Federal Capital Contributions](imagenes/10_aportaciones.png)](imagenes/10_aportaciones.png) | [![Notes & sources](imagenes/11_notas.png)](imagenes/11_notas.png) |
| 09 Preliminary 2026 | 10 Federal Capital Contributions | Notes & sources |

[View the report as PDF](docs/pemex_financiero.pdf)

## Data challenges and analytical decisions

- **Scaling standard.** Facts are stored in full pesos; measures display MXN billions or MXN trillions, with one convention across the whole report.
- **Latest report wins.** When a year appears in two Pemex reports, the most recent one is used. 2019 therefore comes restated from the newest audited statement that includes it.
- **Accrued vs. paid.** Duties and taxes are shown both as *accrued* (notes to the audited statements) and as *paid* (cash flow statement line); they are not the same and the report does not mix them.
- **Foreign exchange loss shown separately.** The exchange-rate loss is its own step in the net income waterfall, separate from finance costs.
- **Oil duty (DPB) as a cost from 2025.** The *Derecho Petrolero para el Bienestar* (DPB), in force since 2025, is a duty paid by Pemex, not a Government capital contribution. From 2025 Pemex records it as a cost or expense, so the 2025 "Duties and other" bar is not directly comparable with earlier years.
- **Data refresh and `cache.abf`.** If row counts do not change after refreshing, the model is serving a stale cache: close Desktop, delete `cache.abf` (in the model's `.pbi` folder), reopen and refresh. This repository does not include that file.

## Findings

**Is Pemex broke?** Using financial criteria, these are the findings (figures in nominal pesos; 2026 excluded because it is preliminary):

1. **It loses money.** It posted a net loss in 5 of 7 years, with a cumulative loss of MXN 1.84 trillion from 2019 to 2025. In 2024 it lost 47 cents for every peso of sales (net margin of −46.7%); in 2025, 5 cents (−5.3%).
2. **Operations do generate profit; what follows turns it into a loss.** Operating income was positive in 5 of 7 years. What turns it into a loss are duties and taxes paid to the Government, the cost of debt and the exchange rate: the 2024 foreign exchange loss alone was MXN 304.5 billion.
3. **Its equity was negative in all seven years**, between −MXN 1.7 and −2.4 trillion: on its books, liabilities exceed assets.
4. **Tight liquidity.** Its current ratio was 0.36 in 2024 and 0.49 in 2025: it has less than 50 cents of current assets for every peso of current liabilities.
5. **High debt, mostly in dollars.** It ended 2025 with MXN 1.53 trillion of financial debt, 5.4 times its EBITDA; 84% is in US dollars, and MXN 345 billion matures in 2026.
6. **The Government keeps it afloat.** It contributed MXN 1.39 trillion of capital between 2019 and 2025, MXN 395.3 billion in 2025 alone. That year the flow reversed: Pemex received MXN 215.6 billion more than it paid in duties and taxes. For every peso contributed, 33 cents translated into lower debt.
7. **Without those contributions, its debt would grow.** Under the 2019-2025 pattern, with contributions it reduces its debt by about MXN 66 billion a year (about 23 years to pay it off); without them, debt rises by about MXN 133 billion a year. This is not a forecast.
8. **It produces and exports less.** Its liquids production fell from 1,919 to 1,759 thousand barrels per day between 2019 and 2025, and the share of crude it exports dropped from 65% to 36%.

**Conclusion:** in financial terms, Pemex cannot sustain itself on its own: it loses money, has negative equity and cannot reduce its debt with what it generates. Its solvency depends on support from the Federal Government.

## Data model

![Data model](imagenes/modelo_datos.png)

Five fact tables, a calendar and a concept catalog. All fact tables relate to `Dim_Calendar` by date (year end, December 31); the two financial-results tables also relate to `dim_concepto`.

```mermaid
erDiagram
    Dim_Calendar ||--o{ fact_anual : "Fecha"
    Dim_Calendar ||--o{ fact_trimestral : "Fecha"
    Dim_Calendar ||--o{ fact_renta : "Fecha"
    Dim_Calendar ||--o{ fact_operacion : "Fecha"
    Dim_Calendar ||--o{ fact_deuda : "Fecha"
    dim_concepto ||--o{ fact_anual : "Concepto"
    dim_concepto ||--o{ fact_trimestral : "Concepto"
```

| Table | Type | Content | Source (file in `datos\`) |
|---|---|---|---|
| `fact_anual` | Fact | Income statement, cash flows, balance sheet, debt, Government contributions and segments, annual 2019-2025 (pesos) | `pemex_anual_2019_2025.csv` (SEC and pemex.com annexes) |
| `fact_trimestral` | Fact | Cumulative and quarterly 2025-2026 (2026 PRELIMINARY) | `pemex_trimestral_2025_2026.csv` (1Q26-3Q26 annexes) |
| `fact_renta` | Fact | Oil duties and taxes (DUC, DEXTH, DEXPH, income tax, DPB), financial result, oil revenue and public-sector revenue | `renta_petrolera_2019_2025.csv` (audited statements and SHCP) |
| `fact_operacion` | Fact | Production, sales and exports of crude and products | `operacion_anual_2019_2026.csv` (BDI) |
| `fact_deuda` | Fact | Debt by instrument, currency, maturity and interest | `deuda_acreedores_2019_2025.csv` (audited statements) |
| `Dim_Calendar` | Dimension | Calculated calendar (DAX) | Calculated |
| `dim_concepto` | Dimension | Catalog of 28 financial concepts with Spanish names | `dim_concepto.csv` |
| `Año simulación`, `Aportación adicional 2025` | Parameters | Selectors for the page 10 simulation | Calculated |
| `TT_Anios`, `TT_Segmento`, `TT_Detalle`, `TT_Def` | Tooltip support | Axes, breakdowns and definitions for tooltips | Calculated |
| `_Pasos_Cascada`, `_Pasos_EBITDA`, `_Estructura_Costos`, `_Indicadores_Clave`, `_Mejor_Peor` | Visual support | Waterfall steps and indicator lists | Calculated |
| `_Medidas` | Measures | DAX measures (SVG cards, tooltips, margins, ratios, simulation) | — |

## How it was built

- **Power BI Desktop** in project format (PBIP), with the semantic model in **TMDL** and the report in **PBIR**, version-controlled as text.
- **Power Query (M)** to load the cleaned CSV files.
- **DAX** for measures, ratios, the simulation, and SVG-drawn cards and indicators.
- **Python** to extract and clean figures from annexes, audited statements, the SEC, SHCP and Pemex's BDI.
- Independent quality control: control figures checked against sources, scaling validation and a review of every page.

## Documentation and sources

- [`docs/diccionario_kpis.md`](docs/diccionario_kpis.md): definition, formula and source of every KPI (Spanish).
- [`docs/guia_usuario.md`](docs/guia_usuario.md): how to navigate the report, select the year and use the simulation (Spanish).

| Source | What it provides | License / use |
|---|---|---|
| SEC: Form 20-F FY2025 and XBRL (companyfacts), CIK 932782 | Income statement, balance sheet, cash flows and debt 2019-2025 | Public information |
| pemex.com: audited annexes (4Q20, 4Q21, 4Q23, 4Q25) and quarterly annexes (1Q26, 2Q26, 3Q26) | EBITDA, distribution expenses, contributions, debt payments and borrowings, segments, preliminary 2026 | Public information |
| pemex.com: audited consolidated financial statements 2019-2025 (PDF) | Debt by instrument, currency and maturity; duties and taxes; financial result | Public information |
| SHCP, *Estadísticas Oportunas de Finanzas Públicas* | Public-sector budget revenue, oil revenue and net spending | Libre Uso MX |
| Pemex Institutional Database (BDI) | Production, sales, exports and imports | Public information |

The Pemex logo is used only to identify the company analyzed; it is the property of Petróleos Mexicanos.

## About the author

**Valencia F. Carlos**

- LinkedIn: https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/
- Email: valencia0191@gmail.com

*Independent project built with public information. Not affiliated with Petróleos Mexicanos.*
