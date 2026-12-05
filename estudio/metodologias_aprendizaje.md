# Metodologías de estudio con evidencia para un final de Sistemas Operativos en menos de 1 semana

**Contexto:** 6 días, muchos temas conceptuales (internals de Linux, internals de Windows / Windows 11, virtualización con VMware, Docker y Kubernetes). El examen tiene preguntas abiertas de tipo "explica el mecanismo" y preguntas de relacionar columnas.

**Qué dice la evidencia, en resumen:**
- La revisión de Dunlosky et al. (2013) evaluó 10 técnicas. Solo dos salieron con **utilidad alta**: la **práctica con pruebas** (autoevaluarse) y la **práctica distribuida** (repartir el estudio en el tiempo). Salieron con utilidad **moderada** la **interrogación elaborativa**, la **autoexplicación** y la **práctica intercalada**. Salieron con utilidad **baja** **releer, subrayar y resumir**, que son justo lo que más hacen los estudiantes.
- Los meta-análisis del efecto de prueba dan tamaños de efecto de g ≈ 0.50 (Rowland, 2014) y g ≈ 0.70 (Adesope et al., 2017) frente a volver a estudiar. Según Rowland, el efecto es mayor cuando el examen es más de un día después.
- Sobre espaciado, Cepeda et al. (2008) encontraron que, si el examen es en ~1 semana, el intervalo óptimo entre repasos es de **~20–40 % del tiempo que falta para el examen**, o sea **~1–2 días**. Por eso sí se puede espaciar dentro de 6 días.
- Sobre el sueño: la privación de sueño **antes** de aprender daña la memoria bastante (g ≈ 0.62 en un meta-análisis de 2021). Desvelarse es contraproducente.

> Regla general para los 6 días: **cada hora de estudio debe terminar con algún tipo de recuperación de memoria (sacar la información de tu cabeza), no con relectura.**

---

## 1. Recuperación activa + repetición espaciada comprimida (flashcards tipo Leitner / Anki)

**Cómo funciona:** Conviertes cada concepto en una pregunta con respuesta (tarjeta). Te pruebas sin ver la respuesta y la tarjeta se mueve según aciertes o falles: las que fallas vuelven pronto y las que dominas se espacian. Con el sistema Leitner usas 3 cajas: la caja 1 se repasa todos los días, la caja 2 cada 2 días y la caja 3 una vez antes del examen. En Anki puedes ajustar los pasos de aprendizaje para que los intervalos quepan en una semana (por ejemplo 10 min, 1 día, 2 días).

**Plan de 6 días:**
| Día | Actividad |
|---|---|
| D1 | Haz tarjetas de **Linux internals** (procesos, scheduler CFS/EEVDF, memoria virtual, syscalls, VFS, namespaces/cgroups) y de **Windows internals** (kernel híbrido, HAL, objetos, scheduler por prioridades, memoria, registro, novedades de Windows 11 como VBS, TPM 2.0 y HVCI). Primera pasada de prueba en la tarde. |
| D2 | Repasa la caja 1 (lo que falló en D1). Haz tarjetas de **VMware** (hipervisor tipo 1 vs tipo 2, ESXi, virtualización completa vs paravirtualización, VT-x/AMD-V, EPT, vMotion, ballooning, snapshots). Prueba en la tarde. |
| D3 | Repasa cajas 1 y 2. Haz tarjetas de **Docker** (imágenes, capas, OverlayFS, namespaces + cgroups, Dockerfile, redes, volúmenes) y de **Kubernetes** (pod, deployment, service, kubelet, etcd, scheduler, control plane, ReplicaSet). |
| D4 | Repaso acumulado de todas las cajas, **mezclando temas** (no por bloques). Rehaz o reescribe las tarjetas que fallaste 3 veces o más. |
| D5 | Pasada completa de todas las tarjetas. Solo las falladas se repiten hasta acertarlas 2 veces seguidas. |
| D6 | Una pasada ligera en la mañana (caja 1 y algunas de cajas 2 y 3). Nada nuevo. |

