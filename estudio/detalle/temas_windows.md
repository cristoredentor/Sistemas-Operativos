# Mapa de temas: Windows (examen final de Sistemas Operativos)

**Presentaciones fuente**
- **WPD** = `Windows por dentro (1).txt`, 26 páginas (Tanenbaum, cap. 11: contexto, objetos, procesos, scheduling y memoria; 11.1–11.5).
- **W11** = `Windows 11.6-11.11.txt`, 46 páginas (caché, E/S, NTFS, energía, virtualización y seguridad; 11.6–11.11).

**Archivos de preguntas y cómo se citan**
- **PP** = `Preguntas preentaciones.txt`. Tiene varias secciones: Raft/TEE (líneas 1–89), Linux "Pregunta 1–4" (l. 92–124), **Windows 1–4** (l. 126–158 → `PP-Win#1..4`) y las **preguntas por correo** (l. 160–209 → `PP-Correo#1` lenguaje, `#2` líneas de código, `#3` quantum, `#4` 64 KB vacíos).
- **PW11** = `PreguntasWindows11.txt`, #1–#4.
- **P** = `Preguntas.txt`, #1–#4 (VMware; para Windows solo cuentan de forma *indirecta*).
- **PDK** = `Preguntas_Docker_Kubernetes.txt`, #1–#7 (para Windows solo cuentan de forma *indirecta*).

**Método**
- *Menciones en slides*: páginas (separadas por salto de página `\f` en el txt) en las que aparece al menos una vez una expresión regular característica del subtema; `m` = número total de coincidencias. Lo calculó el script `/tmp/claude-1000/s/376240795404/scratchpad/work/count.py`. Si la regex atrapa falsos positivos, se marcan con *(aj.)* y se da la lista ajustada a mano. Ojo: W11 págs. 11, 13, 15 y 40 son figuras del libro con poco texto, así que grep subcuenta esas páginas.
- **⇄ = el subtema aparece en las dos presentaciones** (eso cuenta como repetición).
- *Preguntas*: **D** = directa (la pregunta trata justo de ese subtema); *ind.* = indirecta (otro tema que se puede conectar con el subtema, o la respuesta lo usa de forma secundaria).
- **Importancia (1–10)**: base 2; +3 por cada pregunta directa (+1.5 si el subtema es parte secundaria de la respuesta); +0.5 por cada indirecta; +1 si tiene ≥3 páginas y +2 si tiene ≥6; +1 si aparece en ambas presentaciones (⇄); ±1 a criterio según qué tanto se presta para preguntas abiertas del tipo "explica el mecanismo". Tope 10.
- **Tiempo (min)**: para alguien que ya vio el material pero tiene que poder explicar el mecanismo con sus palabras (incluye repasar la figura del libro y practicar una respuesta).

---

## Jerarquía general

1. **A. Contexto y arquitectura de Windows NT** (WPD 1–10; repaso en W11 16, 24, 35)
   - A1 Dos linajes (MS-DOS vs NT) · A2 API Win32 vs API nativa (ntdll) · A3 Demo: portar pthreads a Win32 · A4 Registry y hives · A5 Capas: modo usuario/kernel, HAL, Kernel, Executive y drivers · A6 DPC, APC y dispatcher objects · A7 Arranque (clásico y Windows 11) · A8 Datos del código: lenguaje, LOC y portabilidad (solo viene en las preguntas)
2. **B. Objetos, procesos y modo usuario** (WPD 11–16)
   - B1 Object Manager, handles, namespace y Parse · B2 Tipos de objeto · B3 Subsistemas, DLLs y servicios (y lo que cambió en Win11) · B4 Job, proceso, thread, fiber y thread pool
3. **C. Scheduling** (WPD 17–20; W11 9 y 26 como ecos)
   - C1 Cuándo se planifica y el quantum · C2 32 niveles y clases de prioridad · C3 Algoritmo del scheduler · C4 Boosts e inversión de prioridades (autoboost)
4. **D. Memoria virtual** (WPD 21–25; W11 3 y 29 como ecos)
   - D1 Espacio de direcciones de 64 bits, 64 KB vacíos y estados de página · D2 VADs, tablas de páginas y fallos de página · D3 Working set (concepto y algoritmo) · D4 Listas de marcos y fallos suaves
5. **E. Caché y E/S** (W11 2–16; ecos en WPD 3, 7, 8)
   - E1 Cache Manager y vistas de 256 KB · E2 Read-ahead, write-behind y FlushFileBuffers · E3 Panorama de E/S y Plug and Play · E4 Instantáneas (shadow copies) y Storage Spaces · E5 E/S asíncrona y prioridades de E/S · E6 Llamadas al sistema de E/S (Nt*File) · E7 IRP, pila de drivers y tabla de despacho · E8 Fiabilidad de drivers (BSOD, Driver Verifier, WDF, UMDF)
