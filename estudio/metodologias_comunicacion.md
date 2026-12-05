# Metodologías basadas en evidencia para explicar conceptos técnicos (Sistemas Operativos)

**Contexto:** un tutor de IA ayuda a un estudiante a preparar el examen final de Sistemas Operativos (internals de Linux y Windows, virtualización, contenedores). Falta menos de una semana. El examen tiene preguntas abiertas del tipo "explica el mecanismo".

**Ejemplos que se usan a lo largo del documento:**
- **COW fork**: `fork()` con copy-on-write en Linux.
- **World switch**: el cambio de mundo en VMware Workstation, es decir, en la arquitectura *hosted*.

---

## Resumen ejecutivo

La evidencia apunta a lo mismo desde varios lados:
- El estudiante aprende mejor cuando recibe primero la idea central.
- Le ayuda un mapa de dónde encaja el concepto.
- El mecanismo debe ir en pasos pequeños y numerados, acompañados de un diagrama.
- Los pasos deben atarse a una analogía concreta que luego se "desvanece" hasta llegar al vocabulario técnico.
- Al final, el estudiante tiene que **reconstruir** la explicación por su cuenta (recuperación y autoexplicación).

Las siete opciones de abajo son piezas. La plantilla recomendada (sección final) las combina en un orden fijo.

---

## Opción 1. Ejemplo trabajado y segmentado (Teoría de la Carga Cognitiva)

**Qué es.** La memoria de trabajo es muy limitada. Un novato aprende más estudiando un ejemplo resuelto paso a paso que tratando de deducir el mecanismo solo. A esto se le llama *worked-example effect* (Sweller, 1988). Rosenshine lo formula como regla de enseñanza: "presenta material nuevo en pasos pequeños" y "da modelos y ejemplos trabajados". Cuando el estudiante ya domina el tema, se retiran pasos (*fading*, problemas de compleción). Si no se retiran, el ejemplo completo estorba al que ya sabe: es el *expertise reversal effect* (Kalyuga).

**Plantilla:**
1. Estado inicial concreto: qué hay en memoria o en los registros.
2. Evento disparador.
3. Pasos numerados. Cada paso dice quién actúa, qué hace y qué estructura de datos cambia.
4. Estado final.
5. Variante con huecos: el estudiante completa los pasos que faltan.

**Ejemplo (COW fork):**
- **Estado inicial:** el padre P tiene la página virtual 0x4000, que apunta al marco físico F7 y es escribible.
1. P llama a `fork()`. El kernel crea el hijo H y **copia las tablas de páginas, no las páginas**.
2. El kernel marca 0x4000 como *solo lectura* en P y en H, ambos apuntando a F7. El contador de referencias de F7 pasa a 2.
3. H escribe en 0x4000. La MMU lanza un *page fault* por protección.
4. El handler ve que el área es escribible (VMA con permiso de escritura) pero la PTE es de solo lectura, y concluye que es COW. Reserva F9, copia F7 en F9 y hace que la PTE de H apunte a F9 con permiso de escritura. El contador de F7 baja a 1.
5. El kernel reintenta la instrucción y la escritura tiene éxito.
6. Si P escribe después, F7 tiene contador 1: el kernel solo lo vuelve escribible, sin copiar.
- **Versión con huecos:** "Completa el paso 4: ¿qué comprueba el handler y qué tres cosas hace?"

**Pros.**
- Calca la forma de la respuesta que el examen pide ("explica el mecanismo").
- Reduce la carga cognitiva innecesaria.
- Es muy fácil de repasar.

**Contras.**
- Por sí solo no explica el *por qué* del diseño.
- Si el estudiante ya domina el tema, el ejemplo completo le estorba (expertise reversal).
- Corre el riesgo de memorizar sin entender.