**Pros:**
- Es la técnica con más respaldo empírico (práctica con pruebas + práctica distribuida, las dos de utilidad alta).
- Sirve muy bien para las **preguntas de relacionar**, que piden asociaciones rápidas término → definición o componente → función.
- El sistema de cajas manda tu tiempo a lo que no sabes. Con muchos temas eso evita perder horas en lo que ya dominas.
- Te dice objetivamente qué tanto sabes y corrige la ilusión de "ya me lo sé".

**Contras / riesgos:**
- Hacer las tarjetas cuesta tiempo (fácilmente 2–4 h por bloque). Hay que limitarlo: tarjetas cortas y atómicas, o tomar un mazo existente y ajustarlo.
- Las tarjetas atómicas fragmentan el conocimiento y no entrenan, por sí solas, a **explicar un mecanismo completo** (por ejemplo, "qué pasa cuando ocurre un page fault").
- En 6 días los intervalos son forzosamente cortos, así que la retención a largo plazo es menor que con un espaciado normal. Para un examen en 6 días es aceptable.

**Fuerza de la evidencia:** **Muy alta.** Varios meta-análisis y más de 100 años de investigación.
- Dunlosky et al. (2013): https://www.aft.org/ae/fall2013/dunlosky
- Cepeda et al. (2008), intervalo óptimo según el tiempo al examen: https://pubmed.ncbi.nlm.nih.gov/19076480/
- Roediger & Karpicke (2006), efecto de prueba: https://pubmed.ncbi.nlm.nih.gov/16507066/

**Calificación de ajuste (<1 semana, muchos conceptos, examen abierto): 5/5** (mejor aún combinada con la 2 o la 3 para las preguntas abiertas)

---

## 2. Aprendizaje dirigido por preguntas de examen (práctica con pruebas / simulacros)

**Cómo funciona:** Tomas los exámenes anteriores, las guías, las preguntas de repaso de las presentaciones y del libro (Tanenbaum, *Modern Operating Systems*, trae preguntas al final de cada capítulo). Con eso armas un **banco de preguntas tipo examen**. Estudias "al revés": primero intentas responder por escrito, y solo después consultas el material para corregir y llenar huecos. Terminas con simulacros cronometrados.

**Plan de 6 días:**
| Día | Actividad |
|---|---|
| D1 (mañana) | **Diagnóstico:** junta todas las preguntas posibles (temario, exámenes viejos, slides, preguntas del libro) y clasifícalas por tema. Responde 1–2 preguntas de cada tema **sin estudiar** (el *pretesting* también ayuda). Anota qué te salió en rojo, amarillo o verde. |
| D1 (tarde) a D3 | Por cada tema, empezando por los rojos: intenta la pregunta, consulta el material, **reescribe la respuesta modelo** con tus palabras (estructura: definición → componentes → paso a paso del mecanismo → ejemplo → ventaja/desventaja). Al día siguiente, contesta las mismas preguntas otra vez **sin ver**. |
| D4 | **Simulacro 1** cronometrado y mezclado (abiertas + relacionar). Califícate con el material y anota los errores. |
| D5 | Corrige los huecos del simulacro 1. **Simulacro 2** con preguntas nuevas o reformuladas (por ejemplo, "compara...", "¿qué pasaría si...?"). |
| D6 | Repaso de los errores frecuentes y de tus respuestas modelo, solo leyéndolas en voz alta y recitándolas. Dormir bien. |

**Pros:**
- Entrena **exactamente el formato del examen**. Practicar con pruebas transfiere mejor cuando el formato de práctica se parece al del examen final.
- Prioriza: en 6 días no se puede cubrir todo con la misma profundidad, y las preguntas te dicen qué importa.
- El efecto de prueba es mayor cuando el examen es en días y no en minutos (g ≈ 0.69 con más de un día de diferencia).
- Las respuestas modelo escritas sirven después como material de repaso compacto.

**Contras / riesgos:**
- Depende de que haya preguntas representativas. Si el profesor pregunta algo fuera del banco, hay huecos. Hay que completarlo con el temario.
- Corre el riesgo de memorizar respuestas en vez de entender el mecanismo, si no reformulas las preguntas.
- Los simulacros cansan. Hacer uno completo cuesta 2–3 h incluyendo la corrección.

