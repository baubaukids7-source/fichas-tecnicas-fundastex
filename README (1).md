# Generador de fichas técnicas · Fundas de colchón y almohada

Demo desarrollada para **Funcotex** (nombre de demo: Fundastex). Una sola página web que genera la ficha técnica de una funda de colchón o de almohada a partir de un formulario, lista para imprimir o guardar como PDF en A4.

**Abrir:** descarga `index.html` y ábrelo en el navegador. No necesita instalación ni conexión.

## Qué hace

- **Ficha técnica (hoja 1):** datos generales, croquis con las medidas reales, medidas acabadas con tolerancias, materiales, despiece con medidas de corte, consumos (m²) y pesos, cuidado, etiquetado y embalaje.
- **Croquis automático:** se redibuja según la talla, el alto del colchón, la cremallera (3 o 4 lados), el vivo y el logo.
- **Confección y escandallo (hoja 2, opcional):** hilo, puntadas y costuras; metros lineales que hay que pedir según el ancho de cada rollo y el % de merma; coste de materiales por unidad si se indican precios.
- **Avisos de revisión** si falta una medida o una pieza no cabe en el ancho del rollo.
- **Tallas estándar** de colchón (80 a 200 cm) y almohada (70 a 150 cm), además de medida especial.
- **Guardar y cargar** fichas en `.json` y **exportar el despiece** en `.csv` (Excel).

## Cómo usarla

1. Elige la talla y revisa las medidas, los materiales y los acabados.
2. Si quieres el escandallo, rellena los anchos de rollo y los precios (sección 5).
3. Pulsa **Imprimir / Guardar PDF**, con tamaño A4 y márgenes «Ninguno».
4. Para enviar la ficha a un cliente sin costes, desmarca **Incluir hoja 2**.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Generador de fichas técnicas |
| `ficha_FC-CREM-001_ejemplo_v2.pdf` | Ficha de ejemplo: funda de colchón con cremallera perimetral, 150 × 190 × 25 cm |
| `fundas_colchon.json`, `fundas_colchon_variantes.csv` | Datos de referencia del mercado (colección de protectores y fundas de Textura, extraídos el 02/12/2026) |

> Los consumos son teóricos y los precios del ejemplo son orientativos: hay que validarlos con producción antes de usarlos.

---
Desarrollado por **Estetia** · hola@estetiamktmarta.com