**Evidencia:**
- https://en.wikipedia.org/wiki/Worked-example_effect
- https://link.springer.com/doi/10.1007/s10648-010-9134-7 (revisión de aprendizaje con ejemplos, *Educational Psychology Review*, 2010)
- https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf (Kalyuga 2007, *expertise reversal*)
- https://link.springer.com/doi/10.1007/s11251-009-9107-8 (Salden et al. 2010, *fading* adaptativo)
- https://www.aft.org/sites/default/files/GuidedInstruction.pdf (Rosenshine, *Principles of Instruction*, 2012)

---

## Opción 2. Codificación dual y principios multimedia de Mayer

**Qué es.**
- **Codificación dual (Paivio):** la información se guarda mejor si entra por dos vías, la verbal y la visual.
- **Principios de Mayer**, los más útiles aquí:
  - *coherencia*: quitar todo lo que no sea esencial;
  - *señalización*: resaltar la estructura y los términos clave;
  - *contigüidad espacial*: poner el texto junto a la parte del diagrama que describe;
  - *segmentación*: dividir en partes que el estudiante avanza a su ritmo;
  - *pre-entrenamiento*: dar los nombres de las piezas antes de explicar el mecanismo.

En un chat de texto, el diagrama puede ser ASCII o Mermaid, con los números de paso dibujados sobre las flechas.

**Plantilla:**
1. Pre-entrenamiento: las piezas que aparecen, con una línea cada una.
2. Diagrama mínimo, con flechas numeradas.
3. Leyenda que repite esos mismos números, con una frase por flecha.
4. Términos clave en negritas. Nada decorativo.

**Ejemplo (world switch en VMware hosted):**
```
   CONTEXTO HOST                         CONTEXTO VMM
 ┌──────────────┐  (1) ioctl         ┌──────────────────┐
 │ VMX app      │──────────┐         │ VMM (monitor)    │
 │ (user, host) │          ▼         │  ejecuta guest:  │
 ├──────────────┤   ┌────────────┐   │  directo / BT    │
 │ Host OS      │◄─►│ vmmon      │   └──────────────────┘
 │ kernel       │   │ driver     │(2) guarda estado host,
 └──────────────┘   │ cross page │   carga CR3/IDT/GDT del VMM
          ▲         └────────────┘──────────►
          └── (4) vuelve al host ◄── (3) I/O o interrupción del host
```
- **Piezas:**
  - **VMX**: proceso de usuario en el host.
  - **vmmon**: driver de kernel del host.
  - **VMM**: monitor que corre fuera del control del host.
  - **Cross page**: página mapeada en los dos espacios de direcciones. Contiene el código que hace el cambio.
- (1) La VMX pide correr la VM.
- (2) El código de la cross page guarda *todo* el estado del host (registros, CR3, IDT, GDT) y carga el del VMM. Desde ese momento el VMM es dueño total del CPU.
- (3) Llega una interrupción del host o el guest pide I/O.
- (4) Se hace el cambio inverso. El host atiende la interrupción, o la VMX hace la I/O con syscalls normales del host.

**Pros.**
- Los mecanismos de SO son espaciales y temporales (espacios de direcciones, flujos de control), y un diagrama los hace visibles.
- El estudiante puede reproducir el diagrama en el examen.

**Contras.**
- Un diagrama recargado produce lo contrario (*seductive details*).
- El ASCII tiene límites.
- La evidencia en aula para la codificación dual "pura" es más débil que la de laboratorio.

**Evidencia:**
- https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf (Mayer, principios basados en investigación)
- https://services.dartmouth.edu/TDClient/1806/Portal/KB/PrintArticle?ID=171655
- https://learningscientists.org/learning-scientists-podcast/2018/2/7/episode-12-dual-coding
- https://plato.stanford.edu/archives/spr2008/entries/mental-imagery/theories-memory.html (estado empírico de la teoría de Paivio)

---

## Opción 3. Respuesta primero: Pirámide de Minto y BLUF

**Qué es.**
- **BLUF** (*Bottom Line Up Front*): la conclusión va en la primera frase.
- **Pirámide de Minto:** debajo de esa tesis, 3 o 4 argumentos agrupados. Debajo de cada argumento, los detalles.

