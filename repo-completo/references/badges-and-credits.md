# Reference — Badges y créditos

Un badge y un crédito son afirmaciones verificables: sin dato comprobable detrás, no van.

## Badges

Usar de 0 a 4; en perfil `completo`, hasta 8 en dos filas. Cada uno responde una pregunta del lector:

| Badge | Requiere |
|---|---|
| CI | Workflow real que corre en la rama por defecto |
| Versión | Release o paquete publicado |
| Licencia | Archivo `LICENSE` |
| Plataforma | Targets del instalador o matriz de CI |
| Descargas | Paquete o assets publicados |
| Cobertura | Reporte real y accesible |
| Rasgo distintivo (`100% offline`) | Código que lo demuestre: sin fetch, SDKs, telemetría ni analytics |

Fuera: badges decorativos, datos repetidos, "passing" escrito a mano y una colección de logos del stack. Lenguaje o framework, solo si cambia la decisión del lector.

Preferir los dinámicos, que no caducan:

```markdown
[![CI](https://github.com/OWNER/REPO/actions/workflows/ARCHIVO.yml/badge.svg?branch=main)](https://github.com/OWNER/REPO/actions/workflows/ARCHIVO.yml)
[![Versión](https://img.shields.io/github/v/release/OWNER/REPO)](https://github.com/OWNER/REPO/releases)
[![Licencia](https://img.shields.io/github/license/OWNER/REPO)](LICENSE)
```

- Confirmar el nombre del workflow y la rama por defecto.
- Enlazar cada badge al dato que lo respalda; nunca a `#`.
- El texto alternativo describe el dato.
- Badge estático: `https://img.shields.io/badge/ETIQUETA-MENSAJE-COLOR`. Escapar espacio como `_`, `-` como `--`, `_` como `__`, y codificar acentos, `|` (`%7C`) y `%` (`%25`).
- Los `img.shields.io/github/*` no funcionan en repos privados.

## Créditos

Obligatorios si el proyecto es un fork, port o adaptación, parte de una plantilla, o incluye código, una skill o un diseño de terceros. Las dependencias normales no se listan.

Comprobar el origen con `git remote -v`, `git log --reverse`, `git shortlog -sne`, `LICENSE*`, `NOTICE*` y el manifest.

Decir siempre:

1. qué se tomó;
2. de dónde, con enlace;
3. quién lo hizo;
4. qué cambió este repo;
5. qué licencia tiene el origen.

```markdown
## Créditos

Basado en [Nombre original](https://github.com/owner/repo), de [Autor](https://github.com/autor), con licencia MIT.
Este repositorio añade almacenamiento en SQLite y soporte para Windows. El aviso de copyright original se conserva en [LICENSE](LICENSE).
```

- No borrar avisos de copyright, `LICENSE` ni `NOTICE` del origen.
- Un derivado de GPL o AGPL no puede pasar a MIT.
- Si el origen no tiene licencia, decirlo: no se puede asumir reutilización libre.
- No escribir "inspirado en" cuando se copió código.
- No atribuir autoría solo por el dueño del repo si hay más contribuidores.
