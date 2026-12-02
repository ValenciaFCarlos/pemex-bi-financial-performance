# Diccionario de KPIs — Pemex financiero 2019-2025 y preliminar 2026

Definiciones de los KPI del reporte, tomadas del DAX del modelo (`_Medidas.tmdl`) y del inventario de visuales. Son la base de los tooltips de definición.

- **mmdp** = miles de millones de pesos; **billones** = millones de millones de pesos. Los hechos están en pesos; las tarjetas muestran mmdp o billones según el monto.
- **Año elegido** = el año del selector de cada página (2019-2025). La variación de las tarjetas compara contra el año anterior; con pérdida en ambos años dice «pérdida X% menor/mayor»; es `n/a` si la base es menor a 1 % de los ingresos. Razones y márgenes varían en veces o puntos porcentuales (pp). (Notas y fuentes, `not_b1`.)
- **Medida DAX**: nombre de la medida SVG que dibuja la tarjeta → medida base entre corchetes. Las variaciones son medidas `… Var Sube / Baja / NA`.
- Fuentes de las tablas: `fact_anual` = SEC (20-F, XBRL) y anexos dictaminados de pemex.com (EBITDA, gastos de distribución, aportaciones, pagos y préstamos, deuda 2025); `fact_trimestral` = anexos 1T26-3T26 de pemex.com; `fact_renta` = estados financieros dictaminados y SHCP; `fact_operacion` = Pemex BDI; `fact_deuda` = estados financieros dictaminados. Licencia de pemex.com por verificar.
- «sin comprobar» = no se pudo comprobar en el DAX o en los archivos.

## 01 Resumen Ejecutivo

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `res_k1_svg` | Ingresos | Suma del concepto Revenue del año | Ventas y servicios del año | mmdp / billones | `CFO SVG resumen k1` → `[Ingresos]` | `fact_anual` Revenue (SEC) | — |
| `res_k2_svg` | EBITDA | Suma del concepto EBITDA del año (el de la conciliación de Pemex; no es medida NIIF) | Generación operativa antes de depreciación e intereses | mmdp | `CFO SVG resumen k2` → `[EBITDA]` | `fact_anual` EBITDA (anexos pemex.com) | — |
| `res_k3_svg` | Margen EBITDA | EBITDA ÷ Ingresos | Qué parte de cada peso vendido queda como EBITDA | % (pp en variación) | `CFO SVG resumen k3` → `[Margen EBITDA]` | `fact_anual` | — |
| `res_k4_svg` | Resultado neto (en gráficas «Rendimiento neto») | Suma del concepto ProfitLoss del año | Ganancia o pérdida del ejercicio | mmdp | `CFO SVG resumen k4` → `[Resultado neto]` | `fact_anual` ProfitLoss (SEC) | `tt_cascada` (cascada del ingreso al rendimiento neto) |
| `res_k5_svg` | Flujo de operación | Flujo de efectivo de actividades de operación del año | Efectivo generado por la operación | mmdp | `CFO SVG resumen k5` → `[Flujo de operación]` | `fact_anual` | — |
| `res_k6_svg` | Deuda financiera | Deuda financiera total al cierre del año | Saldo de deuda (principal más intereses devengados) | mmdp / billones | `CFO SVG resumen k6` → `[Deuda financiera total]` | `fact_anual` DeudaFinancieraTotal | — |
| `res_k7_svg` | Deuda / EBITDA | Deuda financiera total ÷ EBITDA | Años de EBITDA necesarios para cubrir la deuda | veces | `CFO SVG resumen k7` → `[Deuda / EBITDA]` | `fact_anual` | — |
| `res_pa_valor` | Pérdida acumulada 2019-2025 | Suma del resultado neto 2019-2025 (no depende del año); cuenta ejercicios con pérdida | Pérdida total del periodo | mmdp | `CFO SVG Perdida acumulada` → `[Pérdida acumulada 2019-2025]` | `fact_anual` ProfitLoss | — |
| `res_hallazgos` | Hallazgos Ejecutivos {año} | Cuatro viñetas calculadas: resultado neto vs año anterior, deuda, margen EBITDA, ingresos y flujo de operación | Lectura rápida del año elegido; ✓ verde mejora, ! rojo empeora, gris sin base | texto | `CFO SVG Hallazgos ejecutivos` → `CFO H resumen 1…4` | `fact_anual` | — |

