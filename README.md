<div align="center">

# agent-skills

### Colección de skills para agentes de código con IA

Skills en formato `SKILL.md` (LLM-first) listas para instalar en Claude Code, OpenCode y cualquier agente que soporte el estándar de skills por carpeta.

</div>

> 🇬🇧 **In English:** A collection of LLM-first `SKILL.md` skills for coding agents such as Claude Code, OpenCode and Codex. No build step, no dependencies.

🌐 **Catálogo web:** [leoglez10.github.io/agent-skills](https://leoglez10.github.io/agent-skills/)

---

## ¿Qué es este repo?

Una colección de **skills**: instrucciones especializadas en Markdown con frontmatter que le enseñan a un agente de código (Claude Code, OpenCode, Codex, etc.) a ejecutar una tarea concreta con criterio profesional.

Cada skill vive en su propia carpeta y es autónoma: no hay build, no hay dependencias, no hay runtime. Copias la carpeta y listo.

> 💡 Piénsalo como un manual de instrucciones que se le inyecta al agente justo antes de hacer el trabajo. El agente no "adivina" cómo documentar un proyecto: lee la skill y sigue su sistema.

## Skills disponibles

| Skill | Versión | Licencia | Qué hace | Se activa cuando dices |
|---|---|---|---|---|
| [`repo-completo`](./repo-completo/SKILL.md) | 3.0 | Apache-2.0 | Escribe un `README.md` verificado contra el código y completa el panel de GitHub: descripción, web, topics y releases. Aplica los cambios directamente, guarda el estado previo y reporta. | `readme`, `documentar proyecto`, `mejorar repo`, `repo completo`, `presentación del repo`, `About`, `topics`, `tags`, `web`, `releases`, `social preview` |
| [`pdf-darkline`](./pdf-darkline/SKILL.md) | 1.0 | Apache-2.0 | Hace el trabajo con PDF en la app Darkline cuando la tarea cabe ahí, y usa herramientas de terminal (poppler, qpdf, Ghostscript, OCRmyPDF) solo para lo que Darkline no hace. Si falta una herramienta, recomienda cómo instalarla. | `pdf`, `unir pdf`, `comprimir pdf`, `OCR`, `pdf a Word`, `html a pdf`, `pdf en lote` |

### Paquete: apps de escritorio sin slop

Siete skills que guían al agente para construir una app de escritorio con diseño, UX y arquitectura cuidados, sin el aspecto de "hecho por IA". `app-escritorio-blueprint` es la entrada: recorre una checklist de lo que tiene una app bien hecha, la adapta a tu dominio y aplica las demás en orden, con un ciclo de capturas que se repite hasta cumplirla.

| Skill | Versión | Qué hace | Se activa cuando dices |
|---|---|---|---|
| [`app-escritorio-blueprint`](./app-escritorio-blueprint/SKILL.md) | 1.1 | Orquesta el paquete: checklist de app de escritorio, tabla de cobertura y plan por fases | `nueva app de escritorio`, `blueprint de app`, `app sin slop` |
| [`diseno-sin-slop`](./diseno-sin-slop/SKILL.md) | 1.0 | Tokens, `DESIGN.md`, lista de prohibidos y auditoría contra el look "hecho por IA" | `diseño muy IA`, `quitar AI slop`, `DESIGN.md`, `design tokens` |
| [`ux-shell-escritorio`](./ux-shell-escritorio/SKILL.md) | 1.0 | Sidebar, Ajustes por pestañas, diálogos, toast con deshacer, textos y estados vacíos | `sidebar`, `ajustes`, `diálogos`, `deshacer` |
| [`registro-comandos`](./registro-comandos/SKILL.md) | 1.0 | Un registro de comandos para menú nativo, ⌘K y tabla de atajos; ⌘ ↔ Ctrl | `paleta de comandos`, `⌘K`, `atajos`, `menú nativo` |
| [`tauri-escritorio`](./tauri-escritorio/SKILL.md) | 1.0 | Tauri 2: ventanas, bandeja, captura rápida, atajo global, avisos, actualizaciones firmadas | `Tauri`, `bandeja`, `captura rápida`, `updater` |
| [`mcp-para-app`](./mcp-para-app/SKILL.md) | 1.0 | Servidor MCP en Rust que comparte el núcleo de la app, con estado "conectado" en Ajustes | `servidor MCP`, `agentes IA`, `rmcp` |
| [`qa-visual-loop`](./qa-visual-loop/SKILL.md) | 1.0 | Maneja la app real con scripts PASS/FAIL y captura cada pantalla en claro y oscuro | `QA visual`, `capturas claro y oscuro`, `ciclo de QA` |

Cada skill también se instala sola:

```bash
npx skills add Leoglez10/agent-skills --skill diseno-sin-slop
```

#### Empezar una app nueva con el paquete

Abre tu agente dentro de la carpeta del proyecto nuevo y pega este prompt. Cambia la última línea por la descripción de tu app. El agente instala las 7 skills, las lee y te acompaña fase por fase hasta que la app cumpla la checklist.

```text
Quiero crear una app de escritorio nueva con diseño y UX de calidad, sin aspecto de hecha por IA, usando el paquete de skills de Leoglez10/agent-skills.

1. Instala las skills del paquete:
   npx skills add Leoglez10/agent-skills --skill app-escritorio-blueprint diseno-sin-slop ux-shell-escritorio registro-comandos tauri-escritorio mcp-para-app qa-visual-loop -y
   Si npx no está disponible, clona https://github.com/Leoglez10/agent-skills y copia esas 7 carpetas completas a tu directorio de skills.
2. Si no ves las skills en esta sesión, lee los SKILL.md directamente desde donde se instalaron. Empieza por app-escritorio-blueprint y su references/checklist-app.md.
3. Hazme la entrevista corta de esa skill, una pregunta a la vez, y espera mis respuestas.
4. Recorre la checklist (qué pieza aplica a mi app y cuál se descarta, con motivo) y arma el plan por fases en odd/tasks/[nombre-de-la-app].md.
5. Avanza fase por fase cargando la skill que indica cada una. Un commit por tarea, con su verificación (tests, QA en PASS o capturas).
6. Desde la fase 3, corre el ciclo de qa-visual-loop en cada cambio visual y repite hasta que la tabla de cobertura esté completa.
7. No hagas push ni abras PR sin preguntarme.

Mi app: [qué hace, para quién y sus pantallas principales]
```

> 💡 Las skills se cargan al iniciar la sesión del agente. Por eso el paso 2: en la misma sesión donde se instalan, el agente las lee como archivos. En la siguiente sesión se activan solas con sus triggers.

### repo-completo en detalle

Deja un repositorio listo para que otros lo entiendan y lo encuentren. Reemplaza a `readme-completo` y `repo-presentacion`: inspecciona el repo una sola vez y usa la misma frase en el README y en el panel About.

| Modo | Qué hace |
|---|---|
| `readme` | Crea o actualiza el README. Solo toca archivos locales. |
| `presentacion` | Completa descripción, web, topics y releases en GitHub. |
| `todo` | Las dos cosas. Es el modo por defecto. |

Sus reglas centrales:

- **Verifica antes de afirmar**: comandos, versiones, plataformas y enlaces salen del repo real. Lo que no se puede probar se reporta, no se inventa.
- **Aplica sin preguntar**: los cambios del panel de GitHub se hacen directamente y al final recibes un reporte de antes y después.
- **Guarda el estado previo**: antes de escribir en GitHub guarda descripción, web y topics dentro de `.git/`, y te da el comando para restaurarlos.
- **No publica paquetes por accidente**: si crear un release dispararía un workflow, no lo crea y te avisa.
- **Tamaño según el proyecto**: elige un perfil `compacto`, `estandar` o `completo`, y solo incluye una sección si hay evidencia y alguien que la necesite.
- **Créditos obligatorios**: si el proyecto deriva de otro, declara origen, autor, cambios y licencia.

> ⚠️ Los modos `presentacion` y `todo` cambian tu repositorio en GitHub sin pedir confirmación. Necesitan [`gh`](https://cli.github.com/) con sesión iniciada y permiso de administración. Si solo quieres ver qué falta, pide una auditoría.

La imagen de vista previa y ocultar secciones vacías del panel no tienen API conocida: la skill te da los pasos.

#### Si ya usabas las skills anteriores

```bash
npx skills add Leoglez10/agent-skills --skill repo-completo
```

Después borra las carpetas `readme-completo` y `repo-presentacion` de tu directorio de skills, para que no se activen junto con la nueva.

## Arquitectura: progressive disclosure

Una skill monolítica ocupa contexto del agente **siempre**, incluso las partes que ese proyecto no necesita. Documentar una librería no requiere las reglas de respaldo.

Por eso el `SKILL.md` de `repo-completo` contiene solo las reglas y el flujo, y lo especializado vive en `references/`, que se carga **bajo demanda**:

| Referencia | Se carga cuando |
|---|---|
| [`repository-inspection.md`](./repo-completo/references/repository-inspection.md) | Siempre: qué leer y cómo resolver contradicciones |
| [`github-panel.md`](./repo-completo/references/github-panel.md) | Se va a completar el panel de GitHub |
| [`readme-structure.md`](./repo-completo/references/readme-structure.md) | Se va a escribir el README |
| [`badges-and-credits.md`](./repo-completo/references/badges-and-credits.md) | Hay badges o el proyecto deriva de otro |
| [`user-documentation.md`](./repo-completo/references/user-documentation.md) | Lo usan u operan personas no técnicas |
| [`developer-documentation.md`](./repo-completo/references/developer-documentation.md) | Otros van a compilarlo o modificarlo |
| [`data-and-security.md`](./repo-completo/references/data-and-security.md) | Guarda datos, tiene autenticación, secretos o respaldos |
| [`skill-projects.md`](./repo-completo/references/skill-projects.md) | El repo **es** una skill, colección o plugin de agente |

> 💡 El patrón es reutilizable: si escribes una skill que crece más allá de unas cientos de líneas, separa el núcleo de lo especializado y documenta en el `SKILL.md` cuándo cargar cada pieza.

## Instalación

### Requisitos

- Un agente de código que soporte skills por carpeta (Claude Code, OpenCode, y otros compatibles con el formato `carpeta/SKILL.md`).

### Instalar una skill

#### Opción 1: con `npx` (recomendada)

Con el CLI abierto de [skills](https://github.com/vercel-labs/skills) (soporta Claude Code, OpenCode, Codex, Cursor y más), un solo comando clona, detecta y instala:

```bash
npx skills add Leoglez10/agent-skills
```

Variantes útiles:

```bash
# Ver qué skills hay sin instalar nada
npx skills add Leoglez10/agent-skills --list

# instalar solo repo-completo, a un agente específico, sin prompts
npx skills add Leoglez10/agent-skills --skill repo-completo -g -a claude-code -y
```

El CLI detecta tus agentes instalados y te pregunta a cuál instalar (o usa `-a` para elegirlo tú). Por defecto instala por symlink; agrega `--copy` si prefieres una copia física.

#### Opción 2: manual

Clona el repo:

```bash
git clone https://github.com/Leoglez10/agent-skills.git
```

Copia la carpeta completa de la skill a tu directorio de skills:

```bash
cp -r agent-skills/repo-completo ~/.claude/skills/
```

> ⚠️ Copia la carpeta entera, no solo el `SKILL.md`. Sin `references/` al lado, la skill queda incompleta.

Directorios según el agente:

| Agente | Directorio típico |
|---|---|
| OpenCode | `~/.config/opencode/skills/` |
| Claude Code | `~/.claude/skills/` |
| Genérico (agentes estándar) | `~/.agents/skills/` |

El agente detecta la skill automáticamente en la próxima sesión; no requiere configuración adicional.

### Instalar para desarrollo

Si vas a **editar** la skill, un symlink evita mantener dos copias desincronizadas:

```bash
ln -s "$(pwd)/agent-skills/repo-completo" ~/.claude/skills/repo-completo
```

Así editas el repo y el agente ve el cambio al instante.

> ⚠️ Con symlink, actualizar tu máquina y publicar en GitHub pasan a ser cosas separadas. La skill cambia apenas guardas; el commit sigue siendo tu responsabilidad.

## Estructura del repositorio

```text
agent-skills/
├── .github/                  ← Plantillas de issues y PRs, imagen de vista previa
├── docs/                     ← Catálogo web publicado con GitHub Pages
├── repo-completo/
│   ├── SKILL.md              ← ⭐ Reglas, modos y flujo
│   └── references/           ← Conocimiento especializado, carga bajo demanda
│       ├── repository-inspection.md
│       ├── github-panel.md
│       ├── readme-structure.md
│       ├── user-documentation.md
│       ├── developer-documentation.md
│       ├── skill-projects.md
│       ├── data-and-security.md
│       └── badges-and-credits.md
├── pdf-darkline/            ← PDF con Darkline primero; references/instalacion.md
├── app-escritorio-blueprint/ ← Entrada del paquete de apps de escritorio
│   └── references/checklist-app.md
├── diseno-sin-slop/          ← references/ (investigación, auditoría) + assets/ (tokens.css, DESIGN.template.md)
├── ux-shell-escritorio/      ← references/ (sidebar, ajustes, interacción) + assets/ (undo.ts, dialogs.ts)
├── registro-comandos/        ← assets/ (commands.ts, keys.ts + test, menu.rs)
├── tauri-escritorio/         ← references/piezas.md + assets/ (tauri.conf.json, lib.rs, tray.rs, updates.ts)
├── mcp-para-app/             ← references/agentes.md + assets/ (main.rs, tools.rs)
├── qa-visual-loop/           ← references/ciclo.md + assets/ (run.sh, shots.sh, shots.js, qa-template.js, winshot.swift)
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── LICENSE                   ← Apache-2.0
└── README.md
```

> 💡 Regla de oro:
> - Skill nueva → carpeta nueva con su `SKILL.md`
> - Reglas centrales de una skill → su `SKILL.md`
> - Conocimiento que solo aplica a veces → su `references/`

## Anatomía de una skill

Si nunca escribiste una, esto es lo que tienes que entender antes de tocar un solo archivo.

### El frontmatter es un clasificador, no metadata decorativa

De toda la skill, el agente ve **siempre** dos campos: `name` y `description`. Nada más.

```yaml
---
name: repo-completo
description: "Trigger: readme, documentar proyecto, mejorar repo... Escribe el README y completa el panel de GitHub con datos verificados."
---
```

El `description` es lo que decide si la skill se activa o se queda dormida. Por eso arranca listando triggers literales: son las palabras que el agente va a matchear contra lo que escribe el usuario. Un `description` vago es una skill que nunca se usa.

### El cuerpo se escribe para el modelo, no para una persona

Esto es lo que más cuesta al principio. El `SKILL.md` no es un tutorial ni un artículo de blog: son **instrucciones ejecutables por un LLM**.

| Prosa para humanos | Instrucción para el modelo |
|---|---|
| "Es importante verificar la información" | "NUNCA inventes comandos, puertos ni variables de entorno" |
| "Conviene adaptar el resultado" | "Si detectas `SKILL.md`, carga `references/skill-projects.md`" |
| "Puedes revisar algunas cosas al final" | Una checklist con casillas concretas |

Imperativo, reglas explícitas, criterios de decisión y tablas de "si pasa X → haz Y". Ambigüedad = resultado impredecible.

### Progressive disclosure: el contexto se paga

Todo lo que esté en el `SKILL.md` ocupa contexto **cada vez que la skill se activa**, use o no esa parte.

`repo-completo` empezó, con el nombre `readme-completo`, como un archivo de 2181 líneas. Documentar una librería cargaba igual las reglas de backups, de screenshots y de bases de datos: contexto quemado en conocimiento irrelevante para ese proyecto.

La solución fue partirla:

- **`SKILL.md`** → reglas que aplican siempre: qué no inventar, qué modo usar, el flujo y el reporte.
- **`references/`** → conocimiento condicional, con una tabla en el `SKILL.md` que dice exactamente cuándo cargar cada archivo.

> 💡 Regla práctica: si una sección de tu skill empieza con "cuando el proyecto sea X...", esa sección es candidata a salir a `references/`.

### Cómo la pruebas

No hay tests unitarios aquí. Se prueba activándola en un repositorio real y verificando el resultado contra los hechos: ¿los comandos existen?, ¿las versiones coinciden?, ¿los paths son reales?

Por eso `repo-completo` valida el README con una checklist y relee GitHub después de aplicar: es su forma de auto-verificarse antes de entregar.

## Agregar una skill nueva

1. Crea una carpeta con el nombre de la skill en kebab-case (`mi-skill/`).
2. Adentro, un `SKILL.md` con frontmatter válido:

```yaml
---
name: mi-skill
description: "Trigger: qué la activa. Qué hace la skill."
license: Apache-2.0
metadata:
  author: "tu-usuario"
  version: "1.0"
---
```

3. El cuerpo del documento describe el sistema de trabajo de la skill: propósito, reglas, flujo y criterios de validación.
4. Si la skill crece, mueves lo especializado a `mi-skill/references/` y dejas en el `SKILL.md` una tabla que indique cuándo cargar cada archivo.

## Contribuir

Lee la [guía de contribución](./CONTRIBUTING.md) y el [código de conducta](./CODE_OF_CONDUCT.md). Para bugs o ideas, abre un [issue](https://github.com/Leoglez10/agent-skills/issues/new/choose) con la plantilla.

## Licencia

[Apache-2.0](./LICENSE). Cada skill lo declara también en su frontmatter.

---

<div align="center">

### Creado por **[Leoglez10](https://github.com/Leoglez10)**

</div>