6. **F. Sistemas de archivos / NTFS** (W11 17–22; ecos en WPD 8, 10, 11)
   - F1 FAT vs NTFS vs ReFS · F2 MFT y atributos residentes/no residentes · F3 Runs, fragmentación y directorios (B+) · F4 Compresión, journaling y cifrado (BitLocker/EFS)
7. **G. Administración de energía** (W11 23; ecos en WPD 8, 9)
   - G1 Hibernación, standby, connected standby y WNS
8. **H. Virtualización (Hyper-V)** (W11 24–34; eco en WPD 10)
   - H1 Arquitectura de Hyper-V por particiones · H2 SLAT e hypercalls · H3 Schedulers del hipervisor · H4 Rutas de E/S virtualizada · H5 VMs respaldadas por VA (VA-backed) · H6 Silos, contenedores y sistema de archivos en capas · H7 Procesos aislados por hardware
9. **I. Seguridad** (W11 35–46; ecos en WPD 10, 11, 13, 15)
   - I1 VBS/VSM: VTL0/VTL1, Secure Kernel y trustlets · I2 Herencia C2, ruta segura y Windows Hello · I3 Token de acceso · I4 Descriptor de seguridad, DACL/SACL y SRM · I5 Niveles de integridad, UAC y Credential Guard · I6 Mitigaciones (memoria y CFI) · I7 Hotpatch · I8 Capas de contención y Defender

---

## A. Contexto y arquitectura de Windows NT

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| A1 Dos linajes | Familia MS-DOS (3.x, 95, 98, Me) ya terminada vs familia NT (NT 3.1 … 11) que sigue viva; todo el curso trata de NT | WPD 2 | 1 pág (WPD 2), m=5 | — | 2 | 5 |
| A2 API Win32 vs API nativa ⇄ | Win32 es la API documentada; ntdll.dll es la API nativa de NT, poco publicada. Mapeos: CreateThread→NtCreateThread, ReadFile→NtReadFile, VirtualAlloc→NtAllocateVirtualMemory; Win32 terminó siendo la única personalidad | WPD 3, 13, 14; W11 10–11 (llamadas Nt*), 39–40 (funciones Win32 de seguridad) | 7 págs (WPD 3,4,6,13,14; W11 39,40), m=17 | ind.: PP-Win#4 (la entrega al espacio de usuario pasa por esta frontera) | 5 | 15 |
| A3 Demo: productor-consumidor en Windows | `cl` no compila (falta unistd.h); con MinGW `gcc` sí corre pero depende de libwinpthread-1.dll; reescrito en Win32 corre sin esa DLL. Equivalencias: pthread_create→CreateThread, sem_wait→WaitForSingleObject, sem_post→ReleaseSemaphore | WPD 4 | 1 pág (WPD 4), m=6 | — | 3 | 10 |
| A4 Registry y hives ⇄ | Registry → hives → claves → valores; los hives son archivos; el hive SYSTEM se carga al arrancar y dice qué drivers usar; Key es un tipo de objeto; en Win11 los silos lo virtualizan con filtros | WPD 5, 9, 12; W11 31, 41 | 7 págs (WPD 5,6,9,12; W11 18,31,41), m=14 *(aj.: W11 18 es "registro" de la MFT, falso positivo → 6)* | — | 4 | 10 |
| A5 Capas: HAL, Kernel, Executive y drivers ⇄ | Modo usuario (apps, DLLs, Win32) vs modo kernel. **HAL**: esconde registros de dispositivos, interrupciones, DMA, timers, spin locks y BIOS. **Kernel**: planifica threads, maneja interrupciones y trampas. **Executive**: los gestores (Object, Process, Memory, I/O, Cache, Security, PnP/Power). **Drivers**: DLLs que forman una pila por dispositivo. Lo que el HAL **no** abstrae: los dispositivos concretos y la MMU | WPD 6–8; W11 16 (drivers en modo kernel), 24/35 (NTOS en Hyper-V/VSM) | 9 págs (WPD 3,6,7,8,9,14; W11 16,24,35), m=25 | **D: PP-Win#3**; ind.: PP-Correo#1 (el executive está en C y es casi portable, salvo el gestor de memoria) | 9 | 35 |
| A6 DPC, APC y dispatcher objects ⇄ | Control objects: DPC (Deferred Procedure Call) y APC (Asynchronous Procedure Call); dispatcher objects para sincronizar. El DPC corre en el contexto de cualquier hilo; el APC en el de un hilo específico. En una lectura de disco el DPC deja los datos en un búfer del kernel y el APC los copia al usuario. El DPC también interviene al terminar una E/S o vencer un timeout; el APC sirve de callback en la E/S asíncrona | WPD 7, 17; W11 8 | 3 págs (WPD 7,17; W11 8), m=7 | **D: PP-Win#4** | 8 | 25 |
| A7 Arranque (clásico y Windows 11) ⇄ | BIOS → BootMgr (¿hibernada? → WinResume) → WinLoad (ntoskrnl, HAL, hive SYSTEM, drivers de arranque) → se inicializan HAL, kernel y executive → smss.exe (≈ init) → csrss y winlogon. Recuperación: última configuración buena, modo seguro, consola de recuperación; Vista agregó diagnóstico de memoria. **Win11**: UEFI, BCD, Secure Boot (cada pieza revisa la firma de la siguiente), TPM/Measured Boot (protege la llave de BitLocker), hipervisor y secure kernel, WinRE | WPD 9, 10; W11 32 (smss/csrss en un contenedor) | 8 págs (WPD 5,6,7,9,10,14; W11 6,32), m=31 *(aj.: dedicadas WPD 9–10; WPD 14 es falso positivo → 7)* | ind.: PW11#4 (la hibernación pasa por WinResume) | 5 | 20 |
| A8 Datos del código (lenguaje, LOC, ensamblador) | Escrito en C/C++; el kernel NTOS casi todo en C; ensamblador ≈2 % en x86 y <1 % en x64 (por portabilidad). LOC: NT 3 M, NT4 16 M, 2000 30 M, XP 50 M, Vista 70 M | **No está en las slides** (solo en la respuesta de PP) | 0 págs | **D: PP-Correo#1, PP-Correo#2** | 6 | 10 |

