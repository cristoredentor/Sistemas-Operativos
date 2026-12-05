# Motivación para 6 días de estudio intensivo: técnicas con evidencia → features de la página

Prioridad: **[ALTA]** = vale mucho en una ventana de 6 días · **[MEDIA]** · **[EVITAR / con cuidado]**. Todo se guarda en `localStorage` bajo una sola clave (`estudio.v1`) que contiene un objeto JSON.

## 1. Planes "si-entonces" + WOOP [ALTA]
**Qué es:** escribir *cuándo/dónde* harás algo ("Si son las 9:00 y termino de desayunar, entonces abro Paginación") y, antes, contrastar deseo con obstáculo (WOOP: Wish, Outcome, Obstacle, Plan).
**Evidencia:** meta-análisis de 94 estudios, d = 0.65 sobre logro de metas (Gollwitzer & Sheeran, 2006): https://kops.uni-konstanz.de/entities/publication/2e749bfb-8533-437c-8203-7e788c910c5f . MCII mejoró el estudio de universitarios para un parcial (Duckworth et al., 2013): https://www.psy.uni-hamburg.de/arbeitsbereiche/paedagogische-psychologie-und-motivation/personen/oettingen-gabriele/dokumente/duckworth-kirby-oettingen-2013.pdf
**Feature:** tarjeta "Plan de hoy" al abrir el día: 4 campos cortos (Deseo, Mejor resultado, Obstáculo principal, Si [obstáculo] → entonces [acción]). Guarda `days[i].woop = {wish, outcome, obstacle, ifThen}`. Se muestra fija arriba del to-do del día; si está vacía, aparece un aviso discreto (sin bloquear).

## 2. Barra de progreso con gradiente de meta [ALTA]
**Qué es:** el esfuerzo aumenta al acercarse a la meta; incluso el progreso "regalado" acelera el avance.
**Evidencia:** tarjetas de café con 2 sellos de bonus se completaron más rápido (Kivetz, Urminsky & Zheng, 2006): https://business.columbia.edu/faculty/research/goal-gradient-hypothesis-resurrected-purchase-acceleration-illusionary-goal . Matiz: la motivación decae "a la mitad" (Bonezzi et al., 2011): https://pubmed.ncbi.nlm.nih.gov/21474842/
**Feature:** dos barras: *Hoy* (tareas hechas / tareas del día) y *Temario* (subtemas dominados / total, ponderado por importancia del mapa de temas). Para combatir el bache del 50 %, en la primera mitad mostrar "llevas X %" y en la segunda "faltan N tareas". Arrancar con la tarea "Armar mi plan" ya marcada (progreso inicial honesto). Se recalcula en cada check.

## 3. Pequeñas victorias / principio de progreso [ALTA]
**Qué es:** el avance diario en trabajo significativo es el mayor motor de motivación; los retrocesos pesan igual de fuerte.
**Evidencia:** ~12,000 diarios de 238 profesionales (Amabile & Kramer, 2011): https://www.library.hbs.edu/working-knowledge/how-small-wins-unleash-creativity
**Feature:** tareas atómicas (≤ 45 min, verbo + objeto: "Resolver 3 ejercicios de TLB"). Al cerrar el día, un "Diario de victorias" de 1 línea (`days[i].win`) y una lista de "Lo que ya domino" que crece. Micro-celebración (animación breve + mensaje) al completar una tarea; algo más grande al cerrar un tema completo.

## 4. Countdown visible + hitos [ALTA]
**Qué es:** un plazo cercano y visible reduce la procrastinación; los plazos intermedios ayudan más que uno solo al final.
**Evidencia:** los plazos espaciados mejoraron el desempeño frente a un único plazo final (Ariely & Wertenbroch, 2002): https://pubmed.ncbi.nlm.nih.gov/12009041/ (ojo: una réplica parcial no confirmó el Estudio 2).
**Feature:** cabecera con "Examen en 4 d 06 h" (`examDate` guardada; se actualiza con `setInterval` cada minuto) y una línea de hitos por día ("Día 3: terminar Memoria"). Al pasar un hito completado: insignia del tema + confeti breve. Mostrar días restantes, no horas, si faltan > 24 h (menos ansiedad).

## 5. Autocompasión + nuevo comienzo en vez de racha rota [ALTA]
**Qué es:** tratar un mal día con amabilidad aumenta el esfuerzo posterior; los "puntos de corte" temporales (día nuevo, mañana) reactivan la motivación.
**Evidencia:** tras un examen difícil, quienes recibieron un mensaje autocompasivo estudiaron más tiempo (Breines & Chen, 2012): https://pubmed.ncbi.nlm.nih.gov/22645164/ . Efecto *fresh start* (Dai, Milkman & Riis, 2014): https://faculty.wharton.upenn.edu/wp-content/uploads/2014/06/Dai_Fresh_Start_2014_Mgmt_Sci.pdf
**Feature:** si un día pasado quedó < 50 %, al abrir la página: "Ayer fue difícil, es normal en una semana así. Hoy es un día nuevo: ¿mover las 2 tareas pendientes más importantes a hoy?" [Mover] [Descartar]. Nunca mostrar texto rojo de "fallaste". Guarda `days[i].rescheduledFrom`.