## 02 Estado de Resultados

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `ren_k1_svg` | Margen bruto | Utilidad bruta ÷ Ingresos | Margen después del costo de ventas | % | `CFO SVG rentabilidad k1` → `[Margen bruto]` | `fact_anual` GrossProfit, Revenue | — |
| `ren_k2_svg` | Margen operativo | Rendimiento de operación ÷ Ingresos | Margen después de gastos de operación | % | `CFO SVG rentabilidad k2` → `[Margen operativo]` | `fact_anual` | — |
| `ren_k3_svg` | Margen EBITDA | EBITDA ÷ Ingresos | Ver 01 | % | `CFO SVG rentabilidad k3` → `[Margen EBITDA]` | `fact_anual` | — |
| `ren_k4_svg` | Margen neto | Resultado neto ÷ Ingresos | Ganancia o pérdida por peso vendido | % | `CFO SVG rentabilidad k4` → `[Margen neto]` | `fact_anual` | `tt_cascada` |

## 03 Flujo de Efectivo

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `flu_k1_svg` | Flujo de operación | Flujo de actividades de operación | Efectivo que genera la operación | mmdp | `CFO SVG flujo k1` → `[Flujo de operación]` | `fact_anual` | `tt_k03` |
| `flu_k2_svg` | Flujo de inversión | Flujo de actividades de inversión (negativo = salida) | Efectivo usado en inversión | mmdp | `CFO SVG flujo k2` → `[Flujo de inversión]` | `fact_anual` | — |
| `flu_k3_svg` | Flujo de financiamiento | Flujo de actividades de financiamiento | Efectivo recibido o pagado por financiamiento (incluye aportaciones del GF y deuda) | mmdp | `CFO SVG flujo k3` → `[Flujo de financiamiento]` | `fact_anual` | — |
| `flu_k4_svg` | Flujo después de inversión | Flujo de operación + flujo de inversión | Efectivo que queda de la operación tras invertir | mmdp | `CFO SVG flujo k4` → `[Flujo después de inversión]` | `fact_anual` | — |

## 04 Inversión

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `inv_k1_svg` | Inversión del año | − Flujo de inversión (positivo) | Monto invertido | mmdp | `CFO SVG inversion k1` → `[Inversión del año]` | `fact_anual` | `tt_k04` |
| `inv_k2_svg` | Reinversión | \|Flujo de inversión\| ÷ Depreciación y amortización | Cuánto se invierte por cada peso de depreciación | veces | `CFO SVG inversion k2` → `[Reinversión]` | `fact_anual` | — |
| `inv_k3_svg` | Inversión % de ingresos | \|Flujo de inversión\| ÷ Ingresos | Peso de la inversión sobre las ventas | % | `CFO SVG inversion k3` → `[Inversión % de ingresos]` | `fact_anual` | — |
| `inv_k4_svg` | Inversión acumulada 2019-2025 | Suma de la inversión del año 2019-2025 (no depende del año) | Inversión total del periodo | mmdp | `CFO SVG inversion k4` → `[Inversión acumulada 2019-2025]` | `fact_anual` | — |

## 05 Balance y Liquidez

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `bal_k1_svg` | Efectivo | Efectivo y equivalentes al cierre | Caja disponible | mmdp | `CFO SVG balance k1` → `[Efectivo]` | `fact_anual` CashAndCashEquivalents | — |
| `bal_k2_svg` | Activo circulante | Activo circulante al cierre | Activos convertibles en el corto plazo | mmdp / billones | `CFO SVG balance k2` → `[Activo circulante]` | `fact_anual` CurrentAssets | — |
| `bal_k3_svg` | Pasivo circulante | Pasivo circulante al cierre | Obligaciones de corto plazo | mmdp / billones | `CFO SVG balance k3` → `[Pasivo circulante]` | `fact_anual` CurrentLiabilities | — |
| `bal_k4_svg` | Razón circulante | Activo circulante ÷ Pasivo circulante | Si el activo de corto plazo cubre el pasivo de corto plazo (1 = cubre justo) | veces | `CFO SVG balance k4` → `[Razón circulante]` | `fact_anual` | `tt_k05` |
| `bal_k5_svg` | Capital de trabajo | Activo circulante − Pasivo circulante | Holgura (o déficit) de corto plazo | mmdp | `CFO SVG balance k5` → `[Capital de trabajo]` | `fact_anual` | — |
| `bal_k6_svg` | Patrimonio | Patrimonio (déficit) total al cierre | Valor contable de los activos menos los pasivos | mmdp / billones | `CFO SVG balance k6` → `[Patrimonio]` | `fact_anual` Equity (SEC) | — |