Para un examen esto vale doble. El corrector ve en la primera línea que el estudiante conoce la idea central, y la estructura evita que la respuesta divague.

**Plantilla:**
1. Una frase-tesis con la idea central: qué es, para qué sirve y cuál es el truco.
2. Tres pilares, por ejemplo: problema que resuelve, mecanismo, costo o consecuencia.
3. Detalle bajo cada pilar.

**Ejemplo (COW fork):**
- **Tesis:** "COW hace que `fork()` sea barato. En vez de copiar la memoria del padre, padre e hijo comparten los marcos como solo lectura, y una página se copia solo cuando alguno escribe en ella, lo que el kernel detecta con un *page fault*."
- **Pilar 1, el problema:** copiar todo el espacio de direcciones es caro, y casi siempre se desperdicia porque el hijo llama a `exec()` enseguida.
- **Pilar 2, el mecanismo:** compartir, poner en solo lectura, fallo de página, copiar y reasignar.
- **Pilar 3, las consecuencias:** `fork()` en tiempo casi proporcional al tamaño de las tablas de páginas. Los fallos aparecen después. Ahorro de RAM.

**Pros.**
- Protege la nota aunque se acabe el tiempo.
- Le da al estudiante un esqueleto mental para recordar.
- Es muy fácil de aplicar como regla para un tutor de IA.

**Contras.**
- La evidencia viene de la práctica profesional (consultoría, militar), no de experimentos de aprendizaje.
- Por sí sola no enseña: necesita que el mecanismo esté desarrollado debajo.

**Evidencia:**
- https://untools.co/minto-pyramid/
- https://en.wikipedia.org/wiki/BLUF_(communication)
- https://lethain.com/pyramid-principle/
- Ausubel ofrece un respaldo indirecto: anclar lo nuevo a una idea general previa. Ver la opción 4.

---

## Opción 4. Organizador previo y profundidad progresiva (Ausubel + Feynman/ELI5 por capas)

**Qué es.**
- **Organizador previo (Ausubel):** antes del detalle se da un marco general que conecta con lo que el estudiante ya sabe. Los mapas conceptuales y los organizadores gráficos funcionan así. En el meta-análisis de Schroeder et al. (2017), g = 0.58. Construir el mapa (g ≈ 0.72) rinde más que solo estudiarlo (g ≈ 0.43).
- **Profundidad progresiva:** la explicación va en capas.
  1. Nivel ELI5: una frase sin jerga.
  2. Nivel estudiante: el mecanismo con sus términos.
  3. Nivel examen o experto: casos borde, detalles de Linux o Windows, comparaciones.

  Es la idea de la técnica Feynman: si no se puede decir de forma simple, todavía no se entiende.

**Plantilla:**
1. **¿Dónde vive esto?** Un mapa de 3 a 5 nodos: tema → subtema → *este concepto* → conceptos vecinos.
2. **Capa 0 (ELI5):** una o dos frases.
3. **Capa 1:** el mecanismo.
4. **Capa 2:** detalles, variantes y comparaciones.

**Ejemplo (world switch):**
- **Mapa:** Virtualización → hipervisor tipo 2 (*hosted*) → **world switch** ↔ binary translation, VT-x (VM entry/exit), tipo 1 (ESXi).
- **Capa 0:** "VMware 'se muda' del sistema operativo anfitrión a su propio mundo, donde manda totalmente, y regresa cuando necesita que el anfitrión haga algo por él."
- **Capa 1:** el mecanismo vmmon / cross page / guardar y cargar CR3, IDT y GDT (ver la opción 2).
- **Capa 2:**
  - Por qué hace falta: el host no fue diseñado para cederle el CPU a otro "kernel".
  - Cuánto cuesta: es parecido a un cambio de contexto completo, pero más caro.
  - Qué cambia con VT-x: VM entry/exit hacen en hardware algo análogo.
  - Contraste con ESXi, que no tiene host debajo.

**Pros.**
- Las capas permiten parar en el nivel que el examen exige.
- El mapa evita conceptos aislados y ayuda con las preguntas de "compara".
- Hay buena evidencia meta-analítica para los mapas.