## B. Objetos, procesos y modo usuario

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| B1 Object Manager, handles, namespace ⇄ | "Todo es un objeto": handles, nombres y permisos, que se revisan una sola vez, al abrir; los objetos viven en memoria del kernel y desaparecen al reiniciar. Proceso → tabla de handles → objeto. Encabezado: nombre, seguridad (ACL), contador de uso, tipo. Namespace (\Device, \BaseNamedObjects, \DosDevices). Ejemplo de abrir `C:\foo\bar`: el Object Manager resuelve `\??\C:`, el método Parse le pasa el resto al I/O manager → NTFS → nuevo objeto File + handle | WPD 11; W11 11 (NtCreateFile da un handle), 31 (namespaces de silos), 39 (OpenXXX → handle) | 6 págs (WPD 11,15,16; W11 11,31,39), m=17 | — | 6 | 25 |
| B2 Tipos de objeto | Sincronización (Event, Mutex, Semaphore), ejecución (Process, Thread, Job), memoria/seguridad (Section, File mapping, Access token), E/S (File, Device, Driver, Key). No hay que memorizarlos: un solo mecanismo maneja todos | WPD 12 | 4 págs (WPD 4,12; W11 8,23), m=9 *(aj.: W11 23 "Eventos de red" es falso positivo → 3)* | — | 3 | 5 |
| B3 Subsistemas, DLLs y servicios (+ Win11) ⇄ | Subsistemas Win32/POSIX/OS/2 (ganó Win32; en Win11 POSIX ya no viene). DLLs compartidas (ahorran memoria; riesgo: DLL hell). Servicios: lsass.exe (login y token), svchost.exe (agrupa servicios). Desde Windows 10 casi cada servicio va en su propio svchost, salvo con poca RAM. lsass vuelve a salir en Credential Guard | WPD 13, 14; W11 32, 35, 41 | 6 págs (WPD 4,13,14; W11 32,35,41), m=21 | — | 5 | 15 |
| B4 Job, proceso, thread, fiber, thread pool | Job = límites comunes a varios procesos; proceso = contenedor (memoria, handles, token) que **no corre**; thread = lo que corre en la CPU, con 2 stacks (usuario y kernel); fiber = la planifica la app en modo usuario. Win11: los jobs agrupan las apps de la Store (suspender/reanudar/cerrar juntas; un proceso no puede salir de su job); thread pool | WPD 15, 16 | 3 págs (WPD 12,15,16), m=15 | **D (parcial): PP-Win#1** (el proceso es un contenedor y no se ejecuta) | 7 | 20 |

