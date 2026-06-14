---
title: Fiscalidad completa autónomo + stocks + cripto — España 2026
date: 2026-05-16
author: jlinigo (Riskoo)
tags: [fiscal, irpf, autonomo, cripto, dividendos-usa, modelo-100, modelo-130, modelo-303, modelo-720, modelo-721, verifactu, staking]
sources_verified: 2026-05-16 AEAT + BOE oficiales
---

# Fiscalidad completa autónomo + stocks + cripto — España 2026

> **Documento maestro** consolidado tras investigación de fuentes oficiales (AEAT, BOE).
> Perfil objetivo: **jlinigo (Riskoo)** — autónomo Andalucía + holdings MyInvestor + Bit2Me + Polkadot DOT + IBKR (futuro).
> Esta es la base legal del módulo fiscal a montar en `crypto-finance-personal`.

---

## 📋 Mapa de obligaciones fiscales del usuario

| Modelo | ¿Obligado? | Plazo | Por qué |
|--------|:----------:|-------|---------|
| **100 (Renta)** | ✅ SIEMPRE | abr-jun siguiente | Toda renta personal |
| **130 (IRPF autónomo)** | ✅ SIEMPRE | 1-20 abr/jul/oct + 1-30 ene | Estimación directa autónomo |
| **303 (IVA trimestral)** | ✅ SIEMPRE | 1-20 abr/jul/oct + 1-30 ene | Repercusión IVA |
| **390 (IVA anual)** | ✅ SIEMPRE | 1-30 enero | Resumen IVA anual |
| **D-6** | ❌ NO | enero (si aplica) | **Solo ≥10% empresa cotizada extranjera** (Orden ECM/57/2024) |
| **720 (bienes extranjero)** | ❌ NO (hoy) | 1 ene - 31 mar | **Solo >50.000€ por categoría** (Ley 5/2022 tras STJUE C-788/19) |
| **721 (cripto extranjero)** | ❌ NO | 1 ene - 31 mar | **Solo cripto custodiada por entidad NO española >50.000€** |
| **VeriFactu (autónomos)** | ⏳ Desde 1-jul-2027 | continuo | Reglamento SIF (postponed de 2026) |

**Conclusión clave**: para el perfil actual del usuario **NO hay 720, ni 721, ni D-6**. Bit2Me es entidad española → no cuenta. MyInvestor es broker español → no cuenta. Solo si abre IBKR Ireland + supera 50.000€ valor a 31/dic → entra 720.

---

## 1. Modelo 100 — Renta personal

### 1.1 Tramos IRPF general 2025 (campaña 2026)

| Base liquidable general (€) | Tipo estatal | Tipo Andalucía | Total |
|---|---|---|---|
| Hasta 12.450 | 9,50% | 9,50% | ~19% |
| 12.450 – 20.200 | 12% | 12% | ~24% |
| 20.200 – 35.200 | 15% | 15% | ~30% |
| 35.200 – 60.000 | 18,50% | 18,50% | ~37% |
| 60.000 – 300.000 | 22,50% | 22,50% | ~45% |
| Más de 300.000 | 23,50% | 23,50% | ~47% |

### 1.2 Tramos base del ahorro 2025-2026

| Base del ahorro (€) | Tipo |
|---|---|
| Hasta 6.000 | 19% |
| 6.000 – 50.000 | 21% |
| 50.000 – 200.000 | 23% |
| 200.000 – 300.000 | 27% |
| Más de 300.000 | 28% |

**Aplica a**: ganancias patrimoniales (venta acciones, cripto), rendimientos del capital mobiliario (dividendos, intereses, staking).

### 1.3 Casillas críticas para el módulo

| Casilla | Concepto | Aplica al user |
|---------|----------|----------------|
| **0027** | Rendimientos del capital mobiliario (staking DOT, dividendos, intereses) | ✅ Staking DOT + dividendos |
| **0029** | Retenciones IRPF sobre capital mobiliario | ✅ Retención automática MyInvestor |
| **0405** | Rendimientos actividades económicas (autónomo) | ✅ Facturación joseluisinigo.work |
| **0435** | Base imponible general | ✅ |
| **0460** | Base imponible del ahorro (cripto + acciones + dividendos) | ✅ Ventas + dividendos |
| **0505** | Base liquidable general | ✅ |
| **0510** | Base liquidable ahorro | ✅ |
| **0588** | **Deducción doble imposición internacional** (15% retención USA) | ✅ Si dividendos USA |
| **0595** | Cuota resultante | ✅ |
| **0609** | Pagos a cuenta (incluye 130 trimestrales) | ✅ |
| **0670** | Resultado declaración (a pagar / a devolver) | ✅ |