**Contras.**
- Alarga la explicación.
- La capa ELI5 puede simplificar de más, y lo que simplifica de más hay que corregirlo después.
- Los mapas que da el tutor rinden menos que los que construye el estudiante.

**Evidencia:**
- https://link.springer.com/doi/10.1007/s10648-017-9403-9 (Schroeder, Nesbit, Anguiano y Adesope 2017, meta-análisis)
- https://www.sfu.ca/~jcnesbit/research/nesbitadesope2006.htm (Nesbit y Adesope 2006, *Review of Educational Research*)
- https://link.springer.com/article/10.1007/s10648-024-09877-y (meta-análisis 2024, ciencias)

---

## Opción 5. Analogía + concreteness fading (de lo concreto a lo abstracto)

**Qué es.**
- **Concreteness fading** (Fyfe, McNeil, Nathan): se empieza con una representación concreta y familiar, se pasa a una esquemática o icónica y se termina en la abstracta o formal, haciendo explícita la correspondencia en cada paso.
- **Analogías:** la investigación (Richland y colaboradores) muestra que ayudan **solo si** el profesor:
  - hace explícito el mapeo (qué corresponde a qué);
  - pone visibles la fuente y el objetivo;
  - señala dónde se rompe la analogía.
- **Comparar casos contrastantes:** según el meta-análisis de Alfieri et al. (2013), d ≈ 0.50.

**Plantilla:**
1. **Concreto:** una analogía cotidiana.
2. **Puente:** una tabla de mapeo, analogía → término técnico.
3. **Abstracto:** el mecanismo con vocabulario técnico.
4. **Dónde falla la analogía.**
5. Opcional: **caso contrastante** (por ejemplo, fork sin COW frente a fork con COW).

**Ejemplo (COW fork):**
- **Concreto:** dos compañeros comparten un solo libro de texto. Mientras solo leen, no hace falta otro ejemplar. Si uno quiere subrayar una página, fotocopia *esa página* y subraya su copia.

| Analogía | SO |
|---|---|
| Libro compartido | Marcos físicos compartidos |
| "Prohibido subrayar" | PTE marcada como solo lectura |
| Intentar subrayar | Escritura que provoca un *page fault* |
| Fotocopiar esa página | Reservar un marco y copiar 4 KiB |
| Contar cuántos usan el libro | Contador de referencias por marco |

- **Abstracto:** los pasos 1 a 6 de la opción 1.
- **Dónde falla la analogía:**
  - El "permiso" no lo revisa el compañero, sino el hardware (la MMU), y el kernel es quien atiende la trampa.
  - El último que queda con la página no copia: solo recupera el permiso de escritura.
- **Contraste:** sin COW, `fork()` es O(tamaño de memoria). Con COW es O(tamaño de las tablas de páginas), y el costo se paga después, página por página.

**Pros.**
- Gran ayuda para retener: la analogía es el "gancho" que se recuerda en el examen.
- El *fading* evita quedarse en la metáfora.
- La tabla de mapeo es rápida de repasar.

**Contras.**
- Una analogía mal mapeada produce conceptos erróneos.
- En un examen escrito la analogía no da puntos por sí misma: el estudiante tiene que escribir la versión abstracta.
- La evidencia de concreteness fading viene sobre todo de matemáticas.

**Evidencia:**
- https://scholarworks.iu.edu/dspace/items/f1ea5994-0d9f-4215-abec-152a03149277 (Fyfe y Nathan 2018, *Making concreteness fading more concrete*)
- https://pubmed.ncbi.nlm.nih.gov/17525320 (Richland, Zur y Holyoak 2007, *Science*, apoyos cognitivos para analogías)
- https://learninglab.uchicago.edu/Publications_files/Richland%26Simms_WIREs.pdf (Richland y Simms, revisión)
- https://www.lrdc.pitt.edu/Schunn/papers/ContrastingCasesMeta-AlfieriEtAl2013.pdf (Alfieri et al. 2013, meta-análisis de comparación de casos)

