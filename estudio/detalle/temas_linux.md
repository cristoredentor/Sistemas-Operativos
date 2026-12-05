# Mapa de estudio: «LINUX POR DENTRO» (99 págs.)

Fuente: `presentaciones/LINUX POR DENTRO (1).pdf`. Las páginas que se citan son **páginas del PDF**; el número impreso en la diapositiva va desfasado (por ejemplo, la pág. 47 del PDF es la diapositiva «33»).

## Metodología

- **Menciones en slides**: conteo hecho con `grep`/regex por página, separando las páginas por el carácter `\f`. Formato: `N págs / M ocurrencias`. Ojo: 40 páginas (memoria 47–68, E/S 70–77, FS 81 y 86–87, seguridad 91–97) son **imágenes sin texto extraíble**. Las revisé visualmente en el PDF y transcribí sus términos clave a `work/transcripcion.txt`. Los conteos salen del texto extraído **más** esa transcripción (`work/combinado.txt`, script `work/cuenta.py`). Cuando el conteo sobre el texto puro es 0, se indica con «(img)».
- **Claves de las preguntas**:
  - `PP` = «Preguntas preentaciones.txt». Ahí, `PP#L1–L4` son las «Pregunta 1–4» de Linux (líneas 92–124), `PP#W1–W4` las preguntas 1–4 de Windows (líneas 126–158) y `PP#E-quantum` / `PP#E-64KB` las preguntas «por correo» (líneas 176–209).
  - `P#n` = «Preguntas.txt» (VMware).
  - `W11#n` = «PreguntasWindows11.txt».
  - `DK#n` = «Preguntas_Docker_Kubernetes.txt».
  - **D** = pregunta directa sobre el subtema. *i* = relación indirecta o comparativa: la pregunta trata de otro sistema, pero para responderla bien se usa el mecanismo de Linux.
- **Importancia (1–10)** = `2 + 3·(preguntas D) + 1·(preguntas i) + S`, donde S vale 0 si el tema aparece en ≤2 págs., 1 si aparece en 3–6 y 2 si aparece en ≥7. Tope: 10. Con † se marca un ajuste de +1 por ser un mecanismo transversal o una pieza que otras preguntas dan por supuesta. **Alta** ≥7 · **Media** 4–6 · **Baja** ≤3.
- **Tiempo**: lo que necesita un estudiante que ya vio el material para poder *explicar el mecanismo* por escrito. Es proporcional al volumen de diapositivas y a la importancia; los algoritmos con casos (árbol rojo-negro, buddy) incluyen tiempo para practicar a mano.

---

## 1. Introducción (págs. 3–10)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 1.1 Historia y origen | Stallman/FSF/GPL, Torvalds (Linux 0.01, 1991), UNICS→UNIX en C, MINIX (microkernel), POSIX 1003.1, Linux 5.11 >30 M líneas | 4–5 | 5 / 13 | — | 3 Baja | 5 |
| 1.2 GNU vs Linux, kernel monolítico | Linux = kernel monolítico (procesos, memoria, FS, drivers); GNU = gcc, glibc, bash, coreutils | 6 | 3 / 6 | — | 3 Baja | 5 |
| 1.3 Filosofía de diseño | Simple y consistente, «cada programa hace una cosa», sin redundancia, principio de la menor sorpresa (`ls A*` / `rm A*`) | 7 | 2 / 5 | — | 2 Baja | 5 |
| 1.4 Tres interfaces y estructura del kernel | Interfaz de usuario / de biblioteca / llamadas al sistema; modo usuario y modo kernel; POSIX especifica la biblioteca, no las syscalls; kernel en 3 bloques (E/S, memoria, procesos), con interrupciones y despachador abajo | 8–9 | 5 / 9 | *i*: P#1 (privilegiado/modo kernel), DK#1 (los contenedores comparten el kernel) | 5 Media | 15 |
| 1.5 Shell y tuberías | El shell es un programa de usuario; `<` `>`, `\|`, `&`; ejemplo `grep \| sort \| head \| tail >foo` | 10 | 4 / 11 | — | 3 Baja | 8 |