### 1.4 Anexo F2 — Cripto

| Casilla | Concepto |
|---------|----------|
| **1800-1814** | Transmisión monedas virtuales (FIFO) — ganancia/pérdida patrimonial |

---

## 2. Modelo 130 — IRPF autónomo trimestral

### 2.1 Reglas

- **% sobre rendimiento neto YTD**: 20% (estimación directa normal o simplificada)
- **Deducciones**:
  - Retenciones IRPF ya practicadas (15% en facturas con cliente B2B) — restan
  - Pagos 130 previos del año — restan
  - **Reducción adicional según rendimiento año anterior**:
    | Rendimiento neto año anterior | Reducción |
    |---|---|
    | ≤ 9.000€ | 100€/trimestre |
    | ≤ 10.000€ | 75€/trimestre |
    | ≤ 11.000€ | 50€/trimestre |
    | ≤ 12.000€ | 25€/trimestre |

### 2.2 Plazos

| Trimestre | Plazo |
|---|---|
| Q1 (ene-mar) | 1-20 abril |
| Q2 (abr-jun) | 1-20 julio |
| Q3 (jul-sep) | 1-20 octubre |
| Q4 (oct-dic) | 1-30 enero año siguiente |

### 2.3 Cálculo concreto

```
Rendimiento neto YTD = Ingresos YTD - Gastos deducibles YTD
Pago 130 trimestre N = (Rendimiento neto YTD × 0.20) - Retenciones YTD - 130 anteriores - Reducción
```

Si el resultado es ≤ 0 → no se ingresa, pero **sí hay que presentar** el modelo 130 (negativo).

---

## 3. Modelo 303 — IVA trimestral

### 3.1 Reglas

- IVA repercutido (cobrado a clientes) − IVA soportado deducible (pagado a proveedores) = a ingresar
- Si negativo → compensar siguiente trimestre o devolver en Q4
- Tipo general España: **21%**

### 3.2 Plazos

Mismos que 130 (Q1 → Q4).

### 3.3 Modelo 390 anual

- 1-30 enero
- Resumen consolidado de los 4 trimestres
- Volúmenes operaciones (clientes/proveedores) si >3.005,06€

---

## 4. Cripto — IRPF (Bit2Me + DOT staking)

### 4.1 Compraventa cripto (Bit2Me operativa)

**Ganancia/pérdida patrimonial** — base del ahorro (casilla 0460 + Anexo F2 1800-1814)

```
Ganancia = Valor transmisión - Valor adquisición
Método: FIFO (First In First Out) por tipo de moneda
Compensación: pérdidas con ganancias mismo año, resto 4 años
```

**Tributación**: 19% / 21% / 23% / 27% / 28% según tramo base ahorro.

### 4.2 Staking DOT (Polkadot)

**Rendimiento del capital mobiliario** — casilla **0027** del Modelo 100.

Fuente: AEAT + V0648-24 consulta vinculante DGT.

```
Valor staking reward EUR = Cantidad DOT recibida × tipo de cambio del día
Tributación: tramos base ahorro (19-28%)
Año: en el que se RECIBE el reward (devengo)
```

**Detalle para 8.200 DOT @ ~5.34% APY**:
- Reward anual estimado: 8.200 × 5.34% = ~438 DOT/año
- Valor EUR del reward depende del tipo de cambio cada día de recepción
- Hay que registrar **cada reward individualmente** (Polkadot RPC permite consulta)

### 4.3 Modelo 721 — NO aplicable

Bit2Me es entidad española → cripto custodiada por entidad española → exento.
Si el wallet DOT es self-custody (Polkadot.js, Talisman, etc.) → tampoco aplica (no es "custodia por entidad").

**Solo aplicaría si** mueves cripto a un exchange NO español (Binance.com sin sede España, Coinbase US, etc.) Y supera 50.000€ a 31/dic.

