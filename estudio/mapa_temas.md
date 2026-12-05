# Mapa maestro de temas — Examen final de Sistemas Operativos

Fuente: las 5 presentaciones de `presentaciones/` + los 4 archivos de
`presentaciones/PreguntasPresentaciones/`. El detalle completo (conceptos
clave, páginas, conteos de menciones, preguntas por subtema) está en:

- `detalle/temas_linux.md` — LINUX POR DENTRO (99 págs.)
- `detalle/temas_windows.md` — Windows por dentro + Windows 11.6–11.11 (72 págs.)
- `detalle/temas_virtualizacion_contenedores.md` — VMware + Docker y Kubernetes

**Cómo se calculó la importancia (1–10):** las preguntas de examen pesan más
que la repetición en slides (≈ +3 por pregunta directa, +0.5–1 por indirecta,
hasta +2 por número de páginas que lo mencionan, +1 si aparece en dos
presentaciones). **Tiempo:** minutos para dominarlo al nivel de "explica el
mecanismo", suponiendo que ya viste el material.

> Ajuste de escala: el análisis de Linux usó una escala más baja (su máximo
> fue 7). Aquí CFS + árbol rojo-negro se suben a 9 porque es una pregunta
> directa con 3 incisos, igual de pesada que las de VMware.

## 1. Estructura: temas y subtemas

| Bloque | Temas | Subtemas | Preguntas directas | Tiempo total |
|---|---|---|---|---|
| **Linux** | 1. Introducción · 2. Procesos y planificación · 3. Memoria · 4. E/S · 5. Sistema de archivos · 6. Seguridad | 49 | 4 (con 3 incisos en la de CFS) | 651 min (~10.9 h) |
| **Windows** | A. Arquitectura NT · B. Objetos/procesos · C. Scheduling · D. Memoria virtual · E. Caché y E/S · F. NTFS · G. Energía · H. Hyper-V · I. Seguridad | 48 | 12 | 810 min (~13.5 h) |
| **Virtualización y contenedores** | 1. VMware/virtualización · 2. Docker · 3. Kubernetes | 39 | 24 | 650 min (~10.8 h) |
| **Total** | 18 temas | **136** | **40** | **~2,110 min (~35 h)** |

35 h no caben con calma en menos de una semana. Por eso se estudia por
**niveles**: el Nivel 1 cubre lo que más preguntan (~10 h) y va primero.

## 2. Nivel 1 — Imprescindible (importancia 8–9) · ~595 min ≈ 10 h

| # | Subtema | Bloque | Preguntas | Imp. | Min |
|---|---|---|---|---|---|
| 1 | Raft y etcd (**no está en los slides**, solo en las preguntas) | K8s | PP§1, §2, A1–A4, PD#5, PD#6 | 9 | 30 |
| 2 | Control plane: API server, etcd, scheduler, controller manager | K8s | PP§2, §4a, A1, A4, PD#6 | 9 | 25 |
| 3 | Desafíos de x86: trap-and-emulate, sensibles vs privilegiadas, POPF | VMware | P#1 | 9 | 35 |
| 4 | Ballooning | VMware | P#4 | 9 | 25 |
| 5 | CFS / vruntime / EEVDF | Linux | PP-L4c | 9* | 25 |
| 6 | Árbol rojo-negro: reglas e inserción (caso I4) | Linux | PP-L4b | 9* | 40 |
| 7 | Árbol rojo-negro: borrado (R1–R4, D0–D4) | Linux | PP-L4a | 9* | 55 |
| 8 | Capas: HAL, Kernel, Executive y drivers | Windows | PP-Win#3, Correo#1 | 9 | 35 |
| 9 | Algoritmo del scheduler de Windows | Windows | PP-Win#1, Correo#3 | 9 | 20 |
| 10 | VADs, tablas de páginas y fallos de página | Windows | Correo#4, PP-Win#3 | 9 | 25 |
| 11 | Arquitectura hosted: VMX, VMware driver, VMM | VMware | P#2, P#3 | 8 | 25 |
| 12 | World switch vs context switch (recorrido de una interrupción) | VMware | P#2, P#3 | 8 | 25 |
| 13 | Ejecución directa + traducción binaria dinámica | VMware | P#1 | 8 | 25 |
| 14 | Memory overcommitment e hypervisor swapping | VMware | P#4 | 8 | 20 |
| 15 | Content-based page sharing | VMware | P#4 | 8 | 20 |
| 16 | VM vs contenedor (kernel compartido) | Docker | PD#1 | 8 | 20 |
| 17 | Namespaces y aislamiento | Docker | PD#1 | 8 | 25 |
| 18 | Health checks, self-healing, load balancing | K8s | PD#3, PP§4a, §4c | 8 | 20 |
| 19 | Workloads: Deployment, StatefulSet, CronJob, DaemonSet | K8s | PD#4, PP§4d, §4b | 8 | 15 |
| 20 | DPC, APC y dispatcher objects | Windows | PP-Win#4 | 8 | 25 |
| 21 | 32 niveles y clases de prioridad | Windows | PP-Win#1 | 8 | 20 |
| 22 | Working set (concepto y algoritmo) | Windows | PP-Win#2 | 8 | 25 |
| 23 | Listas de marcos (standby, etc.) y fallos suaves | Windows | PP-Win#2 | 8 | 15 |