**Fuerza de la evidencia:** **Muy alta.**
- Adesope, Trevisan & Sundararajan (2017), meta-análisis de práctica con pruebas: https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/
- Rowland (2014), meta-análisis del efecto de prueba: https://pubmed.ncbi.nlm.nih.gov/25150680/
- Karpicke & Blunt (2011), la recuperación supera a los mapas conceptuales incluso en preguntas de inferencia: https://pubmed.ncbi.nlm.nih.gov/21252317/

**Calificación de ajuste: 5/5**

---

## 3. Técnica Feynman + autoexplicación (aprender enseñando)

**Cómo funciona:** Eliges un mecanismo ("cómo crea Docker un contenedor aislado", "cómo traduce la MMU una dirección virtual", "qué hace el kubelet cuando un pod muere"). Lo explicas **en voz alta o por escrito, en lenguaje simple, como si se lo enseñaras a alguien que no sabe**, sin ver apuntes. Donde te trabas o usas jerga sin poder explicarla, ahí está el hueco: vuelves a la fuente, corriges y repites la explicación simplificada. Es aún mejor si de verdad se lo explicas a un compañero.

**Plan de 6 días:**
| Día | Actividad |
|---|---|
| D1 | Haz una lista de **15–25 mecanismos clave** (5 por gran tema). Ejemplos: cambio de contexto, fork/exec, manejo de un page fault, una syscall de punta a punta, scheduler CFS; en Windows, IRQL/DPC, el administrador de memoria, el arranque seguro y VBS en Windows 11; en VMware, trap-and-emulate, traducción binaria vs VT-x, EPT, vMotion, ballooning; en Docker, namespaces + cgroups + union FS; en Kubernetes, el flujo kubectl → API server → etcd → scheduler → kubelet y el control loop. |
| D2–D4 | Por día, ~6–8 mecanismos: lees y entiendes (20–30 min por tema), cierras todo y explicas (5–10 min), comparas contra la fuente, corriges y vuelves a explicar. Al final del día, explica de nuevo **sin ver** los mecanismos del día anterior (espaciado). |
| D5 | Sesión de "enseñar" con un compañero o grabándote: cada quien explica mecanismos al azar y el otro pregunta "¿por qué?" y "¿y qué pasa si...?". |
| D6 | Una explicación rápida de 2 minutos por mecanismo, solo de memoria. |

**Pros:**
- Entrena directamente las preguntas de **"explica el mecanismo"**: practicas producir una explicación ordenada, causal y completa.
- Expone la ilusión de saber muy rápido. Si no lo puedes explicar simple, no lo entiendes.
- Combina recuperación (explicar sin apuntes) con elaboración (conectar causas), dos efectos con respaldo.
- No requiere preparar materiales.

**Contras / riesgos:**
- Es lento: cada mecanismo toma 15–30 min. No sirve para memorizar muchos datos sueltos (nombres, comandos, listas) que piden las preguntas de relacionar.
- Al hablar en voz alta es fácil creer que la explicación fue correcta. Hay que **contrastar siempre con la fuente**.
- "Técnica Feynman" es un nombre popular, no un constructo estudiado como tal. La evidencia viene de sus componentes (autoexplicación, aprender enseñando y recuperación).

**Fuerza de la evidencia:** **Moderada a alta**, por componentes.
- Bisra et al. (2018), meta-análisis de autoexplicación (64 estudios, ~6000 participantes; efecto pequeño a moderado): https://www.bps.org.uk/research-digest/self-explanation-powerful-learning-technique-according-meta-analysis-64-studies
- Fiorella & Mayer, aprender enseñando (enseñar de verdad mejora la retención a una semana): https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-learning-by-teaching-fiorella.pdf
- Dunlosky et al. (2013), autoexplicación con utilidad moderada: https://www.aft.org/ae/fall2013/dunlosky

**Calificación de ajuste: 4/5** (la mejor para las preguntas abiertas, pero insuficiente sola para la amplitud del temario y las de relacionar)