## C. Scheduling

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| C1 Cuándo se planifica y el quantum | Se cambia de thread cuando se bloquea o espera, cuando señala un objeto (semáforo), cuando se le acaba el quantum, cuando termina una E/S o vence una espera con tiempo límite (DPC). Estados Ready/Running/Waiting. Quantum ≈20 ms en escritorio y ≈180 ms en servidor (libro anterior); los threads en primer plano reciben más quantums; se mide en ticks | WPD 17, 19 | 2 págs (WPD 17,19), m=6 | **D: PP-Correo#3** | 6 | 15 |
| C2 32 niveles y clases de prioridad ⇄ | 16–31 tiempo real (requiere un token especial); 1–15 variable (aplicaciones normales); 0 = thread de página cero; idle. La prioridad base sale de la clase del proceso (SetPriorityClass) combinada con la prioridad relativa del thread. Ecos: las prioridades de E/S salen del hilo (W11 9); el root scheduler pasa las prioridades del invitado a hilos (W11 26) | WPD 18–20; W11 9, 26 | 8 págs (WPD 18,19,20,21,24,26; W11 9,26), m=21 *(aj.: WPD 21/24 hablan de prioridad de página y WPD 26 es resto de la portada → 5)* | **D: PP-Win#1** | 8 | 20 |
| C3 Algoritmo del scheduler ⇄ | Arreglo de 32 listas de listos; revisa de la 31 a la 0 y corre el primero de la primera lista no vacía durante un quantum; al acabarse va al final de su lista (Round Robin entre iguales); **solo ve threads, no procesos**; si no hay nadie listo corre idle. Contraste con los schedulers de Hyper-V (W11 26) | WPD 19; W11 26 | 3 págs (WPD 18,19; W11 26), m=12 | **D: PP-Win#1**; ind.: PP-Correo#3 | 9 | 20 |
| C4 Boosts e inversión de prioridades | El thread sube de prioridad al despertar, sin pasar de 15: disco +1, serial +2, teclado +6, sonido +8; semáforo liberado +2 en primer plano / +1 si es mutex o evento; entrada a su ventana. Inversión: T1(4) tiene un pushlock, T2(8) le quita la CPU y T3(12) se queda esperando; **autoboost** le da a T1 un priority floor de 12 hasta que suelte el pushlock | WPD 20 | 1 pág (WPD 20), m=6 | — | 5 | 20 |

## D. Memoria virtual

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| D1 Espacio de 64 bits, 64 KB vacíos, estados de página | Direcciones de 48 bits = 256 TB: 128 TB privados del proceso + 128 TB del kernel (compartidos, así que una llamada al sistema no cambia la tabla de páginas). Los 64 KB vacíos al inicio y al final atrapan errores con 0 y con −1. Páginas de 4 KB, tabla de 4 niveles. Estados: libre, reservada, comprometida, en RAM | WPD 21 | 1 pág (WPD 21), m=11 | **D: PP-Correo#4** | 7 | 20 |
| D2 VADs, tablas de páginas y fallos de página ⇄ | Al pedir memoria solo se anota un VAD (rango, de dónde salen los datos, permisos) y la tabla de páginas queda vacía; el primer acceso provoca un fallo de página → se busca el VAD (si no hay, violación de acceso) → se lee la página, se le da un marco y se llena la PTE. Los VADs de cada proceso están en un árbol balanceado. La MMU la maneja el Memory Manager (el HAL no la abstrae). El Cache Manager se apoya en los fallos de página (W11 3) | WPD 21, 22; W11 3, 29 | 6 págs (WPD 21,22; W11 2,3,9,24), m=14 | **D: PP-Correo#4** (no hay VAD → excepción); ind.: PP-Win#3 (MMU/gestor de memoria) | 9 | 25 |
| D3 Working set (concepto y algoritmo) | En Windows, el working set son las páginas que el proceso puede usar sin fallo (lo cargado); en el curso es w(k,t) (lo usado recientemente). El working-set manager corre cada segundo y solo actúa cuando falta memoria: (1) con memoria de sobra, apaga bits A y calcula edades; (2) cuando escasea, el proceso ya no crece y reemplaza su página más vieja; (3) cuando no hay, recorta los working sets, empezando por los procesos que más se pasan de su máximo (aproximación de LRU con el bit A); primero salen las páginas de prioridad 0–7 | WPD 23, 24 | 3 págs (WPD 23,24,25), m=15 | **D: PP-Win#2** | 8 | 25 |
| D4 Listas de marcos y fallos suaves | Toda página física fuera de un working set está en una lista: standby (limpia, se recupera sin disco), modified (sucia, hay que escribirla), free, zeroed. Volver a pedirla desde standby o modified es un **fallo suave** | WPD 24, 25 | 3 págs (WPD 24,25; W11 23), m=14 *(aj.: W11 23 es "standby" de energía → 2)* | **D: PP-Win#2** | 8 | 15 |

