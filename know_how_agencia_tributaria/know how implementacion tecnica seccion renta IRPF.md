# know how IRPF: Implementación Técnica Sección Renta - crypto-finance-personal

**Autor:** jlinigo (Riskoo)  
**Fecha:** 2026-05-01  
**Proyecto:** crypto-finance-personal  
**Ubicación:** `/home/riskoo/crypto-finance-personal/renta/`  
**Estado:** Backend completado, pendiente frontend

---

## Contexto

Sistema completo para gestionar la declaración de la renta IRPF España (Modelo 100), diseñado para el perfil fiscal específico del usuario: **Andalucía, soltero, 43 años, sin cargas familiares**. Incluye base de datos PostgreSQL, backend Express.js con API REST + endpoints MCP, y estructura preparada para frontend React.

**Datos fiscales 2025:**
- Ingresos brutos: 16.766,10€
- Resultado: -102,96€ (a devolver)
- Pagador único: INTELLIGENT BEHAVIOR ROBOTS

---

## know how IRPF: Arquitectura del Sistema

### Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Base de datos | PostgreSQL 16 |
| Backend | Express.js 4 + Node.js 20 |
| Frontend | React 19 + Tailwind CSS v4 + Vite 8 |
| ORM/Queries | pg (node-postgres) |
| Logging | winston |

### Estructura de Carpetas

```
crypto-finance-personal/renta/
├── nominas/           # PDFs de nóminas (protegido por .gitignore)
├── borrador/          # PDF del borrador AEAT (protegido)
├── adjuntos/          # Justificantes, donativos, recibos (protegido)
├── notes/             # Documentación fiscal
│   └── datos-fiscales-2025.md   # 631 líneas, datos completos
├── .gitignore         # Excluye de Git todo el contenido
└── .semantic-search-ignore  # Excluye de indexación

backend/src/routes/
├── renta.js           # API REST (677 líneas, 9 endpoints)
└── renta-mcp.js       # Endpoints MCP (364 líneas, 6 acciones)

postgres/init/
├── 11-renta-schema.sql      # Schema 9 tablas + vista
└── 12-populate-renta-2025.sql  # Datos reales 2025
```

---

## know how IRPF: Esquema de Base de Datos

### Tablas (9 tablas + 1 vista)

| # | Tabla | Propósito | Registros 2025 |
|---|-------|-----------|----------------|
| 1 | `renta_payslips` | Nóminas mensuales | 0 (pendiente subir) |
| 2 | `renta_drafts` | Borradores AEAT por año | 1 (2025) |
| 3 | `renta_draft_boxes` | Casillas individuales Modelo 100 | 45 casillas |
| 4 | `renta_attachments` | Justificantes y adjuntos | 0 |
| 5 | `renta_deductions_applied` | Deducciones aplicadas | 0 |
| 6 | `renta_simulations` | Escenarios del optimizador | 0 |
| 7 | `renta_tax_boxes_catalog` | Catálogo casillas Modelo 100 | 0 (pendiente poblar) |
| 8 | `renta_aids_evaluated` | Ayudas económicas evaluadas | 8 |
| 9 | `renta_aids_evaluated` (dup) | Ayudas económicas | 8 |

### Vista `v_renta_annual_summary`

Resume por año: ingresos, bases imponibles, cuota total, retenciones, resultado final, número de nóminas, adjuntos y deducciones.

### Campos Clave del Borrador (tabla `renta_drafts`)

| Campo | Casilla | Valor 2025 |
|-------|---------|------------|
| `gross_work_income` | 0003 | 16.766,10 € |
| `ss_contributions` | 0013 | 1.086,38 € |
| `net_work_income` | 0022 | 13.679,72 € |
| `work_income_reduction` | 0023 | 5.853,49 € |
| `reduced_net_work_income` | 0025 | 7.826,23 € |
| `general_tax_base` | 0435 | 7.826,23 € |
| `savings_tax_base` | 0460 | 0,00 € |
| `total_tax` | 0587 | 409,68 € |
| `withholdings` | 0596/0609 | 210,66 € |
| `final_result` | 0670 | -102,96 € |

---

## know how IRPF: API REST (renta.js)

### Endpoints Disponibles

#### 1. Nóminas (`/api/renta/payslips`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/payslips?year=2025` | Listar nóminas por año |
| GET | `/payslips/:id` | Obtener nómina específica |
| POST | `/payslips` | Crear nómina |
| PUT | `/payslips/:id` | Actualizar nómina |
| DELETE | `/payslips/:id` | Eliminar nómina |
| GET | `/payslips/summary/:year` | Resumen anual de nóminas |

