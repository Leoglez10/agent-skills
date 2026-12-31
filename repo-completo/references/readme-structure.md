# Reference — Estructura y redacción del README

Contenido: 1. Perfil · 2. Secciones · 3. Hero · 4. Piezas · 5. Redacción · 6. Markdown de GitHub · 7. Validación

## 1. Perfil

| Perfil | Cuándo | Palabras | Secciones `##` |
|---|---|---|---|
| `compacto` | Un solo propósito, librería o CLI pequeña | 100–800 | 3–6 |
| `estandar` | Por defecto | 500–1,500 | 5–8 |
| `completo` | Operadores no técnicos sin otro manual, o el usuario lo pide | hasta 3,500 | 8–13 |

Son guías, no cuotas: no rellenar para llegar. Si existe un sitio de docs, resumir y enlazar. Por encima de 3,500 palabras, mover la profundidad a `docs/`.

## 2. Secciones

**Siempre:** nombre, frase canónica, instalación o acceso, y primer uso si no es obvio. Si hay `LICENSE`, una línea de licencia.

**Según el tipo**, si hay evidencia:

| Tipo | Señal | Priorizar |
|---|---|---|
| App de escritorio o móvil | `tauri.conf.json`, `electron`, `*.xcodeproj`, `android/`, `pubspec.yaml` | captura, descarga, requisitos del sistema, funciones, permisos, dónde guarda los datos |
| Web o SaaS | framework web con servidor o deploy | captura, enlace a la app, funciones, despliegue propio, actualización |
| CLI | `bin` en el manifest | demo de terminal, instalación por plataforma, ejemplos, configuración |
| Librería | exports sin punto de entrada | ejemplo mínimo, instalación, compatibilidad, enlace a la API |
| API o backend | rutas, OpenAPI | propósito, autenticación, ejecución, variables, enlace a endpoints |
| Infra o monorepo | `terraform/`, workspaces | mapa de paquetes, requisitos, comandos |
| Skill o plugin | `SKILL.md`, `plugin.json` | catálogo, instalación, activación (`skill-projects.md`) |

En un híbrido, documentar primero lo que usa la mayoría de los lectores.

**Solo con su condición:**

| Sección | Condición |
|---|---|
| Respaldo y datos | Se pueden perder datos del usuario |
| Credenciales, flujos por rol, mantenimiento | Existen y los opera alguien no técnico |
| Solución de problemas, FAQ | Hay fallos o dudas comprobables en código, issues o docs |
| Limitaciones | Cambian la decisión de usarlo |
| Desarrollo | Se compila desde el código; si hay `CONTRIBUTING.md`, enlazarlo |
| Contribuir | Hay una política real |
| Créditos | Deriva de otro proyecto o reutiliza su trabajo |
| Índice | Más de 1,500 palabras y muchas secciones; GitHub ya genera uno |
| Resumen en inglés, una línea | El README está en otro idioma y el repo es público |
| Bloque para IAs, GitHub para principiantes | Perfil `completo` con mantenedores o usuarios no técnicos |

**Casi nunca:** árbol de carpetas, lista del stack, arquitectura, changelog, roadmap, historial de estrellas. Enlazar el archivo si existe. Excepciones: repos hechos para enseñar o extender, y perfil `completo`.

Cada dato vive en un solo lugar: el README resume y enlaza lo que ya está en `CONTRIBUTING.md` o `docs/`.

## 3. Hero

Orden: logo si existe → nombre → frase canónica → 3–5 enlaces (web, descarga, docs) → badges → imagen del producto.

- Imagen según el tipo: captura real para apps y web, demo de terminal para CLI, código para librerías. Nunca inventarla ni dejar un hueco; reportar que falta.
- La instalación aparece dentro de las primeras 60 líneas o enlazada desde el hero.
- El texto alternativo describe lo que se ve, no "captura".
- `<picture>` solo si existen las versiones clara y oscura.

## 4. Piezas

**Funciones:** `**Nombre**: beneficio en una línea`. Agrupar con `###` si pasan de 6. Marcar lo experimental o parcial. No convertir TODOs en promesas.

**Licencia:** enlazar `LICENSE`. En perfil `completo`, añadir qué permite, qué prohíbe y la ausencia de garantía, solo según su texto. Sin archivo, no asumir ninguna.

**Autoría:** una línea con autores verificados por git o el manifest.

**Bloque para IAs**, plegado: a quién se le explica, con qué nivel técnico, enlaces reales y resumen de tres líneas.

**Avisos de urgencia** (`¡IMPORTANTE!`): solo donde ignorarlos pierde datos o expone acceso; máximo 2–3.

## 5. Redacción

- De menos a más técnico: qué es, cómo empezar, cómo usarlo, problemas, desarrollo.
- Empezar por lo que la persona consigue, no por la arquitectura. Explicar los términos técnicos si el lector no lo es.
- Frases concretas; fuera "potente", "robusto", "innovador", "integral".
- Mantener el idioma del README existente. En español, tuteo neutro.
- Emojis solo para navegar, con el mismo significado en todo el documento; nunca uno por línea.
- Tablas para comparar; pasos numerados para procedimientos; comandos en bloques con su lenguaje.
- Nombres de archivo con versión como patrón (`app_<versión>.dmg`) para que no caduquen.

## 6. Markdown de GitHub

- Enlaces e imágenes del repo con rutas relativas, y el texto del enlace en una sola línea.
- Anclas: minúsculas, espacios a guiones, sin puntuación; los duplicados llevan `-1`. Evitar emojis en títulos que se vayan a enlazar.
- Avisos nativos: `> [!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`. Uno o dos por README, sin anidar.
- `<details>` con `<summary>` y líneas en blanco alrededor del contenido. Solo para alternativas: nunca la instalación principal ni un aviso de pérdida de datos.
- Lo que pase de 500 KiB se corta.

## 7. Validación

Releer el archivo guardado y comprobar:

- [ ] En 30 segundos se entiende qué es, para quién y cómo empezar.
- [ ] Cada comando, script, versión, puerto y plataforma coincide con el repo.
- [ ] Los enlaces relativos, imágenes y anclas existen; los badges apuntan al workflow o dato correcto.
- [ ] La frase canónica es la misma que en About.
- [ ] Cada sección tiene evidencia y un lector; ninguna repite otra ni un doc enlazado.
- [ ] No hay secretos ni datos privados, tampoco en las capturas.
- [ ] Se conservó la información correcta del README anterior.
