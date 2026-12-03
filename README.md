# Pemex BI · Financial Performance

🇲🇽 Español · 🇬🇧 [Read in English](README.en.md)

**Desempeño financiero de Pemex 2019-2025 y preliminar 2026: proyecto de análisis de punta a punta en Power BI**

<img width="1416" height="806" alt="image" src="https://github.com/user-attachments/assets/c78d9f0f-efaa-401d-81ed-8ccda55ac09f" />


> Proyecto independiente con información pública. No afiliado a Petróleos Mexicanos.

## Visión general

**¿Puede Pemex sostenerse sin el Gobierno?**

El reporte revisa si la operación de Petróleos Mexicanos genera ganancia y efectivo suficientes, cuánto pesa y cuánto cuesta su deuda, qué tan frágil es su posición financiera y cuánto aportó el Gobierno Federal en 2019-2025, con un avance preliminar de enero a septiembre de 2026. Es análisis financiero; no es una recomendación de inversión ni una proyección.

## Alcance

Este análisis es exclusivamente financiero: evalúa si Pemex genera, con su propia operación, los recursos para cubrir sus costos, sus intereses y su deuda. No evalúa su viabilidad económica ni su papel estratégico para México: su peso como empleador, su relevancia para la industria, la seguridad energética o las consecuencias de cualquier decisión sobre su futuro. Una empresa puede ser financieramente inviable por sí sola y, al mismo tiempo, económicamente relevante para un país. Este documento responde solo la primera pregunta.

## De un vistazo

- Reporte de Power BI con portada, 10 páginas de análisis y una página de notas y fuentes.
- Cifras públicas de la SEC, Pemex, la SHCP y la Base de Datos Institucional de Pemex.
- Montos en mmdp (miles de millones de pesos) o billones, con un criterio único de escalas.
- Las cifras de 2026 son acumuladas a septiembre, preliminares y no dictaminadas.

| Concepto | Detalle |
|---|---|
| Páginas del reporte | 12 (Portada, 01 a 10 y Notas y fuentes), más 58 páginas ocultas de tooltip (70 en total) |
| Fuentes | SEC (20-F y XBRL), pemex.com (dictámenes y anexos trimestrales), SHCP, Pemex BDI |
| Tablas de hechos | 5 |
| Periodo | 2019-2025 + 2026 preliminar (ene-sep) |

## Descarga

- **PBIX**: [`pemex_financiero.pbix`](pemex_financiero.pbix) en la raíz del repositorio y adjunto en la sección [Releases](../../releases).
- **PBIP** (proyecto con el modelo en TMDL y el reporte en PBIR): carpeta [`pbip/`](pbip/). Ábrelo con `pbip/pemex_financiero.pbip` en Power BI Desktop.

### Cómo apuntar el PBIP a tus datos

