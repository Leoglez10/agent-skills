---
name: app-escritorio-blueprint
description: "Trigger: nueva app de escritorio, blueprint de app, app sin slop, app nativa multiplataforma, crear app de escritorio. Orquesta las skills para construir una app de escritorio con diseño y UX cuidados, sin aspecto de IA."
license: Apache-2.0
metadata:
  author: "Leoglez10"
  version: "1.1"
---

# Skill: Blueprint de app de escritorio

## Activation Contract

Cargar cuando el usuario quiera crear una app de escritorio nueva (aprendizaje, notas, hábitos, etc.) con diseño y UX de calidad: sidebar, ajustes, ⌘K, atajos, deshacer, bandeja, actualizaciones y agentes MCP. Esta skill no escribe código sola: decide el orden y carga las skills hermanas.

## Hard Rules

- La guía es `references/checklist-app.md`. Cada pieza de la checklist se adapta al dominio de la app o se descarta con motivo escrito; nada se omite en silencio.
- La identidad (nombre, marca, textos, paleta) es de la app nueva. La checklist da estructura y criterio, no una apariencia que copiar.
- Stack por defecto: Tauri 2 + Svelte 5 + Rust (núcleo en un crate aparte). Otro stack solo si el usuario lo pide; las reglas de diseño y UX se mantienen igual.
- Avanzar de poco en poco: una tarea por commit, con su verificación, en un plan `odd/tasks/<app>.md` o equivalente.
- Ninguna fase se marca hecha sin evidencia: tests en verde, script de QA con PASS o capturas revisadas.

## Decision Gates

| Situación | Acción |
|---|---|
| Proyecto vacío | Recorrer las fases 1 a 7 en orden |
| App existente que "se ve hecha por IA" | Empezar por `diseno-sin-slop` (auditoría) y luego `qa-visual-loop` |
| No hay Rust/Tauri | Aplicar solo `diseno-sin-slop`, `ux-shell-escritorio`, `registro-comandos` y `qa-visual-loop` adaptados |
| La app no maneja datos que un agente deba leer | Saltar `mcp-para-app` y anotarlo en el plan |
| Falta una decisión de producto (pantallas, entidades) | Preguntar una sola cosa y esperar |

## Execution Steps

1. Entrevista corta: dominio, entidades principales, 4 a 6 pantallas, acción principal del día a día, si habrá varios perfiles.
2. Recorrer la checklist: tabla `pieza de la checklist → pieza de la app nueva (o descartada con motivo)` usando `references/checklist-app.md`.
3. Escribir el plan con estas fases, una tarea por commit:
   1. Esqueleto Tauri + ventanas → `tauri-escritorio`
   2. Tokens, fuentes y `DESIGN.md` → `diseno-sin-slop`
   3. Shell: sidebar, rutas, diálogos, toast con deshacer → `ux-shell-escritorio`
   4. Registro de comandos, menú nativo, ⌘K, atajos → `registro-comandos`
   5. Pantallas del dominio y Ajustes por pestañas → `ux-shell-escritorio`
   6. Bandeja, captura rápida, avisos, actualizaciones → `tauri-escritorio`
   7. Servidor MCP → `mcp-para-app`
4. Desde la fase 3, instalar el harness de `qa-visual-loop` y correr el ciclo de capturas en cada tarea visual.
5. Al cerrar cada fase: correr la auditoría de `diseno-sin-slop` y revisar las capturas contra la tabla de cobertura.

## Output Contract

```text
Cobertura: N piezas (adaptadas / descartadas con motivo)
Plan: odd/tasks/<app>.md con T1..Tn (fase, skill, verificación)
Fase actual: <n> · Evidencia: <tests / QA PASS / capturas>
Siguiente tarea: <una>
```

## References

- `references/checklist-app.md`: lo que tiene una app de escritorio bien hecha (ventanas, sidebar, pantallas, ajustes, comandos, atajos, interacción), para recorrerlo pieza por pieza.
- Skills hermanas: `diseno-sin-slop`, `ux-shell-escritorio`, `registro-comandos`, `tauri-escritorio`, `mcp-para-app`, `qa-visual-loop`.