**Subtotal:** 38 min

## 2. Procesos y planificación (págs. 11–45)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 2.1 Proceso, PID, demonios, IPC | Proceso con un hilo inicial; árbol de procesos; `getpid`; demonio (cron); tuberías (leer vacía bloquea); señales (ignorar/atrapar/matar) | 12 | 7 / 15 | — | 4 Media | 10 |
| 2.2 fork, exec, waitpid, zombie | Un llamado y dos retornos (0 / PID del hijo); lo que se duplica y lo que se comparte; `sh`→fork→exec `ls` (task_struct, pila de kernel, el texto se comparte, se copian las tablas de páginas); exit(4) → status 0x0400; zombie | 13–15 | 6 / 20 | — (se usa en 5.6 y 6.6) | 4 Media † | 20 |
| 2.3 Tareas: task_struct y clone | Procesos e hilos son «tareas»; task_struct; `clone(fn, stack, flags, arg)`; CLONE_VM/FS/FILES/SIGHAND/PARENT: cada bit decide compartir o copiar | 16 | 3 / 9 | *i*: PP#W1 (Windows planifica threads), DK#1 (aislamiento de contenedores) | 5 Media | 15 |
| 2.4 Clases de planificación y nice | RT FIFO, RT RR (0–99), Sporadic (runtime/deadline/period), Timesharing (100–139); menor número = más prioridad; prioridad estática = 120 + nice; nice −20…+19 | 17–18 | 2 / 16 | *i*: PP#W1 (clase de prioridad) | 4 Media † | 15 |
| 2.5 Planificador O(1) y su problema | 140 colas × arreglo activo/expirado; intercambio de punteros; quantum de 800 ms (prio 100) a 5 ms (prio 139); bono/castigo ±5 por heurística de interactividad que fallaba | 19–20 | 2 / 7 | *i*: PP#E-quantum | 3 Baja | 15 |
| 2.6 CFS / vruntime / EEVDF | Ejecuta el nodo de más a la izquierda (menor vruntime); vruntime ponderado por prioridad; reinserción en O(log n); desde 6.6 → EEVDF | 20–21 | 3 / 8 | **D**: PP#L4 (inciso c) | 7 Alta † | 25 |
| 2.7 Árbol rojo-negro: reglas e inserción | 4 reglas (raíz negra, sin rojo-rojo, misma altura negra, NIL negro); inserta rojo; casos I0–I4 (tío rojo → repintar y subir; zigzag I3 → rotar en P; I4 → repintar y rotar en G); notación Δ | 22–29 | 11 / 58 | **D**: PP#L4 (inciso b: caso I4) | 7 Alta | 40 |
| 2.8 Árbol rojo-negro: borrado | Paso 0 (sucesor si tiene 2 hijos); R1–R4; déficit en x; P, S, C, F; D0–D4 (D1 S rojo; D2a/D2b; D3 sobrino cercano rojo; D4 sobrino lejano rojo) | 30–42 | 14 / 142 | **D**: PP#L4 (inciso a: R4 → D2a) | 7 Alta | 55 |
| 2.9 Rojo-negro vs AVL | El AVL es más estricto (diferencia ≤1); borrar en RBT ≤3 rotaciones vs O(log n) en AVL; altura ≤2 log₂(n+1) vs ≈1.44 log₂ n; por qué el planificador usa RBT | 43–45 | 3 / 9 | — | 3 Baja | 10 |

**Subtotal:** 205 min