**Campos de nómina:**
- `year`, `month`, `payer_company`, `payer_nif`
- `gross_amount`, `net_amount`, `irpf_withheld`
- `ss_employee`, `ss_employer`, `extra_pay`
- `concepts` (JSONB), `pdf_path`, `parsed_via`

#### 2. Borradores (`/api/renta/drafts`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/drafts` | Listar todos los borradores |
| GET | `/drafts/:year` | Obtener borrador con casillas |
| POST | `/drafts` | Crear borrador |
| PUT | `/drafts/:year` | Actualizar borrador |

#### 3. Casillas (`/api/renta/drafts/:year/boxes`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| POST | `/drafts/:year/boxes` | Insertar/actualizar casillas (bulk) |

Usa `ON CONFLICT (draft_id, box_number) DO UPDATE` para upsert.

#### 4. Adjuntos (`/api/renta/attachments`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/attachments?year=2025&category=donations` | Listar adjuntos con filtros |
| POST | `/attachments` | Crear adjunto |

**Categorías:** `donations`, `pension`, `startup`, `energy`, `vehicle`, `rent`, `union`, `medical`

#### 5. Deducciones (`/api/renta/deductions`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/deductions?year=2025` | Listar deducciones aplicadas |

#### 6. Simulaciones (`/api/renta/simulations`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/simulations?year=2025` | Listar simulaciones |
| POST | `/simulations` | Crear simulación de escenario |

#### 7. Ayudas (`/api/renta/aids`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/aids?year=2025` | Listar ayudas evaluadas |

#### 8. Resumen (`/api/renta/summary/:year`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/summary/2025` | Obtener resumen anual desde la vista |