---

## 5. Acciones / ETFs / Fondos (MyInvestor + futuro IBKR)

### 5.1 Compraventa — Ganancia/pérdida patrimonial

**Mismas reglas que cripto pero por valor**:
- Base del ahorro
- FIFO por ISIN
- Compensación pérdidas 4 años
- Tributación 19-28%

### 5.2 Dividendos

#### MyInvestor (broker español)

**Caso A — dividendo de acción ESPAÑOLA:**
- Retención IRPF **automática** (19%) ya practicada → casilla 0029
- Datos pre-rellenos en borrador AEAT
- Sin trámites adicionales

**Caso B — dividendo de acción EXTRANJERA/USA (p.ej. AngloGold Ashanti):**
> ⚠️ Aunque MyInvestor sea bróker español, si la empresa cotiza en EE. UU.
> hay **doble imposición** igual que con un bróker extranjero. NO es
> "sin trámites": **revisar y completar la casilla 588 a mano**.

1. **Retención en origen (EE. UU.)**: 15% sobre el dividendo bruto (con
   W-8BEN firmado; MyInvestor lo gestiona automático al abrir la cuenta —
   sin él sería 30%).
2. **Conversión USD→EUR**: MyInvestor convierte al **tipo de cambio
   mayorista oficial (par EUR/USD)** del momento de procesar la operación,
   y cobra una **comisión de cambio de divisa del 0,30%** sobre ese tipo.
   Esa comisión va ya **implícita** en el neto en euros que ves abonado.
3. **Retención en destino (España)**: MyInvestor retiene automáticamente el
   **19%** sobre lo que queda y lo ingresa a la AEAT → vuelca el dato al
   borrador (casilla 0029).
4. **El problema del borrador automático**: la AEAT suele volcar bien la
   retención española del 19%, pero **a menudo NO aplica la deducción por
   la retención del 15% de EE. UU.**. Si confirmas el borrador tal cual,
   **pagas de más** (dos veces por el mismo dividendo).
5. **Lo que hay que hacer en la Renta**: ir a la casilla **588 — Deducción
   por doble imposición internacional** e indicar:
   - El importe retenido en EE. UU. (ese 15%).
   - El rendimiento **bruto** obtenido fuera de España.
   La AEAT devuelve la retención extranjera (hasta el **máximo del 15%** que
   fija el convenio España-EE. UU.), evitando la doble tributación.

#### IBKR (broker extranjero — Irlanda)
1. **Retención en origen USA**: 15% gracias a W-8BEN (default sería 30%)
2. **Tributación España**: incluyes el dividendo BRUTO en casilla 0027 (rendimiento mobiliario)
3. **Deducción doble imposición internacional** (Art. 80 LIRPF):
   - Casilla **0588** del Modelo 100
   - Deduces la MENOR de:
     - (a) 15% retención USA real practicada
     - (b) Resultado de aplicar el tipo medio efectivo español al dividendo
4. Convenio España-USA: BOE-A-1990-30940 + Protocolo de modificación de 2019.

#### Ejemplo numérico
Dividendo bruto META: 100€
- Retención USA (W-8BEN): 15€
- Llega a tu cuenta: 85€
- En Renta declaras: 100€ en casilla 0027
- Deduces en casilla 0588: 15€ (es la 15% USA, menor que el español)
- Impuesto España bruto: 100 × ~19-21% = 19-21€
- Impuesto España neto: 19-21 − 15 = **4-6€ a pagar adicional**
- Total impuesto (USA + España): 19-21€ (igual que si todo fuera España)

**Conclusión**: con convenio España-USA NO pagas dos veces. Solo añade trabajo manual.

### 5.3 Dividendos extranjeros sin retener (caso raro)

Si IBKR no retiene (algunos países sin convenio):
- Declaras el bruto en 0027
- NO hay deducción 0588 (no hay impuesto extranjero pagado)
- Tributas íntegro en España (19-28% según tramo)

---

## 6. Modelo D-6 — Inversiones exteriores en valores

### 6.1 Estado actual (post Orden ECM/57/2024)

**Solo obligados**:
- Inversores con **participación ≥ 10%** del capital o derechos de voto de empresa cotizada extranjera
- O empresas españolas con participaciones >10% en sociedades extranjeras

