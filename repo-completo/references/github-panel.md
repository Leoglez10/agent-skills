# Reference — Panel de GitHub

Contenido: 1. Leer · 2. Guardar · 3. Descripción · 4. Web · 5. Topics · 6. Aplicar · 7. Releases · 8. Archivos de comunidad · 9. Pasos manuales · 10. Restaurar

`R` es `OWNER/REPO`. Definir las variables en la misma llamada de shell que las usa.

## 1. Leer

```bash
R=$(gh repo view --json nameWithOwner --jq .nameWithOwner)
gh repo view "$R" --json nameWithOwner,description,homepageUrl,repositoryTopics,isPrivate,isArchived,isFork,viewerCanAdminister,defaultBranchRef,latestRelease,usesCustomOpenGraphImage,licenseInfo,isSecurityPolicyEnabled
gh release list -R "$R" --limit 5
git ls-remote --tags origin
```

Con varios remotos, confirmar que `R` es el repo que pidió el usuario. Aplicar los gates de `SKILL.md` antes de seguir.

## 2. Guardar

```bash
B="$(git rev-parse --absolute-git-dir)/repo-completo"; mkdir -p "$B"
F="$B/$(date +%Y%m%d-%H%M%S).json"
gh repo view "$R" --json nameWithOwner,description,homepageUrl,repositoryTopics > "$F" && test -s "$F" && echo "$F"
```

Queda dentro de `.git/`, fuera de los commits. Si falla, no escribir nada.

## 3. Descripción

- Usar la frase canónica: qué es o qué hace, más plataforma o lenguaje. Apuntar a 40–90 caracteres.
- No empezar con el nombre del repo, sin marketing ni emojis de relleno.
- Incluir las palabras que alguien buscaría: por defecto, la búsqueda de GitHub mira nombre, descripción y topics, no el README.
- Reemplazar si está vacía, es de plantilla, no dice qué hace o el código la contradice. Si ya cumple, dejarla.

| Mal | Bien |
|---|---|
| `My project` | `macOS system monitor in your menu bar` |
| `Una potente solución integral` | `CLI que sugiere rutas e historial de zsh sin IA` |

## 4. Web

Usar el primer candidato que pase la comprobación:

1. `homepage` del manifest, si no apunta al propio repo;
2. sitio o docs propios enlazados en el README, o el dominio de `CNAME`;
3. GitHub Pages: `gh api "repos/$R/pages" --jq .html_url` (un 404 significa que no hay Pages);
4. deploy de **producción**:

```bash
gh api "repos/$R/deployments?environment=production&per_page=1" --jq '.[0].id'
gh api "repos/$R/deployments/ID/statuses" --jq '.[0].environment_url'
```

5. página del paquete publicado (npm, crates.io, PyPI), si es una librería o CLI.

```bash
curl -sSL -o /dev/null --max-time 15 -w '%{http_code} %{url_effective}\n' "$URL"
```

- Aceptar solo un `200` cuyo contenido sea de este proyecto. Descartar localhost, previews, páginas de login, dominios ajenos y el propio repo.
- Si el repo es privado, no publicar una URL que solo aparezca en sus deploys.
- Si ya hay una web, cambiarla solo con un `404`, `410` o dominio inexistente confirmado. Un timeout no es prueba.
- Sin candidato válido, dejarla vacía y reportarlo.

## 5. Topics

Objetivo: 5–12, máximo 20. Solo minúsculas, números y guiones, hasta 50 caracteres.

Cubrir estas capas, cada una con evidencia:

| Capa | Fuente | Ejemplos |
|---|---|---|
| Plataforma | targets, CI, instalador | `macos`, `linux` |
| Lenguaje y framework | manifest | `rust`, `tauri`, `swiftui` |
| Tipo | estructura | `cli`, `desktop-app`, `menubar-app` |
| Dominio | funciones reales | `hotkeys`, `launcher`, `invoicing` |

Entre sinónimos, preferir el más usado:

```bash
gh api "search/repositories?q=topic:menubar-app&per_page=1" --jq .total_count
```

