# know how API Renta IRPF: Endpoints y MCP Reference

**Autor:** jlinigo (Riskoo)  
**Fecha:** 2026-05-01  
**Proyecto:** crypto-finance-personal  
**Versión API:** v1  
**Base path:** `/api/renta`

---

## know how API Renta IRPF: Overview

Sistema de API dual para gestión de declaración IRPF:
- **API REST** (`renta.js`): CRUD tradicional para entidades
- **API MCP** (`renta-mcp.js`): Consultas inteligentes y optimización fiscal

---

## know how API Renta IRPF: API REST Endpoints

### Base URL: `http://localhost:5000/api/renta`

### 1. Nóminas (`/payslips`)

#### GET `/payslips?year=2025`
```json
// Response
{
  "success": true,
  "count": 12,
  "data": [
    {
      "id": 1,
      "year": 2025,
      "month": 1,
      "payer_company": "INTELLIGENT BEHAVIOR ROBOTS",
      "payer_nif": "B02937522",
      "gross_amount": 1397.17,
      "net_amount": 1150.00,
      "irpf_withheld": 17.55,
      "ss_employee": 90.53,
      "extra_pay": false,
      "concepts": {"salario_base": 1200, "complementos": 197.17},
      "parsed_via": "manual"
    }
  ]
}
```

#### POST `/payslips`
```json
// Request
{
  "year": 2025,
  "month": 1,
  "payer_company": "INTELLIGENT BEHAVIOR ROBOTS",
  "payer_nif": "B02937522",
  "gross_amount": 1397.17,
  "net_amount": 1150.00,
  "irpf_withheld": 17.55,
  "ss_employee": 90.53,
  "extra_pay": false,
  "concepts": {"salario_base": 1200, "complementos": 197.17}
}
```

#### GET `/payslips/summary/:year`
```json
// Response
{
  "success": true,
  "year": 2025,
  "data": {
    "total_payslips": "12",
    "total_gross": "16766.10",
    "total_net": "13800.00",
    "total_irpf": "210.66",
    "total_ss": "1086.38",
    "total_extras": "0"
  }
}
```

### 2. Borradores (`/drafts`)

#### GET `/drafts/2025`
```json
// Response
{
  "success": true,
  "data": {
    "id": 1,
    "year": 2025,
    "taxpayer_nif": "44608988M",
    "taxpayer_name": "IÑIGO BLASCO JOSE LUIS",
    "civil_status": "soltero",
    "region": "andalucia",
    "tax_option": "individual",
    "gross_work_income": 16766.10,
    "ss_contributions": 1086.38,
    "net_work_income": 13679.72,
    "work_income_reduction": 5853.49,
    "reduced_net_work_income": 7826.23,
    "general_tax_base": 7826.23,
    "savings_tax_base": 0.00,
    "total_tax": 409.68,
    "withholdings": 210.66,
    "final_result": -102.96,
    "iban": "ES3200730100500492215909",
    "status": "draft",
    "boxes": [
      {"box_number": "0003", "box_name": "Retribuciones dinerarias", "box_value": 16766.10, "section": "rendimientos_trabajo"},
      {"box_number": "0023", "box_name": "Reducción art. 20", "box_value": 5853.49}
      // ... 45 casillas totales
    ]
  }
}
```

### 3. Casillas (`/drafts/:year/boxes`)

#### POST `/drafts/2025/boxes`
```json
// Request (bulk insert/update)
{
  "boxes": [
    {
      "box_number": "0003",
      "box_name": "Retribuciones dinerarias",
      "box_value": 16766.10,
      "section": "rendimientos_trabajo",
      "page": "Página 3"
    },
    {
      "box_number": "0023",
      "box_name": "Reducción art. 20",
      "box_value": 5853.49,
      "section": "reducciones"
    }
  ]
}

// Response
{
  "success": true,
  "count": 2,
  "data": [/* casillas insertadas/actualizadas */]
}
```

### 4. Adjuntos (`/attachments`)

#### GET `/attachments?year=2025&category=donations`