**NO obligados** (perfil del user):
- Comprar 6 acciones de META, AU, HIG, VOO, etc. → cada una <0.001% del capital → SIN D-6.

### 6.2 Si en algún momento aplicara

- Presentación: **enero** de cada año
- Refleja saldo a 31/dic anterior
- Vía e-Aforix: `sede.comercio.gob.es`
- Es de "Inversiones Exteriores" (Ministerio Economía Comercio), NO de AEAT

**Referencias oficiales**:
- BOE-A-2024-1774 (Orden ECM/57/2024)
- comercio.gob.es Inversiones Exteriores

---

## 7. Modelo 720 — Bienes y derechos extranjero

### 7.1 Estado actual (post STJUE C-788/19 + Ley 5/2022)

3 categorías independientes, cada una con umbral **50.000€**:
1. Cuentas en entidades financieras extranjeras
2. Valores, derechos, seguros, rentas extranjeros
3. Bienes inmuebles extranjeros

**Obligado a declarar SI**:
- Alguna categoría > 50.000€ a 31/dic, **O**
- Hay incremento > 20.000€ respecto última declaración

### 7.2 Plazo

**1 enero - 31 marzo** de cada año (refleja 31/dic anterior).

### 7.3 Sanciones (post STJUE)

La STJUE C-788/19 del 27 ene 2022 declaró DESPROPORCIONADAS las sanciones anteriores.
Ley 5/2022 ajustó a régimen sancionador estándar (LGT).
**Aun así sigue siendo declaración informativa importante** — NO la omitas si superas umbrales.

### 7.4 Aplicabilidad al user

**Actualmente NO**:
- MyInvestor → broker español, no cuenta
- Bit2Me → entidad española, no cuenta (además tiene modelo 721 separado)
- DOT en wallet propio → no es "depositado en entidad extranjera"

**Aplicaría SI**:
- Abre IBKR Ireland + valores en IBKR superan **50.000€** a 31/dic
- → módulo debe **alertar automáticamente** cuando se acerque al umbral

---

## 8. Modelo 721 — Criptomonedas en el extranjero

### 8.1 Quién está obligado

Personas físicas y jurídicas residentes en España que sean titulares (o beneficiarios, autorizados…) de cripto **custodiada por persona o entidad NO RESIDENTE** en España.

### 8.2 Umbral

50.000€ conjunto a 31/dic en todas las cripto custodiadas en el extranjero.

### 8.3 Plazo

**1 enero - 31 marzo** de cada año.

### 8.4 Aplicabilidad al user

**NO**:
- Bit2Me es entidad española
- DOT en wallet propio (Polkadot.js / Talisman / Ledger) NO se considera "custodia" — es self-custody
- Cripto en exchanges nacionales (Bit2Me, Bitnovo) → 721 NO aplica

**Aplicaría SI**: mueve cripto a Binance.com (sin sede España), Coinbase Inc (US), Kraken, etc. + >50.000€.

### 8.5 Diferencia 721 vs 720

| Aspecto | 720 | 721 |
|---------|-----|-----|
| Qué declara | Cuentas, valores, inmuebles | Solo cripto |
| Custodia | Entidades financieras | Entidades que custodian claves cripto |
| Umbral | 50k€ por categoría | 50k€ total cripto |

Son INDEPENDIENTES. Puedes tener obligación de uno y no del otro.

---

## 9. VeriFactu — Sistema Informático de Facturación

### 9.1 Estado actual (2026)

**Postponed**:
- 1 enero **2027**: Impuesto sobre Sociedades
- 1 julio **2027**: IRPF actividades económicas (autónomos)

Hasta esa fecha es **voluntario**.

### 9.2 Requisitos cuando entre en vigor

- Sistema informático que genere "registros de facturación" con huella digital
- Enviar a AEAT o conservar localmente (modalidad VeriFactu vs No-VeriFactu)
- **Código QR obligatorio en cada factura**
- Facturas inmutables tras emisión

### 9.3 Implicación para crypto-finance-personal

No urgente — pero conviene tener el módulo PREPARADO para julio 2027.
Si el user emite facturas con software actual (Excel, plantillas), tendrá que migrar a:
- (a) Software certificado VeriFactu (FacturaScripts, Hosting4Pymes, etc.)
- (b) Módulo propio integrado en crypto-finance-personal cuando esté listo