#### 9. Comparador (`/api/renta/compare/:year`)

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/compare/2025` | Comparar borrador vs nóminas |

Detecta discrepancias en: ingresos brutos, cotización SS, retenciones IRPF.

---

## know how IRPF: Endpoints MCP (renta-mcp.js)

### Router: `/api/renta/mcp/`

#### POST `/mcp/query`

Acciones disponibles vía body `{action, year, params}`:

| Acción | Descripción |
|--------|-------------|
| `get_profile` | Perfil fiscal del año |
| `find_missing` | Detecta datos faltantes/issues |
| `optimize` | Sugerencias de optimización fiscal |
| `compare` | Comparar borrador vs nóminas |
| `calculate_deduction` | Calcular impacto de una deducción |
| `get_aids` | Listar ayudas aplicables/no aplicables |
| `crypto_status` | Estado de declaración cripto |

#### GET `/mcp/profile/:year`

Devuelve: estado civil, comunidad, renta bruta, base imponible, cuota total, resultado.

#### GET `/mcp/missing/:year`

**Issues detectados para 2025:**
1. ⚠️ Base imponible del ahorro = 0€ pero AEAT tiene operaciones cripto
2. ℹ️ Sin deducciones autonómicas aplicadas
3. ❌ Sin nóminas registradas en BD
4. ⚠️ Reducción art. 20: 5.853,49€ aplicada pero podrían ser 7.302€

#### GET `/mcp/optimize/:year`

**Sugerencias para 2025:**
1. **Plan de pensiones:** Aportar ~1.500€/año → ahorro 75-150€
2. **Donativos ONG:** Donar 250€ → deducción 80% → ahorro 200€
3. **Verificar reducción art. 20:** Posible +1.448,51€ de reducción
4. **Declarar pérdidas cripto:** Compensación en años futuros

#### Funciones internas MCP

```javascript
async function calculateDeduction(pool, year, params) {
  // Tipos: plan_pensiones (10%), donativos (80% primeros 250€), empresa_nueva (50%)
}
```

---

## know how IRPF: Datos Fiscales 2025 Documentados

### Perfil del Contribuyente

- **NIF:** 44608988M
- **Nombre:** IÑIGO BLASCO JOSE LUIS
- **Nacimiento:** 22/05/1982 (43 años)
- **Estado civil:** Soltero
- **Comunidad:** ANDALUCÍA
- **Opción:** Tributación individual
- **Domicilio:** ALMENSILLA (Sevilla), Calle Rosal 18
- **Catastro:** 6434207QB5363S0001DB

### Pagador Único

- **Empresa:** INTELLIGENT BEHAVIOR ROBOTS (B02937522)
- **Retribuciones:** 16.766,10 €
- **Retenciones:** 210,66 €
- **Cotización SS:** 1.086,38 €

### Hallazgo Crítico: Criptomonedas

La AEAT tiene registradas operaciones por BITCOINFORME SL (B54835301):

| Código | Tipo | Cripto | Ops | Importe |
|--------|------|--------|-----|---------|
| CR30001 | Permuta | USD Coin | 24 | 1.918,96 € |
| CR30002 | Transmisión | Bitcoin | 2 | 1.730,12 € |

**Problema:** El borrador tiene casilla 0460 (base del ahorro) a 0€ pero estas operaciones deberían reflejarse. Las casillas 1800-1814 (monedas virtuales) están todas vacías.

### Puntos de Optimización

1. **Reducción art. 20:** Aplicada 5.853,49€ pero con renta neta 13.679,72€ podrían ser 7.302€
2. **Deducciones autonómicas Andalucía:** 0€ aplicadas - revisar cuáles aplican
3. **Cripto:** No reflejadas en base del ahorro
4. **Donativos:** No constan - posible deducción 80% primeros 250€
5. **Plan de pensiones:** No consta
6. **Cuotas sindicato/colegio:** No constan

### Ayudas Evaluadas (8)

| Ayuda | Aplicable | Razón |
|-------|-----------|-------|
| Bono Social Eléctrico | ❌ | Fuera de umbral |
| Bono Social Térmico | ❌ | Fuera de umbral |
| IMV | ❌ | Fuera de umbral (~7.250€) |
| RMISA Andalucía | ❌ | Fuera de umbral |
| Bono cultural joven | ❌ | >18 años |
| Ayudas vivienda joven | ❌ | >35 años |
| Tarjeta Andalucía Junta XXI | ✅ | Posible |
| Aportación farmacéutica | ✅ | Tramo 40% (<18.000€ brutos) |

---

## know how IRPF: Riesgos Identificados

### Riesgo 1: Reducción Artículo 20 (Casilla 0023)

- **Estado:** Aplicada 5.853,49€
- **Hipótesis:** Con renta neta < 14.852€, la reducción debería ser 7.302€
- **Impacto:** +1.448,51€ de reducción → menor base imponible → más devolución
- **Acción:** Verificar con normativa 2025 exacta

### Riesgo 2: Criptomonedas No Declaradas

- **Estado:** Base del ahorro = 0€, casillas cripto vacías
- **Hipótesis:** Las operaciones de la AEAT podrían generar pérdidas compensables
- **Impacto:** Posible sanción si hay ganancias ocultas; o pérdidas no compensadas
- **Acción:** Revisar historial Bit2Me, calcular ganancia/pérdida real

### Riesgo 3: Deducciones Andalucía No Aplicadas

- **Estado:** 0€ en deducciones autonómicas
- **Hipótesis:** Podrían aplicar deducciones por deporte, donativos ecológicos, etc.
- **Impacto:** Pérdida de ahorro fiscal
- **Acción:** Revisar Anexo B del Modelo 100 para Andalucía

---

## know how IRPF: Medidas de Privacidad

1. **`.gitignore`** en carpeta `renta/` excluye TODO el contenido del Git
2. **`.semantic-search-ignore`** evita indexación de datos fiscales
3. **No se loguean** NIF/IBAN completos en endpoints MCP
4. **Datos sensibles** solo en PostgreSQL local (no expuesto)
5. **PDFs** de nóminas y borrador solo en filesystem local

---

## know how IRPF: Pendientes y Siguientes Pasos

### Pendientes Inmediatos

1. **Frontend React:**
   - Crear `frontend/src/pages/RentaIRPF.tsx`
   - Tabs: Resumen, Nóminas, Borrador, Deducciones, Ayudas, Optimizar
   - Conectar con API backend

2. **Skill `declaracion-renta-es`:**
   - Documentar tramos IRPF 2025 estatal y autonómico
   - Deducciones aplicables al perfil
   - Procedimiento paso a paso

3. **Agente `renta-agent`:**
   - Flujos: procesar nóminas, comparar borrador, sugerir deducciones

4. **Parser PDF:**
   - Integrar pdf-reader MCP (puerto 8129)
   - Servicio de extracción de nóminas
   - Servicio de extracción de borrador AEAT

5. **Optimizador Fiscal Interactivo:**
   - Simulador de escenarios
   - Cálculo de impacto de deducciones
   - Recomendaciones personalizadas

---

*Documento creado por: jlinigo (Riskoo)*  
*Actualizado: 2026-05-01*