## 06 Deuda y Financiamiento

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `deu_k1_svg` | Deuda financiera total | Saldo de deuda al cierre | Principal más intereses devengados | mmdp / billones | `CFO SVG deuda k1` → `[Deuda financiera total]` | `fact_anual` | `tt_deuda` (deuda por instrumento y moneda, vencimientos, intereses pagados) |
| `deu_k2_svg` | Deuda / EBITDA | Deuda financiera total ÷ EBITDA | Años de EBITDA para cubrir la deuda | veces | `CFO SVG deuda k2` → `[Deuda / EBITDA]` | `fact_anual` | — |
| `deu_k3_svg` | Cobertura de intereses | EBITDA ÷ Costo financiero | Cuántas veces el EBITDA cubre el costo financiero | veces | `CFO SVG deuda k3` → `[Cobertura de intereses]` | `fact_anual` | — |
| `deu_k4_svg` | Costo implícito de la deuda | Costo financiero ÷ promedio de la deuda de apertura y de cierre (2019: n/a) | Tasa promedio que implica el costo financiero | % | `CFO SVG deuda k4` → `[Costo implícito de la deuda]` | `fact_anual` | — |
| `deu_k5_svg` | Costo financiero | Concepto FinanceCosts del año | Intereses, comisiones y otros gastos de los financiamientos (no incluye cambios ni derivados) | mmdp | `CFO SVG deuda k5` → `[Costo financiero]` | `fact_anual` FinanceCosts | — |

## 07 Riesgos Financieros

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `rie_r1_svg` | Liquidez: razón circulante | Ver 05; con tendencia 2019-2025 y mejor / peor año | Capacidad de pagar el corto plazo | veces | `CFO SVG riesgos k1` → `[Razón circulante]`, `[Mejor y peor año Razón circulante]` | `fact_anual` | — |
| `rie_r2_svg` | Apalancamiento: deuda / EBITDA | Ver 06; con tendencia y mejor / peor año | Peso de la deuda frente al EBITDA | veces | `CFO SVG riesgos k2` → `[Deuda / EBITDA]` | `fact_anual` | `tt_k07` |
| `rie_r3_svg` | Cobertura de intereses | Ver 06; con tendencia y mejor / peor año | Capacidad de cubrir el costo financiero | veces | `CFO SVG riesgos k3` → `[Cobertura de intereses]` | `fact_anual` | — |
| `rie_r4_svg` | Patrimonio | Ver 05; con tendencia y mejor / peor año | Valor contable | mmdp / billones | `CFO SVG riesgos k4` → `[Patrimonio]` | `fact_anual` | — |

La página no define umbrales «sanos» ni semáforos; la tarjeta muestra el año elegido, su variación y la tendencia (texto de la página).

## 08 KPIs Estratégicos

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `kpi_c0_valor` | TACC ingresos 2019-2025 | (Ingresos 2025 ÷ Ingresos 2019)^(1/6) − 1; no depende del año | Crecimiento anual compuesto | % | `CFO SVG kpis k1` → `[TACC ingresos 2019-2025]` | `fact_anual` | `tt_k08` |
| `kpi_c1_valor` | TACC EBITDA 2019-2025 | Igual con EBITDA | Crecimiento anual compuesto del EBITDA | % | `CFO SVG kpis k2` → `[TACC EBITDA 2019-2025]` | `fact_anual` | — |
| `kpi_c2_valor` | TACC deuda 2019-2025 | Igual con deuda financiera total | Crecimiento anual compuesto de la deuda | % | `CFO SVG kpis k3` → `[TACC deuda 2019-2025]` | `fact_anual` | — |

Además, `kpi_t1` (tabla de indicadores con color) y `kpi_mp1` / `kpi_mp2` (mejor y peor año 2019-2025: montos y márgenes; razones).

