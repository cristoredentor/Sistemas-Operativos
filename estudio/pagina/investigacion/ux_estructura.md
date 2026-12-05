# Estructura UX de la página de estudio (6 días, 1 estudiante)

**Supuesto de diseño:** la página se abre a diario con dos preguntas: «¿qué me toca hoy?» y «¿cuánto me falta?». Toda la estructura sirve a esas dos preguntas. Las recomendaciones son decisiones, no un menú de opciones.

## 1. Navegación principal

| # | Decisión | Por qué | Fuente |
|---|---|---|---|
| 1 | **Pestañas horizontales arriba, visibles siempre (nada de hamburguesa)**: `Inicio · Linux · Windows · VMware · Docker & K8s · Plan` (6 pestañas). | Con pocas secciones de primer nivel basta la barra superior, y esconder la navegación casi reduce a la mitad su descubribilidad. | https://www.nngroup.com/articles/find-navigation-desktop-not-hamburger/ · https://www.nngroup.com/articles/vertical-nav/ |
| 2 | **Barra superior *sticky* y baja (≤56 px)**: título corto, pestañas y una barra de progreso global de 4 px en el borde inferior. Sin transparencia ni animaciones. | Un *sticky header* sólo ayuda si es pequeño (más contenido que adorno) y no distrae. | https://www.nngroup.com/articles/sticky-headers/ |
| 3 | **Cada pestaña muestra su avance en la etiqueta** («Linux 3/8»). | Ver lo que falta motiva a terminar (*goal-gradient*) y deja visible lo pendiente (Zeigarnik). | https://lawsofux.com/goal-gradient-effect/ · https://lawsofux.com/zeigarnik-effect/ |
| 4 | **Una URL con hash por pestaña** (`#linux`) y botón «atrás» funcional; la pestaña activa se recuerda en `localStorage`. | Los usuarios esperan que la web se comporte como las demás webs (Jakob); al recargar se vuelve al mismo sitio. | https://lawsofux.com/jakobs-law/ |
| 5 | **Pestañas con el patrón ARIA** (`role="tablist"`, flechas ←/→, `aria-selected`). | Accesibles con teclado y lector de pantalla sin tener que inventar nada. | https://www.w3.org/WAI/ARIA/apg/patterns/tabs/ |

## 2. Orden de secciones

1. **Inicio** = panel **«Hoy»** arriba (día X/6, cuenta atrás al examen, to-do del día, racha, % global), y debajo **el temario general**: 4 tarjetas de bloque, cada una con su barra de progreso, su importancia y el tiempo estimado; un clic lleva a la pestaña. Lo primero que se ve indica qué es lo importante (*progressive disclosure*): la acción del día va antes que el mapa. https://www.nngroup.com/articles/progressive-disclosure/
2. **Linux → Windows → VMware → Docker & K8s**, en el orden del calendario.
3. **Plan** = calendario de 6 días + metodología. Se consulta una vez al día, así que va al final.

Seis destinos de primer nivel bastan: menos opciones significa decidir más rápido (Hick) y caben en la memoria de trabajo (Miller). https://lawsofux.com/hicks-law/ · https://lawsofux.com/millers-law/

## 3. Progreso, to-do y motivación

- **To-do: en el panel «Hoy» de Inicio**, nunca en una pestaña aparte. En escritorio ancho (≥1200 px) se repite como **columna derecha *sticky*** de unos 280 px en las pestañas de tema, para marcar tareas sin salir del estudio. https://www.nngroup.com/articles/sticky-headers/
- **Progreso en tres niveles**: global (4 px en el header), por bloque (en la etiqueta de la pestaña y en la tarjeta de Inicio) y por concepto (checkbox «Dominado»). Las barras deben contar cosas reales (conceptos dominados), no tiempo. https://lawsofux.com/goal-gradient-effect/
- **La racha, pequeña y secundaria** (una línea en «Hoy»). Un único elemento llamativo por pantalla: el siguiente pendiente (Von Restorff). Si todo destaca, nada destaca. https://lawsofux.com/von-restorff-effect/

## 4. Contenido largo: tarjetas de concepto

- **Las pestañas separan bloques y los acordeones van dentro de cada tarjeta.** Las pestañas aguantan contenido largo y complejo; los acordeones sirven cuando no hace falta abrir varios a la vez. https://www.nngroup.com/articles/tabs-used-right/ · https://www.nngroup.com/articles/accordions-on-desktop/
- **Siempre visible** en cada tarjeta: título como pregunta o afirmación clara, una «idea clave» de 1 o 2 líneas, el diagrama SVG y el checkbox «Dominado». **Plegado** (`<details>`): explicación extendida, ejemplo y comandos, «pregunta de examen». Esconder la respuesta obliga a recordar antes de mirar, que es justo lo que se quiere. https://www.nngroup.com/videos/avoid-accordions/
- **Índice lateral (TOC) *sticky*** a la izquierda dentro de cada pestaña de tema, con ✓ por concepto dominado. Encabezados con sentido propio para facilitar el escaneo en «pastel de capas». https://www.nngroup.com/articles/layer-cake-pattern-scanning/
- Botones «Expandir todo / Plegar todo» para repasar la víspera del examen.