## 6. Autonomía y competencia (SDT) [MEDIA-ALTA]
**Qué es:** la motivación autónoma crece cuando uno elige y se siente capaz; la competencia es el predictor más fuerte.
**Evidencia:** Ryan & Deci (2020): https://selfdeterminationtheory.org/wp-content/uploads/2020/04/2020_RyanDeci_CEP_PrePrint.pdf ; meta-análisis de antecedentes (Bureau et al., 2022): https://pmc.ncbi.nlm.nih.gov/articles/PMC8935530/
**Feature:** el plan propone, el usuario decide: reordenar, posponer o cambiar tareas sin penalización; elegir el orden de los temas del día. Autoevaluación de dominio por subtema (1–3: "lo leí / lo explico / lo resuelvo") en `topics[id].mastery`, con un "radar" de temas. El feedback es informativo ("subiste Paginación a 3"), nunca controlador ("deberías").

## 7. Pomodoro flexible [MEDIA]
**Qué es:** bloques de foco con pausas.
**Evidencia:** mixta. Un estudio de 2025 encontró que las pausas Pomodoro rígidas aumentan la fatiga más rápido que las autorreguladas, sin diferencia en tareas completadas (Smits et al.): https://pmc.ncbi.nlm.nih.gov/articles/PMC12292963/
**Feature:** temporizador opcional ligado a una tarea (25/5 por defecto, configurable 50/10, botón "pausa cuando yo quiera"). Guarda `sessions[] = {taskId, start, minutes}`; suma "minutos de foco hoy". No contar pomodoros como puntos.

## 8. Agrupar con tentaciones [MEDIA]
**Qué es:** reservar un placer (serie, playlist) solo para cuando haces la tarea difícil.
**Evidencia:** +10–14 % de idas al gimnasio con audiolibros solo-gimnasio (Milkman, Minson & Volpp, 2014): https://pubmed.ncbi.nlm.nih.gov/25843979/ (efecto que se desvanece con el tiempo; bien para 6 días).
**Feature:** campo "Mi recompensa de hoy" (`days[i].bundle`) que se "desbloquea" visualmente al llegar al 80 % del día.

## Evitar o usar con cuidado
- **Rachas [EVITAR como eje]:** una racha rota baja la conducta posterior, sobre todo si uno se culpa (Silverman & Barasch, 2023): https://www.colorado.edu/business/news/2023/04/20/research-streaks-marketing-tech-barasch . Con 6 días, un solo día malo rompe "todo". Si se usa: contador "días con al menos 1 tarea" que se puede **reparar**.
- **Puntos/insignias/rankings:** la gamificación tiene efectos pequeños y poco estables en motivación (g = 0.36; Sailer & Homner, 2020): https://link.springer.com/article/10.1007/s10648-019-09498-w ; las recompensas condicionadas a la tarea reducen la motivación intrínseca (d ≈ −0.36; Deci, Koestner & Ryan, 1999): https://pubmed.ncbi.nlm.nih.gov/10589297/ . Usar insignias solo como **marcadores informativos de tema dominado**, sin puntos ni XP.
- **Efecto Zeigarnik:** el meta-análisis de 2025 no encuentra ventaja de memoria para tareas inconclusas, pero sí una tendencia a retomarlas (Ovsiankina) (Ghibellini & Meier): https://ideas.repec.org/a/pal/palcom/v12y2025i1d10.1057_s41599-025-05000-w.html . Uso útil: botón "Dejar a medias con nota de reanudación" ("seguir en el ejercicio 4") que aparece primero al día siguiente.

## Diseño del to-do
- **Origen doble:** tareas *del plan* generadas desde el mapa de temas (`source:"plan"`, con `topicId`, `estMin`, `importance`) + tareas *custom* (`source:"custom"`), añadidas con un input y Enter.
- **Modelo:** `tasks[] = {id, day, title, source, topicId?, estMin, done, doneAt, order, note}`.
- **Vista del día:** primero "Retomar" (tareas a medias), luego las del plan ordenadas por importancia, luego custom. Cada fila: checkbox, título, chip de tema, minutos estimados, ▶ (Pomodoro), ⋯ (mover a otro día / editar / borrar). Las del plan se pueden ocultar, no borrar (botón "restaurar").
- **Límite suave:** si la suma de `estMin` supera las horas disponibles del día, avisar ("esto son 9 h, ¿mover algo?").
- Al marcar: actualizar barras, micro-celebración, guardar.

## Diseño del calendario (6 días)
- Fila horizontal de 6 tarjetas (en móvil, desplazable). Cada tarjeta: fecha, **foco del día** (tema principal), mini barra de progreso, nº de tareas `hechas/total`, y el hito si lo hay.
- **Hoy:** borde grueso de color de acento, ligeramente más grande, seleccionado por defecto.
- **Pasados:** opacidad reducida con ✓ si ≥ 80 %, o un punto neutro (gris, no rojo) si quedó incompleto, más el botón "traer pendientes a hoy".
- **Futuros:** foco visible y tareas previsualizables, editables (autonomía).
- El último día termina en la tarjeta "Examen" con el countdown. Al hacer click en una tarjeta se muestra el to-do de ese día.
- `days[] = {date, focus, milestone, woop, win, bundle}`; "hoy" se calcula comparando `new Date()` con `date` (en zona local).
