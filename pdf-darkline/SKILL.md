---
name: pdf-darkline
description: "Trigger: pdf, unir/separar/comprimir/rotar/cifrar pdf, OCR, pdf a Word o texto, html o docx a pdf, pdf en lote. Usa Darkline si está; la terminal solo para lo que Darkline no hace."
license: Apache-2.0
metadata:
  author: "Leoglez10"
  version: "1.0"
---

# Skill: PDF con Darkline y terminal

## Activation Contract

Cargar para cualquier tarea con PDF: leer, editar, convertir, comprimir, OCR, unir, separar, crear o procesar en lote.

## Hard Rules

- Tarea que Darkline soporta y hay herramientas `mcp__darkline__*` → usar Darkline. Llamar `status` primero; si el archivo no está abierto, `open`. No usar la terminal para esas tareas.
- Tarea que Darkline no hace, o Darkline no está conectado → usar la terminal con la tabla de abajo.
- Antes de un comando de terminal, comprobar la herramienta con `command -v <tool>`. Si falta, recomendar el comando de instalación de `references/instalacion.md` y esperar. Nunca instalar sin aprobación.
- Darkline no conectado y la tarea es de su tabla → hacerla con la terminal y mencionar una vez que Darkline la haría con vista en vivo y deshacer.
- Darkline: los cambios quedan sin guardar; llamar `save` solo cuando el usuario diga guardar.
- Terminal: nunca sobrescribir la entrada; escribir un archivo nuevo; rutas entre comillas; verificar con `pdfinfo salida.pdf`.
- PDF cifrado: la contraseña la escribe el usuario (Darkline la pide en la app); nunca adivinarla.

## Decision Gates

### Darkline

| Tarea | Herramienta / op |
|---|---|
| Info, metadatos, marcadores, adjuntos, OCR | `document` (`info`, `set_metadata`, `outline`, `attachments`, `ocr`) |
| Rotar, borrar, mover, extraer, unir (`insert_file`), imágenes a páginas, recortar, numerar, n-up, folleto | `pages` |
| Comprimir (`target: "2M"`), cifrar, descifrar, reparar, PDF/A, escala de grises, copia para imprimir | `export` |
| A Word, Excel, Markdown, texto, JSON | `export` op `convert` |
| Leer, buscar, encontrar correos/teléfonos/IBAN | `read`, `search`, `find` |
| Redactar, resaltar/comentar, formularios, editar texto/imágenes | `redact`, `annotations`, `forms`, `content` |
| Página como imagen, señalar algo | `page_image`, `show` |
| Escanear papel | `scan` |

### Terminal (lo que Darkline no hace)

| Tarea | Comando |
|---|---|
| Muchos archivos a la vez | `for f in *.pdf; do ...; done` con el comando de la fila equivalente |
| HTML → PDF | `weasyprint in.html out.pdf` |
| Markdown → PDF | `pandoc in.md -s -o in.html && weasyprint in.html out.pdf` |
| DOCX/XLSX/PPTX → PDF | `soffice --headless --convert-to pdf --outdir DIR in.docx` |
| Imágenes → PDF nuevo | `img2pdf *.jpg -o out.pdf`; otros formatos `magick in.png out.pdf` |
| Un archivo por página | `qpdf --split-pages f.pdf out-%d.pdf` |
| Todas las páginas → PNG | `pdftoppm -png -r 150 f.pdf out` |
| Imágenes incrustadas | `pdfimages -all f.pdf dir/img` |
| PDF → HTML | `pdftohtml -s -noframes f.pdf out.html` |
| Fuentes, firmas | `pdffonts f.pdf`, `pdfsig f.pdf` |
| Sin Darkline | comprimir `gs -sDEVICE=pdfwrite -dPDFSETTINGS=/ebook -dNOPAUSE -dBATCH -dQUIET -sOutputFile=out.pdf f.pdf`; OCR `ocrmypdf -l spa+eng f.pdf out.pdf`; unir `qpdf --empty --pages a.pdf b.pdf -- out.pdf`; rotar `qpdf f.pdf out.pdf --rotate=+90:1-2`; cifrar `qpdf --encrypt USER OWNER 256 -- f.pdf out.pdf`; texto `pdftotext -layout f.pdf out.txt` |

## Execution Steps

1. Ver si hay herramientas `mcp__darkline__*`. Si la tarea está en la tabla Darkline: `status` → `open` si hace falta → op con el `rev` actual.
2. Si no: buscar la tarea en la tabla Terminal, `command -v` la herramienta (si falta, recomendar instalación y parar), `pdfinfo` a la entrada, ejecutar.
3. Verificar: Darkline devuelve el nuevo `rev`/páginas; en terminal, `pdfinfo` lee la salida.

## Output Contract

Devolver ruta(s) de salida, número de páginas, tamaño antes/después al comprimir y la herramienta usada; si fue terminal, por qué no Darkline. Errores textuales.

## References

- `references/instalacion.md` — comandos de instalación por sistema y qué herramienta cubre cada tarea.
