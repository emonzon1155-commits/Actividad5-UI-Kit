# UI Kit & Design System — Sistema de Control de Rescates Animales

Biblioteca de componentes visuales reutilizables construida con **CSS3 puro** (sin frameworks externos) para el Sistema de Control de Rescates y Adopciones Animales (Actividad #5 — Desarrollo de Sistemas Informáticos, UTM).

## Estructura del Proyecto
- `index.html`: Catálogo interactivo de demostración de los componentes del Design System.
- `style.css`: Hoja de estilos principal con variables `:root`, modelo de cajas, pseudoclases y reglas responsivas.
- `README.md`: Guía rápida de implementación y clases reutilizables.

## Guía Rápida de Clases CSS

1. **Botones (`.btn`):**
   - Base: `<button class="btn btn-primary">Texto</button>`
   - Variantes: `.btn-primary`, `.btn-secondary`, `.btn-danger` (incluyen estados `:hover` y `:focus`).

2. **Formularios (`.form-group`, `.form-control`):**
   - Aplicar `.form-control` sobre etiquetas `<input>` y `<select>` para bordes redondeados, `padding` uniforme y resaltado al recibir el foco.

3. **Etiquetas de Urgencia / Badges (`.badge`):**
   - Variantes: `.badge-high` (Alta), `.badge-medium` (Media), `.badge-low` (Baja).

4. **Tarjetas de Animales (`.card`):**
   - Estructura modular compuesta por `.card`, `.card-header`, `.card-body` y `.card-footer` con `box-shadow` y transición suave.