---

## Opción 6. Narrativa causal ("la historia del mecanismo")

**Qué es.** El mecanismo se cuenta como una historia con estructura de problema y solución:
- un protagonista (el proceso, la VM);
- un conflicto (un recurso caro, una instrucción que no se puede virtualizar);
- un intento ingenuo que fracasa;
- la solución ingeniosa;
- el precio que se paga.

Willingham sostiene que las historias son "psicológicamente privilegiadas": se comprenden y recuerdan mejor porque el lector ya conoce la forma, causa → efecto. La evidencia es **mixta**. Un meta-análisis de 2021 encuentra ventaja para el texto narrativo en promedio, pero con mucha variación, así que hay que usarla como estructura y no como adorno.

**Plantilla:**
1. **Contexto:** quién es el protagonista y qué quiere.
2. **Conflicto:** por qué no es trivial.
3. **Intento ingenuo** y por qué falla.
4. **Giro o solución:** el mecanismo real.
5. **Moraleja o precio:** el trade-off.

**Ejemplo (world switch):**
1. Es 1999. VMware quiere correr un SO completo *dentro* de Windows o Linux en un x86 sin soporte de virtualización.
2. **Conflicto:** el VMM necesita control total del CPU (sus propias tablas de páginas, su IDT), pero el host también lo reclama y no sabe que el VMM existe.
3. **Intento ingenuo:** correr el VMM como un proceso normal. Falla porque un proceso no puede tocar CR3 ni la IDT, ni interceptar las interrupciones.
4. **Solución:** un driver (vmmon) hace de "puerta". Con una *cross page* visible en ambos mundos guarda el estado completo del host y carga el del VMM. Así el CPU pasa por completo a otro mundo. Cuando hay I/O o una interrupción del host, se cruza de vuelta y el proceso VMX hace la I/O con syscalls normales.
5. **Precio:** cada cruce es caro, mucho más que un cambio de contexto normal. Por eso VMware minimiza la I/O emulada, y por eso después llegaron VT-x y los drivers paravirtualizados.

**Pros.**
- Responde al "¿por qué existe esto?", que es justo lo que distingue una buena respuesta abierta.
- Hace memorable la secuencia causal.
- Encaja con los capítulos históricos de Tanenbaum.

**Contras.**
- Alarga el texto.
- El detalle novelesco puede desplazar al técnico.
- La evidencia es mixta.

**Evidencia:**
- https://www.aft.org/periodical/american-educator/summer-2004/ask-cognitive-scientist (Willingham, *The Privileged Status of Story*)
- https://pubmed.ncbi.nlm.nih.gov/33410100/ (meta-análisis 2021, texto narrativo frente a expositivo)
- https://link.springer.com/article/10.3758/s13421-021-01178-x (la coherencia narrativa mejora el recuerdo)

---

## Opción 7. Tutoría socrática + recuperación + autoexplicación (andamiaje que se retira)

**Qué es.**
- **Andamiaje (Wood, Bruner y Ross 1976):** el tutor da apoyo dinámico y lo retira a medida que el estudiante avanza.
- **Dunlosky et al. (2013):** la *práctica de recuperación* (autoevaluarse) es la técnica de mayor utilidad. La *interrogación elaborativa* ("¿por qué es cierto?") y la *autoexplicación* tienen utilidad moderada.
- **ICAP (Chi y Wylie 2014):** construir una explicación propia rinde más que leerla de forma pasiva (Interactivo > Constructivo > Activo > Pasivo).
- **Kestin et al. (2025, *Scientific Reports*):** en un ECA en Harvard, un tutor de IA diseñado con estas pautas superó al aprendizaje activo en clase, con ganancias medianas de más del doble y en menos tiempo. Las pautas: guiar sin regalar la respuesta, pasos pequeños, retroalimentación inmediata.