#### POST `/attachments`
```json
// Request
{
  "year": 2025,
  "category": "donations",
  "description": "Donativo Cruz Roja",
  "amount": 250.00,
  "entity_name": "Cruz Roja Española",
  "entity_nif": "G2803476E",
  "applied_to_deduction": false
}
```

**Categorías válidas:** `donations`, `pension`, `startup`, `energy`, `vehicle`, `rent`, `union`, `medical`

### 5. Deducciones (`/deductions`)

#### GET `/deductions?year=2025`
```json
// Response (vacío actualmente)
{
  "success": true,
  "count": 0,
  "data": []
}
```

### 6. Simulaciones (`/simulations`)

#### POST `/simulations`
```json
// Request
{
  "year": 2025,
  "scenario_name": "Aportar 1500€ plan pensiones",
  "scenario": {"plan_pensiones": 1500},
  "tax_before": 409.68,
  "refund_before": -102.96,
  "tax_after": 334.68,
  "refund_after": -177.96,
  "savings": 75.00,
  "effective_return_rate": 5.00
}
```

### 7. Ayudas (`/aids`)

#### GET `/aids?year=2025`
```json
// Response
{
  "success": true,
  "count": 8,
  "data": [
    {
      "aid_code": "tarjeta_andalucia_xxi",
      "aid_name": "Tarjeta Andalucía Junta XXI",
      "entity": "Junta de Andalucía",
      "applies_to_profile": true,
      "reason": "Posible - joven <45 años en Andalucía"
    },
    {
      "aid_code": "bono_social_electrico",
      "aid_name": "Bono Social Eléctrico",
      "applies_to_profile": false,
      "reason": "Fuera de umbral de renta"
    }
  ]
}
```

### 8. Resumen (`/summary/:year`)

#### GET `/summary/2025`
```json
// Response
{
  "success": true,
  "data": {
    "year": 2025,
    "taxpayer_nif": "44608988M",
    "taxpayer_name": "IÑIGO BLASCO JOSE LUIS",
    "gross_work_income": 16766.10,
    "net_work_income": 13679.72,
    "general_tax_base": 7826.23,
    "savings_tax_base": 0.00,
    "total_tax": 409.68,
    "withholdings": 210.66,
    "final_result": -102.96,
    "result_type": "A_DEVOLVER",
    "num_payslips": 0,
    "num_attachments": 0,
    "num_deductions": 0
  }
}
```

### 9. Comparador (`/compare/:year`)

#### GET `/compare/2025`
```json
// Response
{
  "success": true,
  "data": {
    "year": 2025,
    "borrador": {
      "gross_work_income": 16766.10,
      "ss_contributions": 1086.38,
      "withholdings": 210.66
    },
    "nominas": {
      "total_gross": 0,
      "total_irpf": 0,
      "total_ss": 0
    },
    "discrepancies": [
      {
        "field": "Retribuciones dinerarias",
        "borrador": 16766.10,
        "nominas": 0,
        "diff": 16766.10
      }
    ],
    "match": false
  }
}
```

---

## know how API Renta IRPF: Endpoints MCP

### Base URL: `http://localhost:5000/api/renta/mcp`

### POST `/mcp/query`

**Body:**
```json
{
  "action": "find_missing",
  "year": 2025,
  "params": {}
}
```

**Acciones disponibles:**

| Acción | Descripción | Parámetros |
|--------|-------------|------------|
| `get_profile` | Perfil fiscal resumido | - |
| `find_missing` | Detecta issues y datos faltantes | - |
| `optimize` | Sugerencias de optimización | - |
| `compare` | Comparar borrador vs nóminas | - |
| `calculate_deduction` | Calcular impacto deducción | `{type, amount}` |
| `get_aids` | Listar ayudas evaluadas | - |
| `crypto_status` | Estado declaración cripto | - |

### GET `/mcp/profile/:year`