---

## 4. Interrogación elaborativa + práctica intercalada (matrices comparativas de "¿por qué?")

**Cómo funciona:** En vez de estudiar cada tema en bloque, **intercalas temas parecidos que se confunden fácilmente** y te preguntas *"¿por qué funciona así?"* y *"¿en qué se diferencia de X?"*. La herramienta práctica es una **matriz comparativa**: filas = criterios (aislamiento, kernel compartido, overhead, arranque, scheduler, manejo de memoria, seguridad, persistencia), columnas = tecnologías (VM tipo 1, VM tipo 2, contenedor Docker, pod de Kubernetes; o Linux vs Windows). La llenas **de memoria** y para cada celda justificas el "porqué".

**Plan de 6 días:**
| Día | Actividad |
|---|---|
| D1 | Identifica los **pares y grupos que se confunden**. Por ejemplo: Linux vs Windows (scheduler, memoria, sistema de archivos ext4 vs NTFS, modelo de procesos e hilos, drivers); hipervisor tipo 1 vs tipo 2; virtualización completa vs paravirtualización vs asistida por hardware; VM vs contenedor; imagen vs contenedor; pod vs contenedor vs nodo; deployment vs ReplicaSet vs StatefulSet; ClusterIP vs NodePort vs LoadBalancer. |
| D2–D3 | Arma 4–6 matrices. Primero las llenas con el material. Después, **en blanco y de memoria**, preguntándote "¿por qué?" en cada celda (por ejemplo, "¿por qué un contenedor arranca en milisegundos y una VM no?" → no hay kernel invitado que arrancar). |
| D4 | Sesión intercalada: alterna preguntas de los 4 grandes temas al azar (barajando tarjetas o preguntas). Tienes que identificar primero *a qué tema y concepto pertenece* la pregunta antes de responderla. |
| D5 | Rellena todas las matrices de memoria. Practica preguntas de relacionar hechas por ti con distractores parecidos. |
| D6 | Repasa solo las celdas que fallaste. |

**Pros:**
- Muy adecuada para **preguntas de relacionar**: estas castigan justo la confusión entre conceptos parecidos (pod/contenedor, tipo 1/tipo 2), y el intercalado entrena a discriminar.
- La pregunta "¿por qué?" convierte los datos en mecanismos causales, que es lo que piden las abiertas.
- Las matrices comprimen un temario grande en pocas páginas que puedes repasar rápido.
- Integra los temas, lo cual sirve para preguntas de comparación ("compare la virtualización con VMware y los contenedores Docker").

**Contras / riesgos:**
- Se siente más difícil y "lento" que estudiar en bloque. Esa dificultad es deseable pero puede desmotivar.
- El meta-análisis muestra que el intercalado funciona sobre todo cuando las categorías son **parecidas entre sí**. Con textos expositivos los efectos son menores o inciertos. No conviene intercalar temas que no tienen nada que ver.
- La interrogación elaborativa rinde menos si no tienes conocimiento previo. Hay que hacer primero una pasada básica del tema.

**Fuerza de la evidencia:** **Moderada.**
- Brunmair & Richter (2019), meta-análisis de intercalado (g ≈ 0.42, mayor con categorías parecidas): https://pubmed.ncbi.nlm.nih.gov/31556629/
- Dunlosky et al. (2013), interrogación elaborativa y práctica intercalada con utilidad moderada: https://www.aft.org/ae/fall2013/dunlosky

**Calificación de ajuste: 4/5** (complemento ideal, sobre todo para las de relacionar y comparar)

---

## 5. "Blurting" (recuerdo libre / vaciado de memoria) + bloques Pomodoro con tiempo fijo

**Cómo funciona:** Cada bloque de estudio sigue un ciclo fijo. **(1) Estudio enfocado** de un subtema (~25 min). **(2) Blurting:** cierras todo y escribes en una hoja en blanco *todo lo que recuerdas* (diagramas, pasos, términos) durante 5–10 min. **(3) Comparación** con la fuente: escribes en otro color lo que faltó o estaba mal. **(4) Descanso corto** (5 min). Al día siguiente repites el blurting del subtema anterior **antes** de empezar uno nuevo. Las pausas fijas (estilo Pomodoro) sostienen la concentración durante jornadas largas.