Las consultas de Power Query leen los CSV de [`datos/`](datos/) mediante el parámetro **`RutaDatos`**. Su valor por defecto es la carpeta `datos\` del repositorio en el equipo del autor; en otro equipo hay que cambiarlo:

1. Abre `pbip/pemex_financiero.pbip` en Power BI Desktop.
2. **Inicio → Transformar datos → Administrar parámetros**.
3. En `RutaDatos` escribe la ruta completa de la carpeta `datos` de tu copia, **sin barra final** (por ejemplo `D:\proyectos\pemex-bi-financial-performance\datos`).
4. Pulsa **Aceptar** y luego **Actualizar**.

El PBIP no incluye `cache.abf`, así que la primera vez el modelo se abre vacío hasta que se actualiza.

## Vista previa

Haz clic en una imagen para verla completa. Año seleccionado: 2025.

| | | |
|---|---|---|
| [![Portada](imagenes/00_portada.png)](imagenes/00_portada.png) | [![01 Resumen Ejecutivo](imagenes/01_resumen.png)](imagenes/01_resumen.png) | [![02 Estado de Resultados](imagenes/02_estado_resultados.png)](imagenes/02_estado_resultados.png) |
| Portada | 01 Resumen Ejecutivo | 02 Estado de Resultados |
| [![03 Flujo de Efectivo](imagenes/03_flujo_efectivo.png)](imagenes/03_flujo_efectivo.png) | [![04 Inversión](imagenes/04_inversion.png)](imagenes/04_inversion.png) | [![05 Balance y Liquidez](imagenes/05_balance_liquidez.png)](imagenes/05_balance_liquidez.png) |
| 03 Flujo de Efectivo | 04 Inversión | 05 Balance y Liquidez |
| [![06 Deuda y Financiamiento](imagenes/06_deuda_financiamiento.png)](imagenes/06_deuda_financiamiento.png) | [![07 Riesgos Financieros](imagenes/07_riesgos.png)](imagenes/07_riesgos.png) | [![08 KPIs Estratégicos](imagenes/08_kpis.png)](imagenes/08_kpis.png) |
| 06 Deuda y Financiamiento | 07 Riesgos Financieros | 08 KPIs Estratégicos |
| [![09 Preliminar 2026](imagenes/09_preliminar_2026.png)](imagenes/09_preliminar_2026.png) | [![10 Aportaciones Federales](imagenes/10_aportaciones.png)](imagenes/10_aportaciones.png) | [![Notas y fuentes](imagenes/11_notas.png)](imagenes/11_notas.png) |
| 09 Preliminar 2026 | 10 Aportaciones Federales | Notas y fuentes |

[Ver el reporte en PDF](docs/pemex_financiero.pdf)

## Retos de los datos y decisiones analíticas

- **Estándar de escalas.** Los hechos están en pesos completos; las medidas muestran mmdp (miles de millones de pesos) o billones (millones de millones), con una sola convención en todo el reporte.
- **Gana el más reciente.** Si un año aparece en dos reportes de Pemex, se usa el más reciente. Así, 2019 sale reexpresado del dictamen más nuevo que lo trae.
- **Causado vs. pagado.** Los derechos e impuestos se muestran como *causados* (notas del dictamen) y como *pagados* (renglón del flujo de efectivo); no son lo mismo y el reporte no los mezcla.
- **Pérdida cambiaria separada.** La pérdida por tipo de cambio se muestra como un paso propio de la cascada del resultado neto, separada del costo financiero.
- **DPB como costo desde 2025.** El Derecho Petrolero para el Bienestar, vigente desde 2025, se trata como derecho a cargo de Pemex y no como aportación de capital del Gobierno Federal. Desde 2025 Pemex lo registra como costo o gasto, por lo que la barra «Derechos y otros» de 2025 no es directamente comparable con años anteriores.
- **Recarga de datos y `cache.abf`.** Si al actualizar los conteos de filas no cambian, el modelo está sirviendo una caché vieja: cierra Desktop, borra `cache.abf` (carpeta `.pbi` del modelo) y vuelve a abrir y actualizar. Este repositorio no incluye ese archivo.

## Hallazgos

**¿Pemex está quebrado?** Con criterios financieros, estos son los hallazgos (cifras en pesos corrientes; 2026 no se incluye por ser preliminar):

1. **Pierde dinero.** Tuvo resultado neto negativo en 5 de 7 años, con una pérdida acumulada de 1.84 billones entre 2019 y 2025. En 2024 perdió 47 centavos por cada peso vendido (margen neto de −46.7 %); en 2025, 5 centavos (−5.3 %).
2. **La operación sí genera; lo que la lleva a pérdida es lo que viene después.** El rendimiento de operación fue positivo en 5 de 7 años. Lo que lo convierte en pérdida son los derechos e impuestos al Gobierno, el costo de la deuda y el tipo de cambio: solo la pérdida cambiaria de 2024 fue de 304.5 mmdp.
3. **Su patrimonio es negativo los siete años**, entre −1.7 y −2.4 billones: contablemente, sus pasivos superan a sus activos.
4. **Liquidez estrecha.** Su razón circulante fue de 0.36 en 2024 y 0.49 en 2025: tiene menos de 50 centavos de activo de corto plazo por cada peso que debe pagar en el corto plazo.
5. **Deuda alta y en dólares.** Cerró 2025 con 1.53 billones de deuda financiera, 5.4 veces su EBITDA; el 84 % está en dólares y en 2026 vencen 345 mmdp.
6. **El Gobierno la sostiene.** Le aportó 1.39 billones de capital entre 2019 y 2025, 395.3 mmdp solo en 2025. Ese año el flujo se invirtió: Pemex recibió 215.6 mmdp más de lo que pagó en derechos e impuestos. De cada peso aportado, 33 centavos se tradujeron en menos deuda.
7. **Sin esas aportaciones, su deuda crecería.** Con el patrón 2019-2025, con aportaciones reduce su deuda unos 66 mmdp al año (unos 23 años para pagarla); sin ellas, la deuda aumenta unos 133 mmdp al año. No es una proyección.
8. **Produce y exporta menos.** Su producción de líquidos bajó de 1,919 a 1,759 mil barriles diarios entre 2019 y 2025, y la parte del crudo que exporta pasó de 65 % a 36 %.

**Conclusión:** en términos financieros, Pemex no se sostiene por sí misma: pierde dinero, tiene patrimonio negativo y no puede reducir su deuda con lo que genera. Su solvencia depende del apoyo del Gobierno Federal.

## Modelo de datos

![Modelo de datos](imagenes/modelo_datos.png)

Cinco tablas de hechos, un calendario y un catálogo de conceptos. Todas las tablas de hechos se relacionan con `Dim_Calendar` por fecha (cierre de año, 31 de diciembre); las dos de resultados financieros también con `dim_concepto`.

```mermaid
erDiagram
    Dim_Calendar ||--o{ fact_anual : "Fecha"
    Dim_Calendar ||--o{ fact_trimestral : "Fecha"
    Dim_Calendar ||--o{ fact_renta : "Fecha"
    Dim_Calendar ||--o{ fact_operacion : "Fecha"
    Dim_Calendar ||--o{ fact_deuda : "Fecha"
    dim_concepto ||--o{ fact_anual : "Concepto"
    dim_concepto ||--o{ fact_trimestral : "Concepto"

    Dim_Calendar {
        date Fecha PK
        int Año
        int TrimestreNum
        string Mes
    }
    dim_concepto {
        string Concepto PK
        string Nombre
        string Estado
        string Tipo
        int Orden
    }
    fact_anual {
        int anio
        string concepto FK
        int valor_mxn
        string fuente
        string reporte
        date Fecha FK
    }
    fact_trimestral {
        int anio
        int trimestre
        string tipo_periodo
        string concepto FK
        int valor_mxn
        string archivo
        date Fecha FK
    }
    fact_renta {
        int anio
        string concepto
        int valor_mxn
        string documento
        date Fecha FK
    }
    fact_operacion {
        int anio
        string concepto
        string nombre
        double valor
        string unidad
        date Fecha FK
    }
    fact_deuda {
        int anio
        string bloque
        string clave
        int valor_mxn
        string documento
        date Fecha FK
    }
```

| Tabla | Tipo | Contenido | Fuente (archivo en `datos\`) |
|---|---|---|---|
| `fact_anual` | Hecho | Resultados, flujos, balance, deuda, aportaciones del GF y segmentos, anual 2019-2025 (pesos) | `pemex_anual_2019_2025.csv` (SEC y anexos pemex.com) |
| `fact_trimestral` | Hecho | Acumulados y trimestres 2025-2026 (2026 PRELIMINAR) | `pemex_trimestral_2025_2026.csv` (anexos 1T26-3T26) |
| `fact_renta` | Hecho | Derechos e impuestos (DUC, DEXTH, DEXPH, ISR, DPB), resultado financiero, ingresos petroleros y sector público | `renta_petrolera_2019_2025.csv` (dictámenes y SHCP) |
| `fact_operacion` | Hecho | Producción, ventas y exportación de crudo y productos | `operacion_anual_2019_2026.csv` (BDI) |
| `fact_deuda` | Hecho | Deuda por instrumento, moneda, vencimiento e intereses | `deuda_acreedores_2019_2025.csv` (dictámenes) |
| `Dim_Calendar` | Dimensión | Calendario calculado (DAX) desde el primer cierre de `fact_anual` / `fact_trimestral` | Calculada |
| `dim_concepto` | Dimensión | Catálogo de 28 conceptos financieros con nombre en español | `dim_concepto.csv` |
| `Año simulación`, `Aportación adicional 2025` | Parámetros | Selectores del simulador de la página 10 | Calculadas |
| `TT_Anios`, `TT_Segmento`, `TT_Detalle`, `TT_Def` | Apoyo de tooltips | Ejes, desgloses y definiciones de los tooltips | Calculadas |
| `_Pasos_Cascada`, `_Pasos_EBITDA`, `_Estructura_Costos`, `_Indicadores_Clave`, `_Mejor_Peor` | Apoyo de visuales | Pasos de cascadas y listas de indicadores | Calculadas |
| `_Medidas` | Medidas | Medidas DAX (tarjetas SVG, tooltips, márgenes, razones, simulador) | — |

## Documentación y fuentes

- [`docs/diccionario_kpis.md`](docs/diccionario_kpis.md): definición, fórmula y fuente de cada KPI.
- [`docs/guia_usuario.md`](docs/guia_usuario.md): cómo moverse por el reporte, elegir el año y usar el simulador.

| Fuente | Qué aporta | Licencia / uso |
|---|---|---|
| SEC: Form 20-F FY2025 y XBRL (companyfacts), CIK 932782 | Ingresos, resultados, balance, flujos y deuda 2019-2025 | Información pública |
| pemex.com: anexos dictaminados (4T20D, 4T21D, 4T23D, 4T25D) y trimestrales (1T26, 2T26, 3T26) | EBITDA, gastos de distribución, aportaciones, pagos y préstamos, segmentos, cifras preliminares 2026 | Información pública |
| pemex.com: estados financieros consolidados dictaminados 2019-2025 (PDF) | Deuda por instrumento, moneda y vencimiento; derechos e impuestos (DUC, DEXTH, DEXPH, ISR, DPB); resultado financiero | Información pública |
| SHCP, Estadísticas Oportunas de Finanzas Públicas | Ingresos del sector público presupuestario, ingresos petroleros y gasto neto pagado | Libre Uso MX |
| Pemex, Base de Datos Institucional (BDI) | Producción, ventas, exportación e importación | Información pública |

El logotipo de Pemex se usa solo para identificar a la empresa analizada; es propiedad de Petróleos Mexicanos.

## Sobre el autor

**BI DevOps**

**Valencia F. Carlos**

- LinkedIn: https://www.linkedin.com/in/valencia-f-carlos-77a1b213b/
- Correo: valencia0191@gmail.com

*Proyecto independiente con información pública. No afiliado a Petróleos Mexicanos.*
