---
name: repo-completo
description: "Trigger: readme, documentar proyecto, mejorar repo, repo completo, presentación del repo, About, topics, tags, web, releases, social preview. Escribe el README y completa el panel de GitHub con datos verificados."
argument-hint: "[readme | presentacion | todo]"
license: Apache-2.0
metadata:
  author: "Leoglez10"
  version: "3.0"
---

# Skill: Repo completo

## Activation Contract

| Modo | El usuario pide | Alcance |
|---|---|---|
| `readme` | crear, mejorar o actualizar el README | Solo archivos locales |
| `presentacion` | About, topics, tags, web, releases, social preview | Solo GitHub |
| `todo` | mejorar o completar el repo, o no precisa | README y después GitHub |

Una pregunta o una auditoría es de solo lectura: responder sin cambiar nada.

## Hard Rules

1. **Verificar antes de afirmar.** Comandos, versiones, puertos, rutas, plataformas, funciones, licencia y URLs salen del repo o de una comprobación. Lo que no se pueda probar se omite o se reporta como pendiente.
2. **Aplicar sin preguntar.** En `presentacion` y `todo`, ejecutar About, web, topics y releases directamente, solo en el repo actual o en el que nombró el usuario, y reportar al final.
3. **Guardar el estado previo antes de la primera escritura en GitHub.** Si no se puede guardar, no escribir.
4. **Conservar lo que ya está bien.** Cambiar solo lo vacío, genérico o contradicho por el código.
5. **No publicar paquetes por accidente.** Leer `.github/workflows/` antes de crear un release; si uno se dispararía, no crearlo y reportarlo.
6. **Nunca** cambiar visibilidad, elegir licencia, inventar un contacto de seguridad, publicar secretos, ni hacer commit o push sin que lo pidan.
7. **Sección sin evidencia o sin lector, fuera.** Ante la duda, omitirla.

## Decision Gates

| Situación | Acción |
|---|---|
| Sin remoto en GitHub o `gh` sin sesión | Trabajar en local y reportar el panel como no aplicado |
| Sin permiso de administración, repo archivado, o fork que el usuario no nombró | No escribir en GitHub; entregar los comandos |
| Repo privado | Topics solo genéricos y ya usados por otros repos: sus nombres son públicos. Nunca nombres internos, de clientes o de proyectos |
| `README.md` con cambios sin commit | Editar encima sin perderlos y avisarlo |
| README existente | Conservar lo correcto y corregir lo falso |
| Operadores no técnicos, o el usuario pide un README completo | Perfil `completo` de `readme-structure.md` |
| El proyecto deriva de otro | Créditos obligatorios (`badges-and-credits.md`) |

## Execution Steps

1. Elegir el modo e inspeccionar una sola vez con `references/repository-inspection.md`.
2. Escribir la **frase canónica**: qué hace y para quién o en qué plataforma, 40–120 caracteres (ideal, menos de 90). Se usa igual en el README y en About.
3. `readme` o `todo`: elegir perfil y secciones con `references/readme-structure.md`, cargar solo las demás referencias que apliquen, redactar y pasar su validación.
4. `presentacion` o `todo`: seguir `references/github-panel.md` (leer, guardar, aplicar, releer).
5. Reportar.

## Output Contract

```text
README: <secciones añadidas, corregidas y quitadas>
GitHub:
  Campo | Antes | Después | Fuente
Estado previo: <ruta> · Restaurar: <comando>
Pasos manuales: <solo los que no tienen API>
Pendiente: <no verificado u omitido, con motivo>
```

Marcar como aplicado solo lo confirmado al releer. Omitir las líneas que no apliquen al modo.

## References

| Archivo | Cargar cuando |
|---|---|
| `references/repository-inspection.md` | Siempre |
| `references/github-panel.md` | Modo `presentacion` o `todo` |
| `references/readme-structure.md` | Modo `readme` o `todo` |
| `references/badges-and-credits.md` | El README lleva badges o el proyecto deriva de otro |
| `references/user-documentation.md` | Lo usan u operan personas no técnicas |
| `references/developer-documentation.md` | Otros van a compilarlo o modificarlo |
| `references/data-and-security.md` | Guarda datos, tiene autenticación, secretos o respaldos |
| `references/skill-projects.md` | El repo es una skill, colección o plugin de agente |