**Plan de 6 días** (~8–9 bloques de 25+5 por día, con pausa larga cada 4 bloques):
| Día | Bloques |
|---|---|
| D1 | 2 bloques para el mapa del temario y la planeación. 6 bloques de **Linux internals** (procesos/hilos, scheduler, memoria virtual, sistema de archivos/VFS, syscalls/kernel, namespaces y cgroups). |
| D2 | 2 bloques de blurting de Linux sin ver nada. 6 bloques de **Windows internals / Windows 11** (arquitectura, procesos e hilos, scheduler, memoria, I/O y drivers, seguridad en Windows 11). |
| D3 | 2 bloques de blurting de Windows (y Linux en rápido). 6 bloques de **VMware** (hipervisores, técnicas de virtualización, CPU/memoria/I/O virtual, ESXi/vSphere, vMotion/HA). |
| D4 | 2 bloques de blurting de VMware. 6 bloques de **Docker + Kubernetes**. |
| D5 | Blurting "de hoja completa" por cada gran tema (1 bloque cada uno): un mapa total de memoria. Lo que falte se estudia en los bloques restantes. |
| D6 | 2–4 bloques de blurting de mapas totales. Tarde libre y dormir 7–9 h. |

**Pros:**
- Da una **estructura diaria clara** para cubrir muchos temas en poco tiempo, con un avance medible (bloques hechos).
- El recuerdo libre se parece más a una pregunta abierta que una tarjeta: tienes que generar y organizar la información sin pistas.
- Baja costo: solo papel. No hace falta crear tarjetas.
- Las pausas fijas reducen la fatiga y la distracción frente a pausas autorreguladas (Biwer et al., 2023), útil en jornadas de 6–8 h seguidas.

**Contras / riesgos:**
- "Blurting" y "Pomodoro" son nombres populares. La evidencia viene de la investigación sobre recuperación libre y sobre pausas, no de estudios de "blurting" como tal.
- Un replicado de 2025 no encontró ventaja global clara del Pomodoro en tareas terminadas. Los 25 min son una convención, no un número óptimo. Ajústalo (por ejemplo, 45+10) si interrumpe una explicación larga.
- Sin un sistema de seguimiento (cajas o banco de preguntas), es fácil no volver a lo que fallaste.
- Estudiar un tema por día es menos espaciado e intercalado que los métodos 1 y 4. Se compensa con los blurtings de repaso.

**Fuerza de la evidencia:** **Alta para el componente de recuperación, baja a moderada para el de las pausas.**
- Karpicke & Blunt (2011), recuperación libre por escrito > estudio elaborativo: https://pubmed.ncbi.nlm.nih.gov/21252317/
- Biwer et al. (2023), pausas sistemáticas (Pomodoro) vs autorreguladas: https://pubmed.ncbi.nlm.nih.gov/36859717/
- Roediger & Karpicke (2006): https://pubmed.ncbi.nlm.nih.gov/16507066/

**Calificación de ajuste: 4/5**

---

## Descartadas (y por qué)

- **SQ3R / PQ4R:** su paso de "recitar o repasar" es útil, pero la evidencia como paquete es débil y mezclada. Además dedica mucho tiempo a leer y releer, que tiene utilidad baja según Dunlosky. No hay tiempo para leer todo con detalle en 6 días. Ajuste: 2/5.
- **Cornell + repaso:** tomar notas bien organizadas sirve sobre todo durante el curso. Hacer notas nuevas a 6 días del examen se parece demasiado a resumir (utilidad baja). Su única parte valiosa, taparse la columna de preguntas y recitar, ya está incluida en los métodos 1, 2 y 5.
- **Subrayar, releer, resumir:** utilidad baja según Dunlosky et al. (2013). Dan una ilusión de dominio.

---

## Recomendación final