## E. Caché y Entrada/Salida

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| E1 Cache Manager y vistas de 256 KB ⇄ | Guarda regiones de archivos, no bloques; uno solo para todos los sistemas de archivos. Mapea vistas de 256 KB en el kernel y copia de ahí al búfer del programa; si la página no está en RAM, el Memory Manager la trae (el caché ni se entera). Por eso el sistema de archivos no traduce posiciones a bloques antes de usar el caché | W11 2–3; WPD 8 (Cache en el executive) | 4 págs (WPD 8; W11 1,2,3), m=11 | **D: PW11#1** | 7 | 20 |
| E2 Read-ahead, write-behind, FlushFileBuffers | Read-ahead detecta el acceso secuencial y trae lo que sigue (como prefetching). Write-behind escribe las páginas sucias después; FlushFileBuffers obliga a escribir ya; al crecer un archivo primero se escriben ceros | W11 4 | 1 pág (W11 4), m=3 | **D: PW11#1** | 6 | 10 |
| E3 Panorama de E/S y Plug and Play ⇄ | Casi 1 millón de drivers distintos; todo es un driver (sistemas de archivos, antivirus, volúmenes, red); 4 piezas: PnP, energía, I/O Manager y WDM. PnP: el driver del bus pregunta en cada ranura → cada dispositivo contesta → se reparten recursos → se carga el driver (objeto driver) → un objeto dispositivo por aparato. USB en cualquier momento, SCSI solo al arrancar | W11 5, 6; WPD 8 (I/O, PnP/Power), 11 | 6 págs (WPD 8,11; W11 5,6,12,16), m=10 | ind.: PP-Win#3 (dispositivos = drivers, porque el HAL no los abstrae) | 6 | 15 |
| E4 Instantáneas y Storage Spaces | Shadow copy: foto del volumen que solo guarda lo que cambia; sirve para recuperar archivos borrados y respaldar sin apagar. Storage Spaces: un pool de discos → discos virtuales; thin provisioning (más grandes que el espacio real) | W11 7 | 1 pág (W11 7), m=6 | **D: PW11#2** | 6 | 10 |
| E5 E/S asíncrona y prioridades de E/S ⇄ | El hilo lanza la E/S y sigue; se entera del fin por evento, puerto de terminación (cola de avisos), callback (APC) o polling. Prioridades: crítica (Memory Manager), alta (multimedia, que puede reservar ancho de banda), normal, baja/muy baja (fondo); la prioridad sale del hilo o se fija a mano. Un IRP pendiente equivale a E/S asíncrona | W11 8, 9, 14; WPD 7 (APC) | 4 págs (W11 8,9,14,16), m=8 | ind.: PP-Win#4 (APC entrega el resultado) | 6 | 15 |
| E6 Llamadas al sistema de E/S (Nt*File) ⇄ | NtCreateFile (abre y da un handle), NtReadFile/NtWriteFile, NtFlushBuffersFile, NtQuery*/NtSet*, NtLockFile/NtUnlockFile, NtDeviceIoControlFile, NtFsControlFile, NtCancelIoFile, NtNotifyChangeDirectoryFile | W11 10, 11; WPD 3 (ReadFile→NtReadFile) | 3 págs (WPD 3; W11 10,11), m=17 | — | 4 | 10 |
| E7 IRP, pila de drivers, tabla de despacho ⇄ | El I/O Manager crea el IRP (operación, búferes, MDL); IoCallDriver lo baja por la pila (filtro que cifra/comprime → driver de función → driver de bus → hardware); IoCompleteRequest lo sube de vuelta. El objeto dispositivo lleva al objeto driver; su tabla de despacho (CREATE, READ, WRITE, FLUSH, IOCTL, CLEANUP, CLOSE) dice qué función atiende cada operación; el driver la pasa abajo, la termina o la deja pendiente. Driver monolítico vs apilado. WPD 8: pila filtros+NTFS → volume manager → class/mini-port | W11 12–15; WPD 8 | 5 págs (WPD 8; W11 12,13,14,15), m=17 | — | 6 | 25 |
| E8 Fiabilidad de drivers | La mayoría de los pantallazos azules vienen de drivers (corren en modo kernel); E/S asíncrona + PnP = condiciones de carrera; por eso existen Driver Verifier, WDF y UMDF | W11 16 | 1 pág (W11 16), m=5 | ind.: PP-Win#3 | 4 | 5 |