```json
// Response
{
  "success": true,
  "result": {
    "year": 2025,
    "civil_status": "soltero",
    "region": "andalucia",
    "tax_option": "individual",
    "gross_work_income": 16766.10,
    "net_work_income": 13679.72,
    "general_tax_base": 7826.23,
    "total_tax": 409.68,
    "final_result": -102.96,
    "status": "draft"
  }
}
```

### GET `/mcp/missing/:year`

```json
// Response
{
  "success": true,
  "result": {
    "year": 2025,
    "issues_count": 4,
    "issues": [
      {
        "severity": "warning",
        "field": "Base imponible del ahorro (0460)",
        "message": "Es 0€ pero la AEAT tiene operaciones cripto registradas",
        "action": "Verificar si hay ganancias/pérdidas cripto que declarar"
      },
      {
        "severity": "info",
        "field": "Deducciones autonómicas",
        "message": "No hay deducciones aplicadas",
        "action": "Revisar si aplica alguna deducción de Andalucía"
      },
      {
        "severity": "error",
        "field": "Nóminas",
        "message": "No hay nóminas registradas",
        "action": "Subir nóminas para verificar datos del borrador"
      },
      {
        "severity": "warning",
        "field": "Reducción art. 20 (0023)",
        "message": "5853.49€ aplicada pero podrían ser 7302€",
        "action": "Verificar con datos fiscales oficiales 2025"
      }
    ]
  }
}
```

### GET `/mcp/optimize/:year`

```json
// Response
{
  "success": true,
  "result": {
    "year": 2025,
    "total_tax": 409.68,
    "withholdings": 210.66,
    "suggestions": [
      {
        "type": "plan_pensiones",
        "title": "Aportar a Plan de Pensiones",
        "description": "Límite ~1.500€/año",
        "current_situation": "Cuota actual: 409.68€",
        "potential_savings": "75-150€",
        "impact": "medium"
      },
      {
        "type": "donativos",
        "title": "Donar 250€ a ONG",
        "description": "Deducción 80% primeros 250€",
        "current_situation": "Sin donativos declarados",
        "potential_savings": "200€",
        "impact": "high"
      },
      {
        "type": "reduccion_art20",
        "title": "Verificar Reducción Art. 20",
        "description": "Aplicada 5853.49€ pero podrían ser 7302€",
        "current_situation": "Renta neta: 13679.72€",
        "potential_savings": "1448.51€ más de reducción",
        "impact": "high"
      },
      {
        "type": "cripto_perdidas",
        "title": "Declarar pérdidas cripto",
        "description": "La AEAT tiene operaciones registradas",
        "current_situation": "Base del ahorro = 0€",
        "potential_savings": "Compensación en futuros años",
        "impact": "medium"
      }
    ]
  }
}
```

---

## know how API Renta IRPF: Cálculos de Deducciones

### `calculate_deduction` - Tipos soportados

```json
// Request
{
  "action": "calculate_deduction",
  "year": 2025,
  "params": {
    "type": "donativos",
    "amount": 250
  }
}

// Response
{
  "success": true,
  "result": {
    "year": 2025,
    "deduction_type": "donativos",
    "amount": 250,
    "savings": "200.00",
    "explanation": "80% primeros 250€, 35% resto",
    "before": {
      "total_tax": 409.68,
      "final_result": -102.96
    },
    "after": {
      "total_tax": 209.68,
      "final_result": 0.98
    }
  }
}
```

**Fórmulas implementadas:**

| Tipo | Fórmula | Descripción |
|------|---------|-------------|
| `plan_pensiones` | `amount * 0.10` | Reducción base imponible (~10% tipo marginal) |
| `donativos` | `min(amount,250)*0.80 + max(0,amount-250)*0.35` | 80% primeros 250€, 35% resto |
| `empresa_nueva` | `amount * 0.50` | 50% deducción inversión |
| `default` | `amount * 0.15` | Estimado 15% |

---

## know how API Renta IRPF: Modelo de Datos JSON

### Nómina (`renta_payslips`)