## 3. Administración de memoria (págs. 46–68; casi todas son imagen)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 3.1 Dirección virtual, MMU y tabla de páginas | Programa → MMU (traduce y verifica) → RAM; el kernel decide y registra los mapeos; dirección virtual ≠ física | 47 | 5 / 9 (img) | *i*: PP#E-64KB (acceso sin mapeo → fallo) | 4 Media | 12 |
| 3.2 Espacio de direcciones: Text, Data, BSS, Heap, Stack | Regiones y su propósito; el texto se comparte y los datos son privados; BSS no se guarda en disco (el encabezado indica cuánto va en cero); el stack crece hacia abajo | 48–50, 54 | 5 / 27 (img) | **D**: PP#L1 (BSS) | 6 Media | 20 |
| 3.3 Copy-on-write | Comparten la zero page hasta que alguien escribe; entonces se crea un marco privado; cambia el mapeo, no la dirección virtual | 51 | 1 / 3 (img) | — (base de fork, 2.2) | 3 Baja † | 10 |
| 3.4 Heap: malloc, brk, mmap, munmap | malloc es de la biblioteca, no una syscall; brk mueve el fin del segmento de datos; mmap crea un mapeo; munmap lo quita; free no necesariamente devuelve memoria al kernel | 52–53 | 5 / 20 (img) | — | 3 Baja | 12 |
| 3.5 Memoria compartida y control | Marco compartido; la tabla mapea, la MMU aplica permisos, mutex/semáforo coordinan | 55 | 2 / 6 (img) | — | 2 Baja | 5 |
| 3.6 DMA y zonas | La CPU configura y el controlador DMA transfiere; ZONE_DMA (16 MB), DMA32, NORMAL, HIGHMEM | 56–57 | 4 / 14 (img) | — | 3 Baja | 10 |
| 3.7 mem_map y descriptores | Inventario de marcos; descriptores de página, de zona y de nodo; free_area[k] = bloques de 2^k marcos | 58–59 | 2 / 15 | — | 2 Baja | 10 |
| 3.8 Tablas de páginas multinivel | PGD → PUD → PMD → PT → offset; solo se crean las ramas necesarias; la TLB amortigua el costo | 60 | 1 / 6 | — | 3 Baja † | 12 |
| 3.9 Algoritmo buddy | Bloques contiguos en potencias de 2; dividir (64→32→16→8) y fusionar solo con el compañero («buddy») del mismo bloque | 61 | 4 / 9 | **D**: PP#L2 | 6 Media | 25 |
| 3.10 Slab, kmalloc y vmalloc | Cachés de objetos (task_struct): slabs llenos, parciales y vacíos; buddy entrega marcos y slab los subdivide; kmalloc da memoria físicamente contigua y vmalloc solo virtualmente contigua | 62–63 | 2 / 8 | — | 2 Baja | 10 |
| 3.11 De malloc a la RAM (VMA y fallo de página) | malloc → VMA en mm_struct → primer acceso: fallo → buddy asigna marco, se actualiza la tabla y la MMU reintenta | 64 | 1 / 4 (img) | *i*: PP#E-64KB | 3 Baja | 10 |
| 3.12 Recuperación: kswapd y PFRA | Marcas de agua alta y baja; kswapd despierta y el PFRA recupera; tipos de página (limpia de archivo, anónima → swap, archivo sucio); `free -h`, `/proc/buddyinfo` | 65–67 | 4 / 20 (img) | *i*: PP#W2 (working set/standby), P#4 (swapping del hipervisor) | 5 Media | 20 |
| 3.13 Reemplazo de páginas | Listas activa e inactiva; bits PG_active y PG_referenced (4 combinaciones); aproximación de LRU | 68 | 1 / 12 | *i*: PP#W2 | 3 Baja | 15 |

**Subtotal:** 171 min