## F. Sistemas de archivos / NTFS

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| F1 FAT vs NTFS vs ReFS ⇄ | FAT: tabla de asignación, sin control de acceso ni journaling (USB/legado). NTFS: MFT y atributos, permisos y cifrado, journaling (uso general). ReFS: metadatos con integridad, resiliencia, autorreparación (servidores). NTFS es un driver más en la pila | W11 17; WPD 8, 11; W11 6 | 7 págs (WPD 8,11; W11 1,6,17,18,20), m=12 | — | 4 | 10 |
| F2 MFT y atributos residentes/no residentes | MFT = índice central de NTFS; al menos un registro de 1 KB por archivo o directorio. Residente: el valor cabe en el registro; no residente: va en otros bloques y el registro dice dónde | W11 18, 19 | 5 págs (W11 17–21), m=10 | **D: PW11#3** | 7 | 20 |
| F3 Runs, fragmentación y directorios | Run = bloques seguidos guardados como (inicio, cuántos); solo se usan para datos no residentes. Si hay muchos runs, el registro base (102) apunta a registros de extensión (105, 108). Directorio pequeño: entradas en su propio registro (núm. MFT + nombre); directorio grande: árbol B+ ordenado alfabéticamente | W11 20, 21 | 2 págs (W11 20,21), m=6 | **D: PW11#3** | 7 | 20 |
| F4 Compresión, journaling y cifrado ⇄ | Compresión transparente en grupos de 16 bloques; journaling: anota cada cambio de estructura antes de hacerlo; BitLocker cifra casi todo el volumen y EFS cifra archivos/carpetas; el TPM protege la llave de BitLocker (WPD 10) | W11 22; WPD 10 | 5 págs (WPD 10; W11 12,17,22,34), m=11 | ind.: PP-Linux "Pregunta 3" (idempotencia del journal en ext3/ext4; sirve para comparar) | 5 | 15 |

## G. Administración de energía

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| G1 Hibernación, standby, connected standby, WNS ⇄ | Hibernación: RAM a disco, consumo cero, restaura el estado (BootMgr → WinResume). Standby: RAM energizada, consumo bajo, reactivación rápida. Connected standby: RAM + red selectiva, despierta con eventos de red. WNS: servicio de notificaciones, no despierta con cualquier paquete. El executive tiene un gestor de PnP/Power | W11 23; WPD 8, 9 | 5 págs (WPD 8,9; W11 1,5,23), m=10 | **D: PW11#4** | 7 | 15 |

## H. Virtualización (Hyper-V)

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| H1 Arquitectura de Hyper-V por particiones ⇄ | Hipervisor tipo 1 sobre el hardware; partición raíz (HCS, VMMS, VMWP, VDEVs, VID, VSPs, VMBus, WinHvr) vs hija iluminada (VSCs, VMBus, WinHv) vs hija no iluminada (emulación). En Win11 el arranque carga el hipervisor y el secure kernel (WPD 10) | W11 24, 27; WPD 10 | 8 págs (WPD 10; W11 24–28,33,35), m=29 | ind.: P#1, P#2, P#3 (VMM, trap-and-emulate, world switch de VMware: sirven para contrastar con un hipervisor tipo 1) | 6 | 30 |
| H2 SLAT e hypercalls | GVA → GPA (tablas del invitado) → SLAT (EPT/NPT/Stage 2) → SPA; permisos R/W/X forzados; hypercalls con superficie mínima; la partición raíz mapea 1:1 (GPA = SPA). La SLAT también es la base de VBS/HVCI | W11 25 (+ 29, 30, 35, 45) | 6 págs (W11 25,29,30,35,45,46), m=28 | ind.: P#4 (memoria en hipervisores: overcommit) | 5 | 20 |
| H3 Schedulers del hipervisor | Classic (VPs en Round-Robin; afinidad, reservas, pesos); Core (Azure: un núcleo SMT = 1 partición, evita que una VM espíe a otra); Root (cliente: VP → hilo de Windows y las prioridades del invitado se pasan a hilos) | W11 26 | 1 pág (W11 26), m=4 | — | 3 | 10 |
| H4 Rutas de E/S virtualizada | Emulada (intercepción → VID → VDEV; teclado/ratón); paravirtual (StorVSC → VMBus → StorVSP → vhdmp.sys → pila de archivos → disco); SR-IOV/DDA (driver nativo, MMIO + IOMMU, VF/PF) | W11 27, 28 | 2 págs (W11 27,28), m=14 | — | 4 | 15 |
| H5 VA-backed VMs | La RAM de la VM es memoria virtual del proceso vmmem del host; la Guest SLAT dice a qué SPA va cada GPA (X = sin página todavía); las DLL se mapean como archivo y la VM comparte la misma página física con los procesos del host; base de la Utility VM y de WSL | W11 29, 30 (+33, 34) | 4 págs (W11 29,30,33,34), m=6 | ind.: P#4 (compartir páginas por contenido / overcommit) | 4 | 20 |
| H6 Silos, contenedores y FS en capas | App Silo (MSIX: filtros de archivos y registro) vs Server Silo (todos los namespaces en \Silos\ID); comparten el kernel del host y no pueden cargar drivers ni cambiar la hora. FS en capas: wcifs.sys combina base image + layers (deltas y tombstones). Contenedor aislado con Hyper-V: Utility VM VA-backed con kernel dedicado | W11 31–33 | 6 págs (WPD 15; W11 29,31,32,33,46), m=19 *(aj.: WPD 15 "contenedor" = proceso, falso positivo → 5)* | ind.: PDK#1 (contenedor vs VM: comparte kernel), PDK#2 (imagen vs contenedor ≈ base image + capas) | 5 | 20 |
| H7 Procesos aislados por hardware | MDAG (Edge/Office) en una Utility VM desechable; Windows Sandbox (reutiliza el SO del host); RAIL/RDP + GPU virtual; WSL/WSA en VA-backed VM (Linux/Android) + compresión | W11 34, 46 | 2 págs (W11 34,46), m=9 | — | 3 | 10 |

