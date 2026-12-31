# Reference — Inspección del repositorio

Una sola inspección alimenta el README y el panel de GitHub.

## Root real

El código puede estar en un subdirectorio (`repo/app/package.json`). Localizar los manifests antes de asumir rutas y comandos.

## Qué leer

| Tema | Archivos |
|---|---|
| Proyecto | README (GitHub muestra `.github/`, luego raíz, luego `docs/`), `LICENSE`, `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md` |
| Manifests | `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `Package.swift`, `*.xcodeproj`, `pubspec.yaml`, `tauri.conf.json`, y su lockfile |
| Código central | punto de entrada, rutas o comandos, acceso a datos |
| Automatización | `.github/workflows/`, `scripts/`, `Makefile`, `justfile` |
| Infraestructura | `Dockerfile`, `compose.yml`, `netlify.toml`, `vercel.json`, `fly.toml` |
| Configuración | `.env.example` y equivalentes; nunca valores de `.env` |
| Documentación | `docs/`, `specs/`, `adr/`, imágenes existentes |

## Fuente de verdad

Si dos fuentes se contradicen, gana la primera: código y configuración activos → tests → scripts y CI → manifests → documentación reciente → README → archivos legacy.

Contradicciones frecuentes: versión del framework, puerto, gestor de paquetes frente al lockfile, trigger de CI, base de datos.

## Registro de hechos

Anotar cada dato que se vaya a publicar con su estado:

| Estado | Uso |
|---|---|
| Verificado (`archivo:línea` o comando) | Se publica |
| Dicho por el usuario | Se publica |
| Dudoso | Se reporta, no se publica |
| Falta | Se omite o se reporta |

Cubrir: qué hace, para quién, plataformas, instalación, primer uso, versión, licencia, web y datos que guarda.

## README existente

- Clasificar su contenido: correcto, desactualizado, falso, histórico o faltante. Conservar lo correcto, sobre todo el conocimiento del dominio.
- Buscar tests o scripts que dependan de su texto o que lo generen antes de editarlo.
- No presentar código o documentación legacy como actual.