## 4. Entrada/Salida (págs. 69–77; todas son imagen)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 4.1 Interfaz común: archivos especiales y drivers | Programa (open/read/write) → /dev/sda o /dev/tty → driver → dispositivo | 70 | 7 / 12 (img) | — | 4 Media | 12 |
| 4.2 Bloque vs carácter; major/minor | /dev/sda (bloques numerados) vs /dev/tty (flujo); 8:0 y 8:16; el major identifica al driver | 71 | 4 / 10 (img) | — | 3 Baja | 8 |
| 4.3 Ruta de read(): VFS, page cache y capa de bloques | read → VFS → page cache (un acierto evita el disco) → capa de bloques + driver (DMA); páginas sucias en escritura; DAX | 72–73 | 4 / 7 (img) | *i*: W11#1 (read-ahead/write-behind) | 4 Media | 12 |
| 4.4 Planificador de E/S | Agrupa y reordena peticiones (80, 12, 13, 40 → 12-13, 40, 80); menos desplazamientos del brazo | 73–74 | 3 / 5 (img) | — | 3 Baja | 10 |
| 4.5 Disciplina de línea | Modo canónico (edita la línea y entrega «hola») vs raw (cada tecla); termios; ioctl | 75 | 1 / 6 (img) | — | 2 Baja | 8 |
| 4.6 Sockets | TCP/UDP, sk_buff en el kernel; TCP fiable y ordenado vs UDP sin garantía | 76 | 2 / 7 (img) | — | 2 Baja | 6 |
| 4.7 Módulos cargables | Ampliar el kernel en caliente; reubicar, registrar e inicializar; modprobe; corren con privilegios de kernel | 77 | 2 / 5 (img) | — | 2 Baja | 6 |

**Subtotal:** 62 min

## 5. Sistema de archivos (págs. 78–89)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 5.1 Filosofía y evolución | «Todo es un archivo», Small is Beautiful; MINIX (14 caracteres, 64 MB) → ext (255 caracteres, 2 GB) → ext2 | 79 | 4 / 7 | — | 3 Baja | 6 |
| 5.2 Jerarquía, rutas y montaje | Árbol único desde /, sin letras de unidad; rutas absolutas y relativas; /bin /dev /etc /lib /usr /proc; montaje (a) separados (b) montados | 80–81 | 5 / 11 | — | 3 Baja | 8 |
| 5.3 VFS: propósito y objetos | Unifica ext4/ISO 9660/NFS; tablas de punteros a funciones; registro dinámico; superblock, i-nodo, dentry (dentry cache), file; tabla de descriptores → descripciones de archivos abiertos → i-nodos | 82–83 | 5 / 10 | — (también aparece en E/S, págs. 9 y 72) | 4 Media † | 15 |
| 5.4 Disposición de ext2 | MBR; grupos de bloques (superbloque, descriptor de grupo, bitmaps de bloques e i-nodos, tabla de i-nodos, datos); localidad con el directorio padre; preasigna 8 bloques | 84 | 3 / 14 | — | 3 Baja | 12 |
| 5.5 Directorios y resolución de rutas | Entrada (número de i-nodo, tamaño de entrada, tipo, longitud, nombre); resolver /usr/ast/file desde el i-nodo 2 (el 1 es de bloques defectuosos); stat | 85 | 3 / 9 | — | 3 Baja | 10 |
| 5.6 Tabla open-file-description | Por qué la posición no va en el i-nodo ni en el descriptor; padre e hijo comparten file_pos tras fork; un proceso no relacionado tiene su propia entrada | 86 | 3 / 4 (img) | — | 3 Baja | 12 |
| 5.7 Bloques indirectos | 12 bloques directos; indirecto simple 256 KB, doble 64 MB, triple 16 GB | 87 | 1 / 4 (img) | — | 2 Baja | 10 |
| 5.8 Journaling (ext3/ext4) | Riesgo de ext2 (escritura diferida 30 s); primero el journal, luego el disco; reproducción tras una caída; **idempotencia**; fsck | 88 | 2 / 11 | **D**: PP#L3 | 5 Media | 20 |
| 5.9 ext4: JBD y extents | JBD como búfer circular (transacción, handle atómico, log records); modos: todo / solo metadatos; checksums; extents = rangos contiguos; 16 GB→16 TB por archivo, FS de 1 EB | 89 | 4 / 9 | *i*: W11#3 (los runs de NTFS ≈ extents) | 4 Media | 15 |