## 5. Botones y objetivos táctiles

- **Mínimo 44×44 px** en checkboxes, pestañas y botones; el mínimo legal AA es 24 px, pero 44 es lo recomendado. https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum · https://developer.apple.com/design/human-interface-guidelines/accessibility
- **«Marcar dominado»: abajo a la derecha de la tarjeta**, ocupando toda la fila de la etiqueta (`<label>` clicable). Es el final natural de la lectura y un blanco grande y cercano (Fitts). https://lawsofux.com/fittss-law/
- Una acción primaria por tarjeta; el resto como enlaces de texto.

## 6. Tipografía, espaciado y color

- **Cuerpo de 17 a 18 px, interlineado 1.6, ancho máximo de 70ch** (entre 50 y 75 caracteres por línea). https://baymard.com/blog/line-length-readability
- Escala de encabezados clara (h1 32 / h2 24 / h3 19 px); 8 px como unidad de espaciado; 24 a 32 px entre tarjetas. Fuente de sistema y monoespaciada para comandos.
- **Color**: un tono por bloque (por ejemplo Linux ámbar, Windows azul, VMware verde azulado, Docker/K8s violeta) en el borde de la pestaña y de la tarjeta, verde reservado para «dominado» y rojo sólo para «examen/urgente». **Nunca el color como única señal**: acompañarlo de ✓, texto o icono. https://www.w3.org/WAI/WCAG22/Understanding/use-of-color
- Contraste mínimo de **4.5:1 en texto y 3:1** en bordes de controles y trazos de SVG. https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum · https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast

## 7. Modo oscuro

**Claro por defecto, seguir `prefers-color-scheme` y ofrecer un interruptor** que se guarde en `localStorage`. Con visión normal se rinde mejor en modo claro, pero NN/g recomienda dejar que cada quien cambie. Los SVG deben usar `currentColor` o variables CSS para que se vean bien en ambos modos. https://www.nngroup.com/articles/dark-mode/ · https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-color-scheme

## 8. Móvil (mobile-first, no mobile-only)

- Las pestañas pasan a ser una **tira horizontal desplazable y *sticky*** (con la activa siempre visible y el borde cortado como pista de que hay más). Nada de hamburguesa. https://www.nngroup.com/articles/find-navigation-mobile-even-hamburger/
- El TOC lateral se convierte en un desplegable «Conceptos ▾» bajo la tira; la columna «Hoy» desaparece (vive en Inicio) y queda un **botón flotante «Hoy (3)»** abajo a la derecha, en la zona del pulgar.
- Una columna y SVG con `width:100%` y `viewBox`. https://www.nngroup.com/articles/mobile-first-not-mobile-only/

## 9. Accesibilidad mínima

Usar `<button>`, `<label>` y `<details>` nativos; foco visible; navegación completa con teclado; `<title>`/`<desc>` en cada SVG; `prefers-reduced-motion` para desactivar las animaciones de progreso; `lang="es"`; los encabezados no deben saltarse niveles. https://www.w3.org/WAI/WCAG22/quickref/

## 10. Wireframe

**Escritorio (≥1200 px)**
```
+--------------------------------------------------------------------------+
| SO Final · Día 3/6 · faltan 3d  [Inicio][Linux 3/8][Windows 0/6][VMware][Docker&K8s][Plan] (◐)|
|█████████████████░░░░░░░░░░░░░░░░░░░░░░░ 42% global          (sticky 56px)|
+--------------+-------------------------------------------+---------------+
| CONCEPTOS    | ## Procesos e hilos                        | HOY · Día 3   |
| ✓ Arranque   | Idea clave: ... (1-2 líneas)               | [ ] Linux 4-6 |
| ✓ Procesos   | +------------- SVG diagrama ------------+  | [x] Repaso    |
| > Memoria    | |                                       |  | [ ] Quiz      |
|   Permisos   | +---------------------------------------+  | Racha: 3 días |
|   Systemd    | ▸ Explicación completa                     | ▓▓▓░ Linux    |
| (sticky TOC) | ▸ Ejemplo / comandos                       | (sticky rail) |
|              | ▸ Pregunta de examen                       |               |
| [Expandir    |                     [ ☐ Marcar dominado ]  |               |
|  todo]       | ------------------------------------------ |               |
|              | ## Memoria virtual ...      (máx. 70ch)    |               |
+--------------+-------------------------------------------+---------------+
```

**Móvil (<640 px)**
```
+----------------------------+
| SO Final · Día 3/6     (◐) |
| [Inicio][Linux 3/8][Wind…→ |  <- tira desplazable sticky
| ██████████░░░░░░░ 42%      |
+----------------------------+
| Conceptos ▾  (2/8)         |
+----------------------------+
| ## Procesos e hilos        |
| Idea clave: ...            |
| +------------------------+ |
| |      SVG 100%          | |
| +------------------------+ |
| ▸ Explicación              |
| ▸ Ejemplo                  |
| ▸ Pregunta de examen       |
| [ ☐ Marcar dominado  44px ]|
| -------------------------- |
| ## Memoria virtual ...     |
|                  ( Hoy 3 ) |  <- FAB zona del pulgar
+----------------------------+
```