**Plantilla:**
1. **Predicción:** "Antes de explicarte, ¿qué crees que pasa cuando el hijo escribe?"
2. Mini-explicación de un solo paso.
3. **Pregunta "¿por qué?"** (elaborativa).
4. **Recuperación:** "Sin mirar arriba, escribe el mecanismo en 4 pasos."
5. Retroalimentación concreta: qué faltó y qué sobró.
6. Al día siguiente, la misma pregunta mezclada con otros temas (espaciado e intercalado).

**Ejemplo (COW fork):**
- Tutor: "Después de `fork()`, ¿cuántas copias físicas de la página 0x4000 hay?" Estudiante: "Dos." Tutor: "Esa sería la versión sin COW. ¿Qué ganaría el kernel si no copiara nada todavía?"
- Tutor: "¿Por qué las páginas se marcan como solo lectura en el **padre** también, y no solo en el hijo?" Respuesta esperada: si el padre escribiera, el hijo vería el cambio.
- Tutor: "Ahora explícame cómo distingue el kernel un fallo COW de un *segfault* real." Respuesta esperada: la VMA permite escribir pero la PTE no.

**Pros.**
- Tiene la evidencia más fuerte para la retención en el examen.
- Detecta conceptos erróneos.
- Es exactamente el formato de la pregunta abierta: explicar sin apuntes.

**Contras.**
- Consume tiempo.
- Puede frustrar si el estudiante no tiene base (hay que dar el ejemplo trabajado primero).
- Con menos de una semana hay que dosificarlo.

**Evidencia:**
- https://www.aft.org/ae/fall2013/dunlosky (Dunlosky, *Strengthening the Student Toolbox*)
- https://scholars.duke.edu/publication/954654 (Dunlosky et al. 2013, *Psychological Science in the Public Interest*)
- https://csi.asu.edu/wp-content/uploads/2018/01/ChiWylie2014ICAP.pdf (ICAP)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC10652002/ (crítica a ICAP)
- https://pubmed.ncbi.nlm.nih.gov/932126/ (Wood, Bruner y Ross 1976)
- https://pmc.ncbi.nlm.nih.gov/articles/PMC12179260/ (Kestin et al. 2025, tutoría con IA frente a aprendizaje activo)
- https://www.educationnext.org/two-sigma-tutoring-separating-science-fiction-from-science-fact/ (por qué no conviene sobreestimar el "2 sigma" de Bloom)

---

## Tabla comparativa

| # | Opción | Fuerza de la evidencia | Mejor para | Costo en tiempo |
|---|---|---|---|---|
| 1 | Ejemplo trabajado segmentado | Alta (CLT, muchas réplicas) | El *cómo*, paso a paso | Bajo |
| 2 | Codificación dual / Mayer | Alta (Mayer), media (Paivio en aula) | Espacios de direcciones, flujos de control | Bajo-medio |
| 3 | Pirámide / BLUF | Práctica profesional, indirecta | Estructura de la respuesta escrita | Muy bajo |
| 4 | Organizador previo + capas | Media-alta (meta-análisis de mapas) | Ubicar el concepto, comparar | Medio |
| 5 | Analogía + concreteness fading | Media (mapeo explícito necesario) | Intuición y memoria | Bajo-medio |
| 6 | Narrativa causal | Mixta | El *por qué* existe el mecanismo | Medio |
| 7 | Socrático + recuperación | Alta (Dunlosky, Kestin) | Retención y detección de errores | Alto |

---

## Recomendación: plantilla fija para cada concepto

Diseño pensado para alguien que repasa a toda prisa (menos de una semana) y se enfrenta a preguntas abiertas de "explica el mecanismo":
- Primero la respuesta.
- Luego un mecanismo concreto y visual.
- Al final, que el estudiante reconstruya.

La parte de **explicación** debe caber en una pantalla, unas 300 a 450 palabras más el diagrama. La parte **activa** va al final y es corta.