## I. Seguridad

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| I1 VBS/VSM: VTL0/VTL1, Secure Kernel, trustlets ⇄ | VTL0 (modo normal: NTOS, drivers, lsass) vs VTL1 (Secure Kernel, trustlets IUM: LsaIso, biometría, llaves); VTL1 controla la SLAT de VTL0; HVCI, KCFG, KCET, HyperGuard; IOMMU. El arranque de Win11 carga el secure kernel | W11 35 (+36, 41, 45, 46); WPD 10 | 5 págs (W11 35,36,41,45,46), m=31 (+WPD 10 "secure kernel") | ind.: PP-Raft#3 / PP-Autoexamen#5 y PDK#7 (TEE: aislamiento por hardware de datos en uso, análogo a VTL1) | 6 | 25 |
| I2 Herencia C2, ruta segura, Windows Hello | Requisitos C2: CTRL-ALT-DEL (secure attention sequence), DAC/privilegios, páginas puestas en cero, auditoría; Windows Hello: cámara IR/huella → IOMMU + VBS → trustlet en VTL1 | W11 36 | 3 págs (W11 36,38,39), m=7 *(aj.: dedicada W11 36)* | — | 3 | 10 |
| I3 Token de acceso ⇄ | Header, User SID, Groups, Default DACL, Restricted SIDs, Privileges, Integrity Level; winlogon crea el token, los procesos lo heredan; impersonation (RPC/ALPC). En WPD: lsass hace el login y da el token; el token es parte del proceso; el tiempo real requiere un token especial | W11 37; WPD 12, 13, 15, 18 | 7 págs (WPD 12,13,15,18; W11 37,41,46), m=8 | — | 5 | 15 |
| I4 Descriptor de seguridad, DACL/SACL, SRM ⇄ | Security descriptor: header, Owner SID, Group SID, DACL (lista **ordenada** de ACE Allow/Deny), SACL (auditoría/integridad). Ejemplo: Elvis Deny 111111, Cathy 110000, Ida 111111, Everyone 100000. El SRM recorre las ACE en orden y gana la primera que aplica; los permisos se revisan una vez, al abrir → handle + auditoría SACL. Funciones Win32: InitializeSecurityDescriptor → InitializeAcl + AddAccess(Allowed/Denied)Ace → SetSecurityDescriptorDacl → crear el objeto | W11 38–40; WPD 11 (ACL en el encabezado) | 5 págs (WPD 11; W11 37,38,39,40), m=22 | — | 6 | 25 |
| I5 Niveles de integridad, UAC, Credential Guard | System > High (admin elevado con UAC) > Medium (usuario estándar) > Low/Untrusted (sandbox del navegador, sin escritura). Credential Guard: lsass (protegido, VTL0) le delega a LsaIso (trustlet, VTL1), que aísla hashes y tickets Kerberos | W11 41 (+37, 46) | 6 págs (W11 17,35,37,38,41,46), m=12 *(aj.: W11 17 "integridad" de ReFS → 5)* | — | 4 | 15 |
| I6 Mitigaciones (memoria y CFI) | ~70 % de los bugs son de memoria. Pila/ROP: /GS, DEP, ASLR/KASLR; CFI hacia adelante: CFG, KCFG, XFG; hacia atrás: CET/KCET (pila sombra), PAC (ARM); InitAll, CIG, ACG (W^X), HVCI, PatchGuard/HyperGuard; lenguajes seguros (Rust, C#). Tabla: cuáles requieren VBS (KCFG, KCET, HVCI, HyperGuard) | W11 42, 45 | 3 págs (W11 35,42,45), m=35 | — | 4 | 25 |
| I7 Hotpatch | El parche (mylib_patch.dll) trae solo foo' y baz'; la HPAT de la base redirige foo y baz al parche; la HPAT del parche regresa bar a la original; foo' usa MyGlobal de la base mediante un apuntador. No requiere reiniciar | W11 43, 44 | 2 págs (W11 43,44), m=9 | — | 3 | 15 |
| I8 Capas de contención y Defender | Defender (hooks en el kernel: archivos y comportamiento) → AppContainers/sandbox del navegador (tokens restringidos + integridad Low) → MDAG/Windows Sandbox (Utility VM desechable) → trustlets IUM en VTL1 (frontera máxima) | W11 46 (+34, 41, 45) | 4 págs (W11 34,41,45,46), m=9 | — | 3 | 10 |

---

## Todas las preguntas sobre Windows, por subtema

### Directas (12)

| # | Archivo / ubicación | Pregunta (resumida) | Subtemas |
|---|---|---|---|
| 1 | PP-Win#1 (l. 126) | ¿El planificador escoge procesos o threads? ¿Para qué sirve la clase de prioridad del proceso? | C3, C2, B4 |
| 2 | PP-Win#2 (l. 136) | Una página limpia sale del working set: ¿a qué lista va? Si se vuelve a pedir, ¿fallo suave o duro? | D4, D3 |
| 3 | PP-Win#3 (l. 144) | ¿Qué dos cosas no abstrae el HAL y por qué? (dispositivos y MMU) | A5 (+E3, E8, D2 indirectos) |
| 4 | PP-Win#4 (l. 153) | ¿Por qué existen DPC y APC si los dos posponen trabajo? | A6 (+E5, A2 indirectos) |
| 5 | PP-Correo#1 (l. 162) | ¿En qué lenguaje está escrito Windows? | A8 (+A5) |
| 6 | PP-Correo#2 (l. 168) | ¿Cuántas líneas de código tiene Windows? | A8 |
| 7 | PP-Correo#3 (l. 176) | ¿Cuánto mide el quantum? | C1 (+C3) |
| 8 | PP-Correo#4 (l. 189) | ¿Cómo atrapan errores los 64 KB vacíos y cuáles atrapan? | D1, D2 |
| 9 | PW11#1 | Relaciona vista, read-ahead, write-behind y FlushFileBuffers con su descripción | E1, E2 |
| 10 | PW11#2 | ¿Qué es una instantánea de volumen? Da un ejemplo de uso | E4 |
| 11 | PW11#3 | ¿Qué es un run en NTFS? ¿Por qué no se usa para un dato residente? | F3, F2 |
| 12 | PW11#4 | Una situación para usar hibernación, standby y connected standby | G1 |

### Indirectas (no son de Windows, pero se pueden conectar)

| Archivo#n | Tema | Conexión con Windows |
|---|---|---|
| P#1, P#2, P#3 | VMware: trap-and-emulate, VMX/VMM/world switch, interrupciones | H1 (contraste con Hyper-V tipo 1, particiones e hypercalls) |
| P#4 | ESX: overcommit, ballooning, page sharing | H2, H5 (SLAT, RAM de la VM respaldada por VA, páginas compartidas) |
| PDK#1 | Contenedor vs VM | H6 (los silos comparten el kernel; contenedor aislado con Hyper-V) |
| PDK#2 | Imagen vs contenedor | H6 (base image + capas con wcifs) |
| PP-Raft#3, PP-Autoexamen#5, PDK#7 | TEE / computación confidencial | I1 (VTL1/trustlets como aislamiento por hardware) |
| PP-Linux "Pregunta 3" | Idempotencia del journal de ext3/ext4 | F4 (journaling de NTFS) |

Las demás preguntas (Raft/etcd, Kubernetes, BSS, buddy, árbol rojinegro del CFS) no tocan Windows.

---

## Resumen y ranking

- **9 temas, 48 subtemas**; 72 páginas en total (WPD 26 + W11 46).
- **Subtemas en las dos presentaciones (⇄): 22** → A2, A4, A5, A6, A7, B1, B3, C2, C3, D2, E1, E3, E5, E6, E7, F1, F4, G1, H1, I1, I3, I4 (H1 e I1 solo por la mención de hipervisor y secure kernel en WPD 10).
- **Preguntas directas sobre Windows: 12** (PP 8: 4 de la sección Windows + 4 por correo; PW11 4). Indirectas: 10.
- **Cobertura de las preguntas**: 8 de las 12 vienen de WPD (arquitectura, scheduling y memoria) y 4 de W11 (caché, shadow copies, NTFS y energía). Ninguna pregunta directa toca virtualización ni seguridad de Windows, aunque ocupan 23 de las 46 páginas de W11.

**Prioridad máxima (importancia ≥ 8)**: A5 HAL/Kernel/Executive (9), C3 Algoritmo del scheduler (9), D2 VADs/fallos de página (9), A6 DPC/APC (8), C2 Prioridades (8), D3 Working set (8), D4 Listas de marcos (8).
**Prioridad alta (6–7)**: A8, B1, B4, C1, D1, E1, E2, E3, E4, E5, E7, F2, F3, G1, H1, I1, I4.
**Prioridad media/baja (≤5)**: el resto.

**Tiempo total estimado**: 810 min ≈ 13.5 h (A 130 · B 65 · C 75 · D 85 · E 110 · F 65 · G 15 · H 125 · I 140). Solo los subtemas con importancia ≥ 6 (24 subtemas): 485 min ≈ 8 h.