## 3. Nivel 2 — Preguntado una vez o en dos presentaciones (6–7) · ~230 min ≈ 4 h

| Subtema | Bloque | Preguntas | Imp. | Min |
|---|---|---|---|---|
| Espacio de direcciones: Text, Data, **BSS**, Heap, Stack | Linux | PP-L1 | 6–7 | 20 |
| Algoritmo buddy | Linux | PP-L2 | 6–7 | 25 |
| Journaling ext3/ext4 (idempotencia) | Linux | PP-L3 | 6–7 | 20 |
| Job, proceso, thread, fiber, thread pool | Windows | PP-Win#1 (parcial) | 7 | 20 |
| Espacio de 64 bits, 64 KB vacíos, estados de página | Windows | Correo#4 | 7 | 20 |
| Cache Manager y vistas de 256 KB | Windows | PW11#1 | 7 | 20 |
| MFT, atributos residentes y no residentes | Windows | PW11#3 | 7 | 20 |
| Runs, fragmentación y directorios NTFS | Windows | PW11#3 | 7 | 20 |
| Hibernación, standby, connected standby | Windows | PW11#4 | 7 | 15 |
| Imágenes por capas, contenedor como instancia | Docker | PD#2 | 7 | 20 |
| TEE / Confidential Computing (casi no está en los slides) | Docker | PD#7, PP§3, A5 | 7 | 20 |
| Lenguaje y líneas de código de Windows (solo en las preguntas) | Windows | Correo#1, #2 | 6 | 10 |

## 4. Nivel 3 — Resto (importancia ≤ 5) · ~1,285 min

Todo lo demás: historia, E/S y seguridad de Linux (sin preguntas), Hyper-V y
seguridad de Windows (23 de 46 págs. de Windows 11, pero 0 preguntas), resto de
Docker y Kubernetes. Repásalo con tarjetas y lectura rápida **solo si sobra
tiempo**, después de dos vueltas al Nivel 1.

## 5. Alertas

- **Lo que no está en los slides:** Raft, TEE y "lenguaje y líneas de código
  de Windows" salen en las preguntas pero casi no aparecen en los slides.
  Estúdialos con las respuestas de los archivos de preguntas y con el libro.
- **Slides sin texto en Linux:** 40 de las 99 páginas de Linux son imágenes
  (memoria, E/S, FS, seguridad). Para esas, abre el PDF directamente.
- **Lo que más preguntan:** las preguntas de VMware siguen casi al pie de la
  letra las págs. 12, 16–18 y 27–29 de `VMware.pdf`. De las 12 preguntas
  directas de Windows, 8 vienen de *Windows por dentro*.
- **Shadow copy ≠ shadow page tables:** "shadow copy" (NTFS, Windows 11) no
  tiene relación con las shadow page tables de VMware.

## 6. Reparto sugerido (encaja con el esqueleto de 6 días del CLAUDE.md)

| Día | Nivel 1 | Nivel 2 | Min aprox. |
|---|---|---|---|
| D1 | #5–7 (CFS + rojo-negro) | BSS, buddy, journaling | 185 + diagnóstico |
| D2 | #8–10, #20–23 | los 7 de Windows | 165 + 125 |
| D3 | #3–4, #11–15 | — | 175 + repaso de D1 |
| D4 | #1–2, #16–19 | capas, TEE | 135 + 40 + simulacro 1 |
| D5 | Simulacro 2 + 2.ª vuelta a todo el Nivel 1 con tarjetas | | |
| D6 | Repaso ligero de los fallos | | |