```
### <Concepto>

0. DÓNDE VIVE  (organizador previo, 1 línea)
   Tema → subtema → **concepto** ↔ vecinos con los que se compara.

1. EN UNA FRASE  (BLUF / ELI5)
   Qué es + qué problema resuelve + cuál es el truco. Sin jerga innecesaria.

2. POR QUÉ EXISTE  (mini-narrativa, 2–3 líneas)
   Problema → solución ingenua y por qué falla → idea clave.

3. ANALOGÍA → MAPEO  (concreteness fading)
   Analogía cotidiana (2 líneas) + tabla de 3–5 filas analogía ↔ término técnico.
   + 1 línea: "dónde se rompe la analogía".

4. EL MECANISMO PASO A PASO  (ejemplo trabajado + dual coding)
   Diagrama ASCII/Mermaid con flechas numeradas.
   Pasos 1..N con los MISMOS números: actor → acción → estructura que cambia
   (registro, PTE, tabla, contador). Términos clave en **negritas**.
   Estado inicial y final explícitos.

5. COSTO / TRADE-OFF Y CONTRASTE  (casos contrastantes)
   Qué cuesta, cuándo conviene, y en qué se diferencia del vecino
   (p. ej. Linux vs Windows, BT vs VT-x, VM vs contenedor).

6. TRAMPAS DE EXAMEN  (2–3 viñetas)
   Errores conceptuales típicos ("COW copia al hacer fork" ✗).

7. RESPUESTA MODELO DE EXAMEN  (Pirámide de Minto, 5–8 líneas)
   Tesis → 3 pilares (problema, mecanismo, consecuencia). Lo que el estudiante
   escribiría en la hoja.

8. TU TURNO  (recuperación + autoexplicación + andamiaje)
   a) Pregunta "¿por qué...?" (1)
   b) "Sin mirar, reescribe los pasos del 4" o "completa los pasos 3 y 5" (fading)
   c) Una variante/caso borde (transferencia)
   → El tutor retroalimenta lo que faltó; el concepto vuelve mezclado con otros
     al día siguiente (espaciado + intercalado).
```

**Reglas para el tutor:**
1. **Coherencia (Mayer):** nada decorativo. Cada sección tiene que poder justificarse para el examen.
2. **Señalización:** usar siempre los mismos encabezados, para que el estudiante sepa dónde está. Negritas solo en los términos que debe usar en su respuesta.
3. **Segmentación:** un concepto por mensaje. Si el mecanismo pasa de unos 7 pasos, dividirlo en subfases.
4. **Expertise reversal:** si el estudiante ya responde bien la sección 8, en los temas siguientes saltar las secciones 2 y 3 y pasar directo al 4 con huecos.
5. **Precisión antes que metáfora:** la analogía nunca sustituye a la sección 4. La respuesta modelo (sección 7) siempre usa vocabulario técnico.
6. **Prioridad con poco tiempo:** si hay que recortar, se conservan 1, 4, 7 y 8, que son las piezas con mejor evidencia y más rendimiento en el examen.

### Ejemplo compacto de la plantilla aplicada (COW fork)

- **0. Dónde vive:** Gestión de memoria → memoria virtual / paginación → **COW fork** ↔ demand paging, `vfork()`, `exec()`, Windows `NtCreateProcess`/sección COW.
- **1. En una frase:** `fork()` no copia la memoria del padre. Padre e hijo comparten los marcos en solo lectura, y una página se copia solo cuando alguno escribe en ella, lo que se detecta con un *page fault*.
- **2. Por qué existe:** copiar todo el espacio de direcciones es caro y casi siempre inútil, porque el hijo llama a `exec()` enseguida. La idea es aplazar la copia hasta que alguien la necesite, cosa que a menudo no ocurre nunca.
- **3. Analogía:** el libro compartido y la fotocopia de la página que se va a subrayar. Ver la tabla de la opción 5. **Dónde se rompe:** quien vigila es la MMU, y el último usuario no copia.
- **4. Mecanismo:** diagrama P/H → F7, y los pasos 1 a 6 de la opción 1.
- **5. Trade-off:** el `fork()` pasa a costar O(tablas de páginas). El costo se difiere a fallos de página posteriores, más contadores de referencias. Contraste: `vfork()` ni siquiera copia las tablas y suspende al padre.
- **6. Trampas:**
  - "El hijo obtiene una copia de la memoria en el momento del fork" (✗, es una copia lógica, no física).
  - Olvidar que el **padre** también queda en solo lectura.
  - Confundir un fallo COW con un *segfault*.