**Subtotal:** 108 min

## 6. Seguridad (págs. 90–97; todas son imagen)

| Subtema | Conceptos clave | Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 6.1 Conceptos: UID/GID y propiedad | Multiusuario nativo; todo recurso lleva el UID/GID de su dueño; UID de 16 bits; grupos en una base central | 91 | 8 / 22 (img) | — | 4 Media | 10 |
| 6.2 Permisos rwx (9 bits) | Dueño/grupo/otros × r/w/x; modos típicos (rwxr-xr-x, rw-r--r--…); 000000000 como lock con O_CREAT; el archivo hereda UID/GID del creador | 92 | 2 / 12 (img) | — | 2 Baja | 12 |
| 6.3 root, directorios y /dev | root (UID 0); en directorios, x = permiso de búsqueda; dispositivos en /dev protegidos con rwx (/dev/lp); el dilema del acceso legítimo | 93 | 4 / 8 (img) | — | 3 Baja | 10 |
| 6.4 SETUID, UID efectivo y SETGID | UID real vs efectivo; passwd con SETUID root; demonio de impresión; SETGID | 94 | 3 / 14 (img) | — | 3 Baja | 15 |
| 6.5 Llamadas al sistema de seguridad | chmod (0755), access (usa UID/GID **reales**), getuid/geteuid/getgid/getegid, chown/setuid/setgid (solo root), −1 en caso de error | 95 | 2 / 6 (img) | — | 2 Baja | 8 |
| 6.6 login, fork y validación en open() | /bin/login: hash de la clave, /etc/passwd, setuid/setgid, stdin/stdout/stderr, exec del shell; la identidad se hereda por fork; los permisos se revisan solo en open(), no en read/write; chmod no revoca descriptores ya abiertos | 96–97 | 2 / 3 (img) | — | 2 Baja | 12 |

**Subtotal:** 67 min

---

## Totales

