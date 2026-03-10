# Copimodel Studio

Browser-based image & PDF tools. No uploads, no server — everything runs locally in the browser.

## Files

| File | Tool |
|------|------|
| `index.html` | Navigation shell (loads tools in iframe) |
| `EDITOR_IMAGEM.html` | Image editor — crop, resize, adjust |
| `CROP.html` | Batch crop with live preview |
| `RESIZE_MANUAL.html` | Manual resize by exact dimensions |
| `RESIZE_FIT.html` | Batch resize to fit a target size |
| `PDF_para_IMAGEM.html` | PDF → JPG (per page) |
| `IMAGEM_para_PDF.html` | Images → PDF |
| `IMAGEM_para_PNG.html` | Convert any image to PNG |
| `COMBINAR.html` | Combine images / PDFs |
| `MOSAICO.html` | Tile/mosaic image layout |

## Styles & Assets

| File | Purpose |
|------|---------|
| `theme.css` | Shared styles for all tool pages |
| `index.css` | Styles for the navigation shell only |
| `logo.svg` | Brand logo (CorelDRAW export) |

> **Icons** are embedded as inline SVG directly in `index.html` — no external icon folder needed.  
> **Favicon** is an inline data URI SVG — no `favicon.ico` file needed.

## Brand Colors

| Swatch | Hex | Usage |
|--------|-----|-------|
| 🔵 | `#1D88F2` | Blue — secondary accent, focus rings |
| 🔴 | `#E60000` | Red — primary buttons, active states |
| 🟡 | `#FFE605` | Yellow — brand identity (logo only) |

## Usage

### Local (recommended)
Because tools load via `<iframe>`, open via a local server:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

### GitHub Pages
Push to a repo → Settings → Pages → Deploy from `main` branch root.  
Available at `https://<user>.github.io/<repo>/`.