- **7. Respuesta modelo:** "Copy-on-write optimiza `fork()`: [tesis]. (1) Problema: … (2) Mecanismo: se duplican las tablas de páginas, las PTE de ambos procesos se marcan como solo lectura y se incrementa el contador de referencias; ante una escritura, la MMU genera un fallo de protección, el kernel identifica COW (VMA escribible), reserva un marco, copia, reasigna la PTE como escribible y reintenta. (3) Consecuencia: fork rápido, ahorro de memoria, costo diferido."
- **8. Tu turno:**
  - ¿Por qué se marca como solo lectura también al padre?
  - Reescribe los pasos 3 a 5 sin mirar.
  - ¿Qué pasa si el hijo llama a `exec()` sin escribir nada?

---

## Fuentes principales (todas)

- Worked-example effect: https://en.wikipedia.org/wiki/Worked-example_effect · https://link.springer.com/doi/10.1007/s10648-010-9134-7
- Expertise reversal: https://www.uky.edu/~gmswan3/EDC608/Kalyuga2007_Article_ExpertiseReversalEffectAndItsI.pdf · https://link.springer.com/doi/10.1007/s11251-009-9107-8
- Rosenshine: https://www.aft.org/sites/default/files/GuidedInstruction.pdf
- Mayer: https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf · https://services.dartmouth.edu/TDClient/1806/Portal/KB/PrintArticle?ID=171655
- Codificación dual: https://learningscientists.org/learning-scientists-podcast/2018/2/7/episode-12-dual-coding · https://plato.stanford.edu/archives/spr2008/entries/mental-imagery/theories-memory.html
- Minto / BLUF: https://untools.co/minto-pyramid/ · https://en.wikipedia.org/wiki/BLUF_(communication) · https://lethain.com/pyramid-principle/
- Mapas conceptuales / organizadores: https://link.springer.com/doi/10.1007/s10648-017-9403-9 · https://www.sfu.ca/~jcnesbit/research/nesbitadesope2006.htm · https://link.springer.com/article/10.1007/s10648-024-09877-y
- Concreteness fading / analogías: https://scholarworks.iu.edu/dspace/items/f1ea5994-0d9f-4215-abec-152a03149277 · https://pubmed.ncbi.nlm.nih.gov/17525320 · https://learninglab.uchicago.edu/Publications_files/Richland%26Simms_WIREs.pdf · https://www.lrdc.pitt.edu/Schunn/papers/ContrastingCasesMeta-AlfieriEtAl2013.pdf
- Narrativa: https://www.aft.org/periodical/american-educator/summer-2004/ask-cognitive-scientist · https://pubmed.ncbi.nlm.nih.gov/33410100/ · https://link.springer.com/article/10.3758/s13421-021-01178-x
- Recuperación / ICAP / andamiaje / tutoría con IA: https://www.aft.org/ae/fall2013/dunlosky · https://scholars.duke.edu/publication/954654 · https://csi.asu.edu/wp-content/uploads/2018/01/ChiWylie2014ICAP.pdf · https://pmc.ncbi.nlm.nih.gov/articles/PMC10652002/ · https://pubmed.ncbi.nlm.nih.gov/932126/ · https://pmc.ncbi.nlm.nih.gov/articles/PMC12179260/ · https://www.educationnext.org/two-sigma-tutoring-separating-science-fiction-from-science-fact/

*Nota sobre las fuentes:* varias cifras (tamaños de efecto, fechas) se tomaron de resúmenes y páginas secundarias encontradas en la búsqueda, no del texto completo de los artículos. Antes de citarlas formalmente, conviene verificarlas en el artículo original.