## 09 Preliminar 2026 (PRELIMINAR, no dictaminado)

Comparativo acumulado enero-septiembre de 2026 contra enero-septiembre de 2025.

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `pre_k1_svg` | Ingresos acum. | Ingresos acumulados al último trimestre de 2026 disponible | Ventas ene-sep | mmdp / billones | `CFO SVG prelim2026 k1` → `[Ingresos acum. 2026]` | `fact_trimestral` (anexos 1T26-3T26) | — |
| `pre_k2_svg` | Rendimiento de operación acum. | Rendimiento de operación acumulado | Resultado operativo ene-sep | mmdp | `CFO SVG prelim2026 k2` → `[Rendimiento de operación acum. 2026]` | `fact_trimestral` | — |
| `pre_k3_svg` | EBITDA reportado acum. | EBITDA acumulado reportado por Pemex | EBITDA ene-sep | mmdp | `CFO SVG prelim2026 k3` → `[EBITDA reportado acum. 2026]` | `fact_trimestral` | — |
| `pre_k4_svg` | Resultado neto acum. | Resultado neto acumulado | Ganancia o pérdida ene-sep | mmdp | `CFO SVG prelim2026 k4` → `[Resultado neto acum. 2026]` | `fact_trimestral` | `tt_k09` (por trimestre) |
| `pre_k5_svg` | Flujo de operación acum. | Flujo de operación acumulado | Efectivo de la operación ene-sep | mmdp | `CFO SVG prelim2026 k5` → `[Flujo de operación acum. 2026]` | `fact_trimestral` | — |

No se anualiza ni se proyecta; sin estimaciones (Notas, `not_b3`).

## 10 Aportaciones Federales

Simulador: «Simulación, no proyección». Parte de lo real del año elegido (2025 o 2026 ene-sep PRELIMINAR); la aportación adicional se aplica 1:1 a la deuda (supuesto; las fuentes no dicen que se destine a deuda).

| Tarjeta | Nombre visible | Fórmula en palabras | Qué mide | Unidad | Medida DAX | Fuente | Tooltip |
|---|---|---|---|---|---|---|---|
| `apo_c1` | Aportación del GF | Aportación real + movimiento del simulador (mínimo 0) | Aportación real y simulada | mmdp | `Apo SVG r1` → `[Apo Aportación simulada]`, `[Apo Real aportación]` | `fact_anual` / `fact_trimestral` AportacionesGF | — |
| `apo_c2` | Deuda financiera total | Deuda real − (aportación simulada − aportación real) | Deuda real y simulada | mmdp / billones | `Apo SVG r2` → `[Apo Deuda simulada]`, `[Apo Real deuda]` | `fact_anual` | — |
| `apo_c3` | Aportación / pagos de principal | Aportación ÷ pagos de principal de préstamos | Qué parte de los pagos de principal equivale a la aportación | % | `Apo SVG r3` → `[Apo Cobertura real %]`, `[Apo Cobertura simulada %]` | `fact_anual` | — |
| `apo_c4` | Años para pagar la deuda (con GF) | Deuda ÷ reducción neta media 2019-2025 (pagos − préstamos obtenidos); «A este ritmo no la paga» si la media es ≤ 0 | Años que tardaría si el patrón se repitiera; no es proyección | años | `Apo SVG r4` → `[Apo Años real con GF]`, `[Apo Años simulado con GF]` | `fact_anual` | — |
| `apo_c5` | Años para pagar la deuda (sin GF) | Igual, con la reducción neta sin aportaciones del GF | Ídem sin aportaciones | años | `Apo SVG r5` → `[Apo Años real sin GF]` | `fact_anual` | — |
| `apo_c6` | Reducción neta media 2019-2025 | Promedio anual de (pagos de principal − préstamos obtenidos); versión sin GF | Reducción de deuda por flujo de efectivo; no es la variación del saldo | mmdp | `Apo SVG r6` → `[Reducción neta media 2019-2025]`, `[Reducción neta sin GF media 2019-2025]` | `fact_anual` | — |
| `apo_k1` | Aportaciones GF acumuladas 2019-2025 | Suma de aportaciones del GF 2019-2025 | Total aportado | mmdp / billones | `Apo SVG k1` → `[Aportaciones acumuladas 2019-2025]` | `fact_anual` | — |
| `apo_k2` | Media de aportaciones 2019-2025 | Acumulado ÷ 7 | Aportación anual promedio | mmdp | `Apo SVG k2` → `[Media aportaciones 2019-2025]` | `fact_anual` | — |
| `apo_k3` | Eficiencia de conversión | Reducción neta acumulada 2019-2025 ÷ Aportaciones acumuladas 2019-2025 | Pesos de reducción de deuda por cada peso aportado | $ por $1 | `Apo SVG eficiencia` → `[Eficiencia de conversión]` | `fact_anual` | `tt_k10` |
| `apo_k4` | Aportaciones GF acum. ene-sep 2026 | Aportaciones acumuladas al tercer trimestre de 2026 | Aportación del periodo (PRELIMINAR) | mmdp | `Apo SVG k4` → `[Aportaciones GF acum. 2026]` | `fact_trimestral` | — |
| `apo_k5` | Aportaciones / pagos de principal ene-sep 2026 | Aportaciones ÷ pagos de principal acumulados 2026 | Cobertura del periodo (PRELIMINAR) | % | `Apo SVG k5` → `[Aportaciones / pagos de principal % acum. 2026]` | `fact_trimestral` | — |
| `apo_renta_card` | Flujo neto Gobierno-Pemex | Aportaciones del GF − derechos e impuestos a la utilidad pagados | Positivo: Pemex recibió más de lo que pagó; sin juicio de mejora o empeora | mmdp | `Apo SVG flujo neto` → `[Renta aportaciones 2025]`, `[Renta pagados 2025]` | `fact_anual` AportacionesGF; `fact_renta` DerechosImpuestosPagados | — (el inventario no asigna tooltip a esta tarjeta; ver tooltips `tt_renta` y `tt_aportaciones` abajo) |