```json
{
  "id": 1,
  "year": 2025,
  "month": 1,
  "payer_company": "INTELLIGENT BEHAVIOR ROBOTS",
  "payer_nif": "B02937522",
  "gross_amount": 1397.17,
  "net_amount": 1150.00,
  "irpf_withheld": 17.55,
  "ss_employee": 90.53,
  "ss_employer": 350.00,
  "extra_pay": false,
  "concepts": {
    "salario_base": 1200.00,
    "complementos": 197.17,
    "horas_extras": 0
  },
  "pdf_path": "/renta/nominas/2025-01.pdf",
  "pdf_filename": "nomina_enero_2025.pdf",
  "parsed_via": "manual",
  "parser_confidence": null,
  "notes": null,
  "created_at": "2026-05-01T10:00:00Z",
  "updated_at": "2026-05-01T10:00:00Z"
}
```

### Borrador (`renta_drafts`)

```json
{
  "id": 1,
  "year": 2025,
  "taxpayer_nif": "44608988M",
  "taxpayer_name": "IÑIGO BLASCO JOSE LUIS",
  "taxpayer_birth_date": "1982-05-22",
  "civil_status": "soltero",
  "region": "andalucia",
  "tax_option": "individual",
  "gross_work_income": 16766.10,
  "ss_contributions": 1086.38,
  "net_work_income": 13679.72,
  "work_income_reduction": 5853.49,
  "reduced_net_work_income": 7826.23,
  "general_tax_base": 7826.23,
  "savings_tax_base": 0.00,
  "general_taxable_base": 7826.23,
  "savings_taxable_base": 0.00,
  "state_tax": 216.24,
  "regional_tax": 193.44,
  "total_tax": 409.68,
  "work_income_deduction": 301.98,
  "self_assessment_result": 107.70,
  "withholdings": 210.66,
  "final_result": -102.96,
  "iban": "ES3200730100500492215909",
  "parsed_data": {
    "operaciones_cripto": [
      {"codigo": "CR30001", "tipo": "Permuta", "cripto": "USD Coin", "ops": 24, "importe": 1918.96},
      {"codigo": "CR30002", "tipo": "Transmisión", "cripto": "Bitcoin", "ops": 2, "importe": 1730.12}
    ]
  },
  "status": "draft"
}
```

---

## know how API Renta IRPF: Códigos de Estado

| Código | Significado |
|--------|-------------|
| 200 | OK - GET/PUT exitoso |
| 201 | Created - POST exitoso |
| 400 | Bad Request - Campos inválidos |
| 404 | Not Found - Recurso no existe |
| 500 | Internal Server Error - Error de BD |

**Formato de error:**
```json
{
  "success": false,
  "error": "Mensaje descriptivo del error"
}
```

---

## know how API Renta IRPF: Registro en Express

```javascript
// backend/src/index.js
const rentaRoutes = require('./routes/renta');
const rentaMcpRoutes = require('./routes/renta-mcp');

app.use('/api/renta', rentaRoutes);
app.use('/api/renta', rentaMcpRoutes);
```

---

## know how API Renta IRPF: Ejemplos de Uso (curl)

### Obtener borrador
```bash
curl http://localhost:5000/api/renta/drafts/2025
```

### Obtener optimizaciones
```bash
curl http://localhost:5000/api/renta/mcp/optimize/2025
```

### Detectar issues
```bash
curl http://localhost:5000/api/renta/mcp/missing/2025
```

### Calcular deducción
```bash
curl -X POST http://localhost:5000/api/renta/mcp/query \
  -H "Content-Type: application/json" \
  -d '{"action":"calculate_deduction","year":2025,"params":{"type":"donativos","amount":250}}'
```

### Crear simulación
```bash
curl -X POST http://localhost:5000/api/renta/simulations \
  -H "Content-Type: application/json" \
  -d '{
    "year": 2025,
    "scenario_name": "Plan pensiones 1500€",
    "scenario": {"plan_pensiones": 1500},
    "tax_before": 409.68,
    "refund_before": -102.96,
    "tax_after": 334.68,
    "refund_after": -177.96,
    "savings": 75.00
  }'
```

---

*Documento creado por: jlinigo (Riskoo)*  
*Actualizado: 2026-05-01*
