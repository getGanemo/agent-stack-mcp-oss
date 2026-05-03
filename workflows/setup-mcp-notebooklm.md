---
description: ¡Vamos a conectarnos con NotebookLM! Tu objetivo es instalar, configurar y dejar operativo el MCP server de NotebookLM en este sistema, asegurando que aparezca en "Manage MCP servers" y exponga el set completo de herramientas.
---

## PROCEDIMIENTO (ESTRICTO Y SECUENCIAL)

1. DIAGNÓSTICO Y SEGURIDAD
   * Detecta el sistema operativo, shell y versión de Python.
   * Localiza la ruta real del archivo de configuración MCP de Antigravity (ej. ~/.gemini/antigravity/mcp_config.json o similar). Si no lo encuentras en rutas estándar, búscalo.
   * Realiza una copia de seguridad (.bak) del archivo antes de cualquier edición.

2. INSTALACIÓN INTELIGENTE
   * Instala 'notebooklm-mcp-server'. Prioriza 'uv pip'; si no está disponible, usa 'python -m pip'.
   * Si ya existe una instalación, asegúrate de que esté actualizada a la última versión.

3. REGISTRO Y VALIDACIÓN SINTÁCTICA
   * Añade el servidor al JSON de configuración sin sobrescribir otros servidores existentes.
   * Valida que el JSON sea sintácticamente perfecto antes de guardar.

4. AUTENTICACIÓN GUIADA
   * Ejecuta 'notebooklm-mcp-auth'.
   * Abre el navegador y guíame paso a paso. No avances hasta que la autenticación sea exitosa.

5. VERIFICACIÓN DE PODER (KPIs)
   * Inicia el servidor y confirma que es visible en la UI de Antigravity.
   * Lista las herramientas y verifica que existan ≥ 32 tools (incluyendo la creación de notebooks).
   * Realiza una llamada de prueba real: lista mis notebooks actuales de NotebookLM.

## REGLAS DE ORO
* LOGS: Muestra los comandos exactos que ejecutas.
* ERRORES: Si algo falla, detente, analiza la causa raíz, propón una solución y espera mi confirmación antes de aplicarla.
* VALIDACIÓN: No pases al siguiente paso sin confirmar que el anterior fue exitoso.

## CIERRE DEL AGENTE
Una vez confirmada la "instalación operativa", haz un breve resumen de los notebooks encontrados y sugiereme 2 tareas avanzadas que ahora puedes hacer por mí integrando mis datos de NotebookLM.