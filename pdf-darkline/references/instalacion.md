# Instalación de herramientas

Recomendar solo lo que falta para la tarea pedida. Mostrar el comando y esperar aprobación.

## Qué paquete da cada herramienta

| Herramienta | Paquete Homebrew | Paquete apt (Debian/Ubuntu) |
|---|---|---|
| `pdfinfo`, `pdftotext`, `pdftoppm`, `pdfimages`, `pdffonts`, `pdfsig`, `pdftohtml` | `poppler` | `poppler-utils` |
| `qpdf` | `qpdf` | `qpdf` |
| `gs` | `ghostscript` | `ghostscript` |
| `ocrmypdf` (+ español) | `ocrmypdf tesseract-lang` | `ocrmypdf tesseract-ocr-spa` |
| `img2pdf` | `img2pdf` | `img2pdf` |
| `magick` | `imagemagick` | `imagemagick` |
| `pandoc` | `pandoc` | `pandoc` |
| `weasyprint` | `weasyprint` | `weasyprint` |
| `soffice` | `--cask libreoffice` | `libreoffice` |

## Todo de una vez

macOS:

```bash
brew install poppler qpdf ghostscript ocrmypdf tesseract-lang img2pdf imagemagick pandoc weasyprint
brew install --cask libreoffice
```

Debian/Ubuntu:

```bash
sudo apt install poppler-utils qpdf ghostscript ocrmypdf tesseract-ocr-spa img2pdf imagemagick pandoc weasyprint libreoffice
```

## Darkline

App de PDF para macOS con servidor MCP. Si el usuario la tiene instalada y no está conectada, el servidor se agrega al cliente MCP así:

```json
{
  "mcpServers": {
    "darkline": {
      "command": "/Applications/Darkline.app/Contents/MacOS/Darkline",
      "args": ["--mcp"]
    }
  }
}
```

En Claude Code: `claude mcp add darkline -- /Applications/Darkline.app/Contents/MacOS/Darkline --mcp`.