---

## 10. Calendario fiscal completo del user 2026

| Mes | Día | Modelo | Concepto |
|-----|-----|--------|----------|
| Enero | 1-30 | 130 Q4 + 303 Q4 + 390 | Cierre 2025 |
| Enero | 1-31 | 720 / 721 | Si aplica (no aplica al user actualmente) |
| Abril | 1-20 | 130 Q1 + 303 Q1 | Trimestre |
| Abril-Junio | continuo | 100 (Renta) | Declaración personal 2025 |
| Julio | 1-20 | 130 Q2 + 303 Q2 | Trimestre |
| Octubre | 1-20 | 130 Q3 + 303 Q3 | Trimestre |
| Diciembre | 31 | snapshot | Foto para 720/721/100 año siguiente |

---

## 11. Sanciones a vigilar (orden de gravedad)

| Infracción | Sanción típica |
|---|---|
| Omitir Modelo 100 con resultado a pagar | 50% del importe + intereses |
| Presentar 130 / 303 fuera de plazo (sin requerimiento) | Recargo 1%/mes hasta 12% |
| Omitir 720 | Régimen sancionador estándar LGT (post STJUE) |
| Omitir 721 | Régimen sancionador estándar LGT |
| Omitir D-6 (si obligado) | Multa proporcional + posible suspensión derechos |
| Datos falsos / engañosos | Hasta 150% del importe defraudado |

**Prescripción**: 4 años (normalmente), 10 años para delito fiscal (>120.000€).

---

## 12. Optimizaciones legales aplicables al user

### 12.1 Reducciones IRPF

| Concepto | Tope | Ahorro estimado |
|---|---|---|
| Plan pensiones individual | 1.500€/año | ~300-450€ |
| Plan pensiones empleo (negociar con cliente) | 8.500€/año | ~1.700-2.500€ |
| Donativos ONG (primeros 250€ → 80%) | sin tope | 200€ por 250€ donados |
| Inversión empresas nueva creación | 100k€/año | 50% deducción |

### 12.2 Andalucía específicas

| Concepto | Aplica al user |
|---|---|
| Familia numerosa | ❌ (soltero sin hijos) |
| Adquisición vivienda protegida | A evaluar |
| Inversión empresas reciente creación | ✅ (25% extra autonómico) |
| Donativos ecológicos | ✅ si dona |
| Deporte | ✅ con factura gimnasio |
| Gastos veterinarios | ✅ si tiene mascota |

### 12.3 Holding > 1 año

NO existe ya el beneficio fiscal por antigüedad — desde 2015 todas las ganancias patrimoniales tributan igual al tipo del ahorro (19-28%) independientemente del plazo de tenencia.

### 12.4 Compensación pérdidas

- Pérdidas patrimoniales mismo año → compensan ganancias del año
- Resto se arrastra **4 años**
- Rendimientos capital mobiliario y ganancias patrimoniales se compensan **mutuamente con límite 25%**

---

## 13. Cuentas pre-rellenas en borrador AEAT

Borrador AEAT incluye automáticamente (broker español):
- ✅ Dividendos MyInvestor (retención 19%)
- ✅ Intereses cuenta MyInvestor
- ✅ Ventas con ganancia/pérdida (si MyInvestor las reporta — desde 2024)
- ✅ Cripto Bit2Me (desde 2024 vía Modelo 172/173)
- ⚠️ Acciones cripto si las muevas a wallet externo: el borrador puede tener huecos

NO incluye automáticamente:
- ❌ Dividendos IBKR (broker extranjero)
- ❌ Ventas IBKR
- ❌ Staking DOT (wallet propio)
- ❌ Cualquier cosa en exchanges NO españoles

**El módulo debe rellenar los huecos**.

---

## 14. Referencias oficiales verificadas (2026-05-16)

