---
trigger: always_on
description: Usar herramientas MCP de Odoo para introspección de datos vivos (campos, vistas, módulos instalados, permisos). Ask Odoo first, code second.
globs: ["**/*.py", "**/*.xml", "**/*.csv"]
---

# Odoo MCP Tool Usage Policy

> **Pregunta que responde: "¿Qué hay en el Odoo instalado?"**
> MCP tools consultan el Odoo **vivo** en Docker. Responden sobre el estado real de la BD, no sobre teoría ni código fuente.

## Cuándo es la herramienta correcta

Usa MCP tools cuando necesites datos del entorno instalado:

- **Campos de un modelo**: `describe_odoo_model` → esquema real con tipos, labels, relaciones
- **Existencia de un módulo**: `check_odoo_model_exists` / `check_odoo_module_status`
- **Valores reales** (selection fields, states, datos): `read_odoo_records`
- **Vista XML activa**: `read_odoo_view_arch` antes de cualquier XPath
- **Validar XML propio**: `validate_odoo_view` antes de finalizar
- **IDs externos**: `get_odoo_xml_id` en lugar de hardcodear IDs
- **Permisos vigentes**: `check_odoo_accces_rights`, `check_odoo_record_rules`, `check_odoo_groups`

## ❌ Cuándo NO usar MCP tools

| Situación | Razón | Ir a |
|-----------|-------|------|
| El módulo no está instalado en el entorno | MCP no lo encuentra → resultado vacío | `use_inspect_native_odoo` |
| Necesito entender la implementación interna de un método | MCP muestra datos, no código | `use_inspect_native_odoo` |
| Necesito entender un patrón o concepto de Odoo | MCP no explica teoría | `use_notebooklm_research` |

## Árbol de decisión — Pre-código

```
¿Qué necesito saber?
│
├─ "¿Qué campos tiene este modelo en el Odoo instalado?"
│   → describe_odoo_model ✅
│   → Si vacío (módulo no instalado): use_inspect_native_odoo
│
├─ "¿Está instalado este módulo?"
│   → check_odoo_model_exists / check_odoo_module_status ✅
│
├─ "¿Qué valores tiene este campo selection en datos reales?"
│   → read_odoo_records ✅
│
└─ "¿Cómo se implementa este método nativamente?"
    → ❌ MCP no sirve → use_inspect_native_odoo
```

## Regla general

**"Ask Odoo first, code second."**
MCP tools siempre antes de asumir estructura de modelos o vistas. Pero si el módulo no está instalado o la pregunta es sobre implementación/conceptos, delegar a la regla correspondiente.
