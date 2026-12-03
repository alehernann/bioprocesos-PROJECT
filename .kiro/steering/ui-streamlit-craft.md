---
inclusion: fileMatch
fileMatchPattern: ["app/**/*.py", ".streamlit/**/*.toml"]
---

# Craft de UI para Streamlit y Plotly

## Identidad y contención

- Preservar Newsreader, IBM Plex Sans e IBM Plex Mono, con la misma jerarquía editorial en claro y oscuro.
- No animar gráficas Plotly, tablas, métricas, pestañas, datos funcionales ni superficies que reaparecen en cada rerun. No usar fade-ins ni staggers.
- No añadir spinner o shimmer artificial a operaciones menores de 300 ms. La simulación tarda aproximadamente 8.5 ms; el único spinner permitido acompaña el pytest real de la pestaña 5.
- No crear bucles infinitos como `pulse`, `glow` o `shimmer`.

## Movimiento e interacción

- Definir `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` y `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)` en `:root`.
- No usar `ease-in` ni `transition: all`; declarar cada propiedad. Toda interacción debe durar menos de 300 ms.
- El estado activo de botones dura 120–160 ms y usa `transform: scale(0.97)` con `var(--ease-out)`. Hover de color o borde: máximo 150 ms con `ease`.
- No animar `width`, `height`, `padding`, `margin`, `top`, `left`, `box-shadow` ni otra propiedad de layout o repintado pesado. No usar `scale(0)`, animar variables CSS heredadas en padres ni declarar `will-change` preventivo.
- Encerrar todo `:hover` en `@media (hover: hover) and (pointer: fine)`.
- En `@media (prefers-reduced-motion: reduce)`, retirar transformaciones de movimiento y conservar transiciones suaves de color u opacidad.

## Legibilidad, superficies y acceso

- Usar `font-variant-numeric: tabular-nums` en valores y deltas de métricas, detalles de chips, tablas y bloques de código o auditoría.
- Aplicar `letter-spacing: -0.02em` a `h1` y `h2`. Limitar `max-width: 65ch` únicamente a `.bp-lead` y `.bp-note`.
- Mantener tres niveles: lienzo, tarjeta y panel interno/código. Separarlos con hairlines `rgba(...)`, radios sobrios y coherentes, y sin claves muertas en `_palette()`.
- Verificar WCAG 2.1 AA en ambos temas: razón mínima 4.5:1 para texto normal y 3.0:1 para texto grande o controles.
- Usar selectores semánticos estables de Streamlit o clases `.bp-*`; nunca clases hash `.st-emotion-cache-*`.
- Mantener Plotly sincronizado con el tema activo, sin animación, con ejes y hover legibles y sin alterar datos ni anclajes regulatorios de leyendas.
