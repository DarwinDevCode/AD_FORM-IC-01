# AD_FORM-IC-01

Análisis de caso de Khan Academy (proyecto Goliath) para Aplicaciones Distribuidas, UTEQ.

## Compilación

- **Compilador:** `pdflatex`
- **Archivo principal:** `main.tex`
- **Bibliografía:** `referencias.bib` con `biblatex` (`backend=biber`, `style=ieee`)

Orden exacto de compilación, desde la raíz del repositorio:

```
pdflatex main
biber main
pdflatex main
pdflatex main
```

La hoja de entrega del SGA no tiene bibliografía. Se compila sola:

```
cd entrega_sga
pdflatex entrega_sga
```

## Paquetes y dependencias

Distribución usada: MiKTeX (sirve también TeX Live). Se necesitan `pdflatex` y `biber`.

| Paquete | Uso |
|---|---|
| `fontenc` (T1), `inputenc` (utf8), `lmodern` | Codificación y fuente Latin Modern |
| `babel` (`spanish`, `es-noquoting`) | Idioma español |
| `geometry` | Tamaño A4 y márgenes de 2 cm (2,5 cm en `entrega_sga`) |
| `graphicx` | Figura con las capturas de la fuente principal (`capturas/`) |
| `csquotes` | Comillas en citas textuales, requerido por `biblatex` |
| `biblatex` + `biblatex-ieee` | Referencias en estilo IEEE, procesadas con `biber` |
| `hyperref` | Enlaces y URL |

## Archivos

- `main.tex`, `main.pdf`: carátula, análisis de una página, referencias y anexo de evidencias.
- `referencias.bib`: fuentes oficiales del caso y artículos académicos con DOI.
- `entrega_sga/entrega_sga.tex`, `entrega_sga/entrega_sga.pdf`: hoja de una página para subir al SGA.
- `capturas/fuente_principal_01.png`, `capturas/fuente_principal_02.png`: capturas de la fuente principal usadas en el anexo.
