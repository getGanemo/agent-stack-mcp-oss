---
trigger: always_on
description: Usar NotebookLM para investigación profunda de patrones y buenas prácticas en Odoo. Estrategia 3 niveles: notebook_query → research_start → read_url_content.
globs: ["**/*"]
---

# Use NotebookLM for Deep Research

> **Pregunta que responde: "¿Cómo se hace X en Odoo? ¿Cuál es el patrón correcto?"**
> NotebookLM responde preguntas **conceptuales, de patrón y de buenas prácticas**. No es útil para saber qué campos tiene un modelo en vivo ni para leer código fuente exacto.

## Cuándo es la herramienta correcta

Activa esta regla cuando necesites:

- Entender un patrón de diseño o arquitectura en Odoo (`_inherit`, computed fields, wizards, etc.)
- Saber cuál es la forma correcta/recomendada de hacer algo en Odoo 19
- Obtener contexto antes de codificar (best practices, qué método usar, qué evitar)
- Investigar una librería, API o concepto externo no cubierto por KIs del proyecto
- Depurar comportamiento inesperado de Odoo con contexto teórico

## ❌ Cuándo NO usar NotebookLM

| Situación | Razón | Ir a |
|-----------|-------|------|
| Necesito saber qué campos tiene este modelo instalado | Es una pregunta de datos vivos | `use_mcp_tools` |
| Necesito leer el código fuente exacto de un método nativo | NotebookLM informa, no muestra código exacto | `use_inspect_native_odoo` |
| Necesito el valor exacto de un campo selection en datos reales | Es una pregunta de datos | `use_mcp_tools` |

## Árbol de decisión — Tipo de pregunta

```
¿Qué tipo de pregunta tengo?
│
├─ "¿Cómo funciona / cuál es la forma correcta de hacer X en Odoo?"
│   → NotebookLM (Level 1) ✅
│   → Luego: inspect_native_odoo para ver referencia de código real
│
├─ "¿Qué campos/valores tiene este modelo en el Odoo vivo?"
│   → ❌ NotebookLM no sirve → use_mcp_tools
│
└─ "¿Cómo implementa Odoo este método exactamente?"
    → ❌ NotebookLM no sirve → use_inspect_native_odoo
```

## Estrategia de resolución: 3 Niveles

Siempre en este orden — parar en el primero que dé respuesta clara:

| Nivel | Método | Cuándo |
|-------|--------|--------|
| **1** | `notebook_query` en notebook existente | Siempre primero — rápido y barato |
| **2** | `research_start` (deep, web) → nuevo notebook → `notebook_query` | Si Level 1 es ambiguo |
| **3** | `read_url_content` en URL oficial | Último recurso |

## Level 2 — Flujo de Deep Research

```
1. research_start(query, source="web", mode="deep", title="Research: <topic>")
2. research_status(notebook_id, task_id, max_wait=300)
3. research_import(notebook_id, task_id)
4. notebook_query(notebook_id, query)
```

## Notebooks existentes (consultar antes de crear nuevos)

| Notebook | ID | Temas |
|----------|----|-------|
| Official Odoo Technical Documentation for Developers | `2160b030-8564-4026-819c-7d759cbe4080` | ORM, Views, Security, Controllers, QWeb, OWL |