### AEAT
- [Calendario contribuyente 2026](https://sede.agenciatributaria.gob.es/Sede/ayuda/calendario-contribuyente/calendario-contribuyente-2026.html)
- [Modelo 720](https://sede.agenciatributaria.gob.es/Sede/procedimientoini/GI34.shtml)
- [Modelo 721 cripto](https://sede.agenciatributaria.gob.es/Sede/procedimientoini/GI55.shtml)
- [Modelo 130 instrucciones](https://sede.agenciatributaria.gob.es/Sede/impuestos-tasas/impuesto-sobre-renta-personas-fisicas/modelo-130-irpf______esionales-estimacion-directa-fraccionado_/instrucciones.html)
- [Convenios doble imposición — Anexo III límites](https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/manual-tributacion-no-residentes/anexos/limites-imposicion-convenios.html)
- [Dividendos USA](https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/folletos/folletos-residentes-rentas-extranjeras/estados-unidos.html)
- [Doble imposición internacional IRPF 2024](https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/irpf-2024/c18-cuota-liquida-resultante-autoliquidacion/deducciones-cuota-liquida-total/deduccion-doble-imposicion-internacional.html)
- [Compra-venta cripto en IRPF 2024](https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/irpf-2024/c11-ganancias-perdidas-patrimoniales/monedas-virtuales/compra-venta-monedas-virtuales-tributacion-inversor.html)
- [Cap.5 Rendimientos capital mobiliario 2025](https://sede.agenciatributaria.gob.es/Sede/ayuda/manuales-videos-folletos/manuales-practicos/irpf-2025/c05-rendimientos-capital-mobiliario.html)
- [VeriFactu — nota informativa ampliación plazo](https://sede.agenciatributaria.gob.es/Sede/iva/sistemas-informaticos-facturacion-verifactu/nota-informativa-ampliacion-plazo-adaptacion-facturacion.html)

### BOE
- [BOE-A-2024-1774 Orden ECM/57/2024 — Inversiones exteriores (D-6)](https://www.boe.es/buscar/doc.php?id=BOE-A-2024-1774)
- [BOE-A-2023-17429 Orden HFP/886/2023 — Modelo 721](https://www.boe.es/buscar/doc.php?id=BOE-A-2023-17429)
- [BOE-A-1990-30940 Convenio España-USA doble imposición](https://www.boe.es/buscar/act.php?id=BOE-A-1990-30940)

### DGT — Consultas vinculantes cripto/staking
- [V0648-24 — Staking en IRPF](https://petete.tributos.hacienda.gob.es/consultas/?num_consulta=V0648-24)
- [V1766-22 — Cripto](https://petete.tributos.hacienda.gob.es/consultas/?num_consulta=V1766-22)
- [V2520-22 — Cripto](https://petete.tributos.hacienda.gob.es/consultas/?num_consulta=V2520-22)
- [V1579-22 — Cripto](https://petete.tributos.hacienda.gob.es/consultas/?num_consulta=V1579-22)

### Ministerio Comercio
- [comercio.gob.es Inversiones Exteriores — Modelos D-x](https://comercio.gob.es/es-es/inversiones_exteriores/declaraciones_inversion/modelos/Paginas/default.aspx)

---

## 15. Resumen accionable para el módulo

El módulo `fiscalService.js` debe:

1. **Calcular YTD trimestral** rendimiento neto autónomo → modelo 130 borrador
2. **Calcular YTD trimestral** IVA repercutido − soportado → modelo 303 borrador
3. **Trackear staking DOT** (consulta RPC Polkadot) → rendimiento mobiliario YTD → casilla 0027
4. **Calcular ganancia/pérdida FIFO** por activo (Bit2Me + MyInvestor + IBKR cuando exista) → base ahorro casilla 0460
5. **Tracker dividendos IBKR** con 15% retención USA → casilla 0027 + deducción 0588
6. **Monitor umbrales 720/721**: alertar cuando IBKR > 40.000€ (early warning) o cripto extranjera > 40.000€
7. **Avisos calendario**: notificar 10 días antes de cada plazo (Q1/Q2/Q3/Q4/Renta/720/721/D-6 si aplica)
8. **Dashboard FiscalPage**: vista YTD con desglose por modelo + alertas activas + cuota estimada Renta

---

**Autor**: jlinigo (Riskoo)
**Fecha investigación**: 2026-05-16
**Fuentes**: AEAT + BOE + DGT consultas vinculantes (todas linkadas arriba)
**Disclaimer**: Documento técnico para automatización de cálculo. NO sustituye asesoría fiscal colegiada para casos complejos. Validar con gestor humano antes de presentar.