**Usa un método híbrido con la Metodología 2 (aprendizaje dirigido por preguntas de examen) como columna vertebral.** Para cada tipo de pregunta, refuérzala así:

1. **Para las preguntas de relacionar →** Metodología 1 (flashcards Leitner/Anki, solo términos, componentes y comparaciones) + matrices de la Metodología 4.
2. **Para las preguntas abiertas de "explica el mecanismo" →** Metodología 3 (Feynman) con tu lista de ~20 mecanismos, escribiendo respuestas modelo con la estructura *definición → componentes → paso a paso → ejemplo → ventaja/limitación*.
3. **Para organizar las jornadas →** los bloques con tiempo fijo y el blurting de la Metodología 5.

**Esqueleto sugerido:**
| Día | Foco | Cierre del día |
|---|---|---|
| D1 | Diagnóstico con preguntas + mapa del temario + Linux | Blurting + tarjetas de Linux |
| D2 | Windows / Windows 11 (+ repaso de Linux sin ver) | Feynman de 3–4 mecanismos + tarjetas |
| D3 | VMware (+ repaso intercalado de Linux y Windows) | Matriz VM tipo 1/tipo 2/contenedor |
| D4 | Docker + Kubernetes (+ repaso intercalado) | Simulacro 1 corto en la tarde |
| D5 | Simulacro 2 completo + corregir huecos + todas las tarjetas | Explicar mecanismos a un compañero o grabado |
| D6 | Solo repaso ligero (fallos, matrices, respuestas modelo) | **Dormir 7–9 h**, nada nuevo |

**Reglas de oro:**
- Al menos el 50–60 % del tiempo debe ser **recuperación** (contestar, explicar, llenar en blanco) y no lectura.
- Vuelve a ver cada tema **mínimo 2–3 veces**, con 1–2 días entre repasos (coincide con el intervalo óptimo de Cepeda para un examen a 1 semana).
- Intercala los temas parecidos desde el D3.
- **No te desveles:** la privación de sueño perjudica tanto aprender como consolidar.

---

### Fuentes principales
- Dunlosky, J. et al. (2013). *Improving Students' Learning With Effective Learning Techniques.* Psychological Science in the Public Interest. Resumen de los autores: https://www.aft.org/ae/fall2013/dunlosky · PubMed: https://www.pubmed.gov/26173288/
- Roediger, H. L. & Karpicke, J. D. (2006). *Test-enhanced learning.* https://pubmed.ncbi.nlm.nih.gov/16507066/
- Karpicke, J. D. & Blunt, J. R. (2011). *Retrieval practice produces more learning than elaborative studying with concept mapping.* Science. https://pubmed.ncbi.nlm.nih.gov/21252317/
- Cepeda, N. J. et al. (2008). *Spacing effects in learning: a temporal ridgeline of optimal retention.* https://pubmed.ncbi.nlm.nih.gov/19076480/
- Rowland, C. A. (2014). *The effect of testing versus restudy on retention: a meta-analytic review.* https://pubmed.ncbi.nlm.nih.gov/25150680/
- Adesope, O. O. et al. (2017). *Rethinking the Use of Tests: A Meta-Analysis of Practice Testing.* https://education.wsu.edu/documents/2018/01/rethinking-use-tests.pdf/
- Brunmair, M. & Richter, T. (2019). *Similarity matters: A meta-analysis of interleaved learning.* https://pubmed.ncbi.nlm.nih.gov/31556629/
- Bisra, K. et al. (2018). *Inducing Self-Explanation: a Meta-Analysis.* https://www.bps.org.uk/research-digest/self-explanation-powerful-learning-technique-according-meta-analysis-64-studies
- Fiorella, L. & Mayer, R. — Aprender enseñando: https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-learning-by-teaching-fiorella.pdf
- Biwer, F. et al. (2023). *Understanding effort regulation: Comparing 'Pomodoro' breaks and self-regulated breaks.* https://pubmed.ncbi.nlm.nih.gov/36859717/
- Sueño y memoria (meta-análisis 2021 y revisión): https://pmc.ncbi.nlm.nih.gov/articles/PMC8893218/