- Conservar los actuales que sean ciertos; quitar solo los que el código contradiga y listarlos en el reporte.
- En un repo privado, usar solo topics con conteo público mayor que 0 y que no revelen nombres internos.
- No usar tendencias sin relación (`ai`, `awesome`, `hacktoberfest`) ni el nombre del usuario.
- Si se publica un paquete, comparar con `keywords` del manifest y reportar diferencias.

## 6. Aplicar

Enviar solo los campos que cambian:

```bash
gh repo edit "$R" --description "$DESC"
gh repo edit "$R" --homepage "$URL"
gh repo edit "$R" --add-topic a,b,c
gh repo edit "$R" --remove-topic x
```

Releer con el comando del paso 1 y comparar. Si un campo falla, seguir con los demás y reportar el error textual.

## 7. Releases

Primero, qué se dispararía:

```bash
grep -nE '^ *(on|push|create|release|tags|branches|types|workflow_run):|^on:' .github/workflows/*.y*ml
```

Leer el bloque `on:` completo de cada archivo; el grep solo orienta. Un release publicado dispara `release`; un tag nuevo puede disparar además `create` y `push` (con filtro `tags`, o sin filtros).

| Situación | Acción |
|---|---|
| Ya hay release de la última versión | Nada |
| Tag remoto sin release y ningún workflow escucha `release` | Publicar para ese tag |
| Sin tag, versión real en el manifest de la rama por defecto y ningún workflow escucha `release`, `create` ni `push` de tags | Publicar creando el tag |
| Algún workflow se dispararía | No publicar; reportar el workflow y el comando |
| Sin versión, `0.0.0`, versiones contradictorias o CI fallando | No publicar; reportar el motivo |
| Repo de solo documentación, configuración o skills sin versión global | N/A |

```bash
# Tag existente
gh release create "$TAG" -R "$R" --verify-tag --title "$TAG" --generate-notes
# Tag nuevo, sobre el commit remoto que contiene esa versión
SHA=$(gh api "repos/$R/commits/$BRANCH" --jq .sha)
gh release create "$TAG" -R "$R" --target "$SHA" --title "$TAG" --generate-notes
```

- Seguir el formato de los tags existentes; sin tags, `vX.Y.Z`. Marcar `--prerelease` si la versión lo es.
- No compilar ni adjuntar binarios locales. En una app o CLI, reportar que el release no trae instalador.
- Un release avisa a quienes siguen el repo y no se deshace del todo: crear uno por versión y nunca borrar ni reescribir los existentes.

## 8. Archivos de comunidad

```bash
gh api "repos/$R/community/profile" --jq '{health: .health_percentage, files: (.files | map_values(. != null))}'
```

`issue_template` puede salir `false` aunque existan formularios `.yml`: comprobar `.github/ISSUE_TEMPLATE/`.

| Falta | Acción |
|---|---|
| `LICENSE` | Reportar; la elige el usuario |
| `SECURITY.md` | Reportar; necesita un contacto real |
| `CONTRIBUTING.md`, plantillas | Proponer solo si el proyecto acepta contribuciones |

Reportar también basura versionada: `git ls-files | grep -E '(^|/)(\.DS_Store|node_modules/|\.env$)'`.

## 9. Pasos manuales

Sin API conocida. Incluir solo los que falten:

- **Social preview** (`usesCustomOpenGraphImage: false`): Settings → General → Social preview → Edit. PNG o JPG, 1280×640, menos de 1 MB.
- **Ocultar Releases, Packages o Deployments vacíos:** engranaje de About → desmarcar en "Include in the home page".

## 10. Restaurar

Dar en el reporte los comandos con los valores guardados en `$F`:

```bash
gh repo edit "$R" --description "$(jq -r '.description // ""' "$F")" --homepage "$(jq -r '.homepageUrl // ""' "$F")"
jq '{names: [(.repositoryTopics // [])[].name]}' "$F" | gh api -X PUT "repos/$R/topics" --input -
```

El `PUT` reemplaza todos los topics; `--add-topic` dejaría los nuevos. Un release no entra en esta restauración.