| Tema | Págs | Subtemas | Alta | Media | Baja | Preguntas D | Tiempo (min) |
|---|---|---|---|---|---|---|---|
| 1. Introducción | 3–10 | 5 | 0 | 1 | 4 | 0 | 38 |
| 2. Procesos y planificación | 11–45 | 9 | 3 | 4 | 2 | 1 (PP#L4, 3 incisos) | 205 |
| 3. Memoria | 46–68 | 13 | 0 | 4 | 9 | 2 (PP#L1, PP#L2) | 171 |
| 4. E/S | 69–77 | 7 | 0 | 2 | 5 | 0 | 62 |
| 5. Sistema de archivos | 78–89 | 9 | 0 | 3 | 6 | 1 (PP#L3) | 108 |
| 6. Seguridad | 90–97 | 6 | 0 | 1 | 5 | 0 | 67 |
| **Total** | 99 | **49** | **3** | **15** | **31** | **4** | **651 min ≈ 10 h 51 min** |

Orden de estudio sugerido: 2.6–2.8 (CFS + rojo-negro, 120 min) → 3.9 buddy → 3.2 BSS → 5.8 journaling → 3.12/3.13 recuperación y reemplazo → 2.2–2.4 → todo lo demás.

---

## Preguntas de los archivos que caen en esta presentación

### Directas (todas en «Preguntas preentaciones.txt», líneas 92–124)

| Clave | Pregunta | Subtema(s) | Respuesta del archivo / núcleo de la explicación |
|---|---|---|---|
| PP#L1 | «El ______ es el segmento que contiene las variables globales y estáticas no inicializadas o inicializadas en cero» | 3.2 | **BSS**. Conviene agregar que no ocupa espacio en el ejecutable: el encabezado indica su tamaño y el kernel lo llena con ceros (págs. 49–50) |
| PP#L2 | «El ______ es el algoritmo que usa Linux para asignar y liberar bloques de marcos físicos mediante divisiones y fusiones en potencias de dos» | 3.9 (también 3.7 free_area y 3.10 slab) | **Buddy algorithm**. Divide 64→32→16→8 y fusiona solo con su compañero (pág. 61) |
| PP#L3 | «¿Por qué las operaciones del journal de ext3/ext4 deben ser idempotentes?» | 5.8 (también 5.9) | Si el sistema cae *durante* la recuperación, el diario se vuelve a reproducir desde el inicio. Si repetir una operación (p. ej., marcar un bloque como libre) causara errores, la recuperación quedaría corrupta (pág. 88) |
| PP#L4 | Árbol rojo-negro con raíz 26 (N), hijos 10 y 35 (R) y nietos 3, 18, 30, 47 (N); la tarea de vruntime 3 corre y pasa a 20. a) sacar 3, b) insertar 20, c) qué corre después | a) 2.8 · b) 2.7 · c) 2.6 | a) 3 es negro y sin hijos → **R4**; P = 10 rojo, S = 18 negro con C y F NIL → **D2a**: 18→rojo y 10→negro. b) 20 entra rojo como hijo derecho de 18; P rojo, tío NIL (negro) y en línea → **I4**: 18→negro, 10→rojo, rotación izquierda en 10 → 18 (N) con hijos 10 y 20 (R). c) Corre **10**, que queda como nodo de más a la izquierda |

### Indirectas o comparativas (otro sistema, pero el mecanismo de Linux sirve para contrastar)

| Clave | Pregunta (resumen) | Subtema de Linux relacionado | Por qué sirve |
|---|---|---|---|
| PP#W1 | En Windows, ¿se planifican procesos o threads? ¿Para qué sirve la clase de prioridad? | 2.3, 2.4 | En Linux todo es una *tarea* (task_struct/clone) y se planifican hilos; la prioridad estática = 120 + nice equivale a la «prioridad base» |
| PP#W2 | Página limpia que sale del working set → lista standby; fallo suave vs duro | 3.12, 3.13 | Contrasta con las listas activa/inactiva + PG_referenced y con el PFRA (descartar páginas limpias de archivo vs mandar anónimas a swap) |
| PP#E-quantum | ¿Cuánto mide el quantum en Windows? | 2.5 | En O(1) el quantum depende de la prioridad (800 ms → 5 ms); CFS no usa un quantum fijo |
| PP#E-64KB | Los 64 KB sin mapear atrapan apuntadores nulos | 3.1, 3.11 | Equivale a un acceso fuera de cualquier VMA → fallo de página no resoluble |
| W11#1 | Vista, read-ahead, write-behind, FlushFileBuffers | 4.3 | Page cache (acierto evita disco; páginas sucias = escritura diferida) |
| W11#3 | ¿Qué es un *run* en NTFS? | 5.9 | Un run ≈ un *extent* de ext4 (rango de bloques contiguos) |
| DK#1 | Contenedor vs VM: kernel compartido y namespaces | 1.4, 2.3 | Los contenedores usan el mismo kernel Linux; el aislamiento sale de flags de clone y namespaces (los namespaces no vienen en las diapositivas) |
| P#1 | Trap-and-emulate y POPF en x86 | 1.4 | Distinción modo usuario/kernel e instrucciones privilegiadas |
| P#4 | Overcommitment de memoria en ESX (ballooning, swapping) | 3.12 | Analogía con la recuperación de marcos (kswapd/PFRA, swap) |

Ninguna pregunta de los archivos toca directamente E/S (4.x) ni seguridad (6.x) de Linux. Aun así, 6.4–6.6 (SETUID, validación solo en open) y 5.6 (open-file-description) son buenos candidatos para preguntas abiertas de tipo «explica el mecanismo».