El Derecho Petrolero para el Bienestar (DPB, vigente desde 2025) no es una aportación de capital del GF y no se incluye en las cifras de aportaciones (Notas, `not_b3`).

## Otros tooltips

| Página de tooltip | Visual que lo dispara | Contenido | Fuente |
|---|---|---|---|
| `tt_renta` | Gráfica Flujo Gobierno↔Pemex (p10) | DUC, DEXTH, DEXPH, ISR y DPB causados (dictamen), pagados, ingresos petroleros; % de ingresos del sector público presupuestario (SHCP) | `fact_renta` |
| `tt_aportaciones` | sin comprobar | Monto, título y variación de las aportaciones del GF | `fact_anual` |

| Página de tooltip | Visual que lo dispara | Contenido | Fuente |
|---|---|---|---|
| `tt_cascada` | Tarjetas `res_k4_svg` (p01) y `ren_k4_svg` (p02); gráficas de cascada: sin comprobar del vínculo | Definición del paso (notas del dictamen), desglose, % de los ingresos y tendencia 2019-2025 | `fact_anual`, `fact_renta`, dictamen |
| `tt_operacion` | Gráfica «Ingresos vs costo» (p02) | Producción de hidrocarburos líquidos por tipo (mbd) y precio | `fact_operacion` (BDI) |
| `tt_petroleo` | Gráfica «Índice base 2019 = 100» (p02) | De cada 100 barriles de crudo de PEP con socios, cuántos se quedan en México y cuántos se exportan | `fact_operacion` (BDI) |

Pasos de la cascada (tooltip `tt_cascada`), definición del dictamen 2025:

| Paso | Definición | Fuente |
|---|---|---|
| Pérdida cambiaria | Diferencias de moneda extranjera de activos y pasivos, al tipo de cambio de cierre; se presentan en «rendimiento (pérdida) en cambios» | Dictamen 2025, nota 3-B; `fact_renta` CambiosNeto |

Tooltips de definición: las tarjetas sin desglose muestran fórmula, qué mide y fuente con los textos de este diccionario (páginas `tt_d_*`, tabla `TT_Def`). Las tarjetas con desglose lo conservan.


## Límites conocidos

Para las tarjetas de la página 10 con año 2026 ene-sep, no se pudo comprobar la definición de `Apo Real deuda` y `Apo Real aportación`.
