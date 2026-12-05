# Mapa de estudio: Virtualización (VMware) y Contenedores (Docker y Kubernetes)

**Fuentes de slides**
- `VMware.txt`: 36 páginas (PDF). Las páginas se separan con salto de página (`\f`). Las págs. 5, 9, 14, 25 y 31 son portadas de sección; 34 y 35 son bibliografía y la 36 está vacía.
- `Docker y Kubernetes.txt`: 38 slides (pptx). Las slides 3, 6, 19 y 22 son portadas o diagramas sin texto, y la 38 está vacía. Las slides 6 y 23 tienen diagramas de arquitectura (imagen).

**Archivos de preguntas** (abreviaturas que se usan en las tablas)
- **P** = `Preguntas.txt` (4 preguntas, todas de VMware).
- **PD** = `Preguntas_Docker_Kubernetes.txt` (7 preguntas: Docker, Kubernetes, Raft, TEE).
- **PP** = `Preguntas preentaciones.txt`. Lo pertinente es la primera parte: §1 Raft, §2 Raft–K8s, §3 TEE, §4 Extras (4a reconciliación, 4b nombres actuales/ReplicaSet, 4c liveness vs readiness, 4d Deployment vs StatefulSet) y el "Autoexamen rápido" (**A1–A6**). Las preguntas de Linux (Pregunta 1–4) y de Windows (1–4 y las del correo) **no** son de este tema.
- **W11** = `PreguntasWindows11.txt`: **0 preguntas del tema**. Su "shadow copy" es de NTFS/VSS y no tiene relación con las *shadow page tables*.

**Método de conteo**
- *Menciones en slides*: número de páginas o slides cuyo texto (con los espacios normalizados) coincide con la regex de palabras clave del subtema. Script: `scratchpad/scripts/count.py` y `pats.tsv`. Se quitaron a mano los falsos positivos (por ejemplo, "driver" como balloon driver, "servidor" en VMware o "direcciones estables" en K8s).
- Se usó regex por página en lugar de `grep -c` por línea porque el texto del pptx parte las palabras en varias líneas. Por ejemplo, "E / tcd" hace que `grep -c etcd` sobre el txt de Docker dé 0.
- *Importancia*: pesan más las preguntas (≈ +1.5 por pregunta directa, +0.5 si toca el subtema de forma parcial) que la repetición en slides (≈ +0.5 por cada 2–3 páginas), con un ajuste por "explicabilidad del mecanismo".
- *Tiempo*: para un alumno que ya vio el material y debe poder **explicar el mecanismo** en una respuesta abierta.

### Conteos crudos de `grep -ci` (líneas por archivo) para respaldar

| Término | VMware | Docker/K8s | PP | P | W11 | PD |
|---|---|---|---|---|---|---|
| hipervisor | 6 | 1 | 1 | 0 | 0 | 0 |
| VMM | 18 | 0 | 0 | 5 | 0 | 0 |
| x86 | 15 | 0 | 1* | 1 | 0 | 0 |
| POPF | 1 | 0 | 0 | 1 | 0 | 0 |
| traducción binaria | 5 | 0 | 0 | 1 | 0 | 0 |
| world switch | 2 | 0 | 0 | 2 | 0 | 0 |
| VMX | 4 | 0 | 0 | 1 | 0 | 0 |
| shadow | 1 | 0 | 0 | 0 | 1* | 0 |
| ESX | 16 | 0 | 0 | 1 | 0 | 0 |
| ballo(oning) | 6 | 0 | 0 | 1 | 0 | 0 |
| overcommit | 3 | 0 | 0 | 1 | 0 | 0 |
| page sharing | 2 | 0 | 0 | 1 | 0 | 0 |
| contenedor | 0 | 31 | 2 | 0 | 0 | 6 |
| namespace | 0 | 4 | 0 | 0 | 0 | 2 |
| imagen | 0 | 5 | 0 | 0 | 0 | 4 |
| Pod | 0 | 12 | 4 | 0 | 0 | 4 |
| etcd | 0 (texto partido) | 0 | 10 | 0 | 0 | 5 |
| Raft | 0 | 0 | 8 | 0 | 0 | 8 |
| TEE | 0 | 1 | 9 | 0 | 0 | 5 |
| readiness / liveness | 0 | 1 / 1 | 1 / 1 | 0 | 0 | 1 / 0 |
| StatefulSet / Deployment / CronJob | 0 | 1 / 2 / 1 | 2 / 2 / 0 | 0 | 0 | 1 / 1 / 1 |
| Secret | 0 | 2 | 3 | 0 | 0 | 1 |

\* Falsos positivos: el "x86" de PP está en la respuesta sobre el ensamblador de Windows, y el "shadow" de W11 es *shadow copy*.

---

## Jerarquía de temas

### Tema 1. Virtualización y VMware (`VMware.txt`, págs. 1–33)
1. **Antecedentes** (págs. 2–4, 15): mainframes IBM/370 (1960–70), declive en los 80–90, máquinas escalables multiprocesador, Disco (Stanford 1997, FLASH, CC-NUMA), fundación de VMware (1998), Workstation (1999), ESX (2001).
2. **Definiciones** (págs. 5–8): máquina virtual (guest OS, ilusión de una máquina dedicada). Hipervisor/VMM con sus tres garantías: compatibilidad, rendimiento y aislamiento. Tipo 1 (nativo, ESX) frente a Tipo 2 (hosted, Workstation).
3. **Virtualización de x86** (págs. 9–13): por qué x86 (mercado); 4 desafíos; rings 0–3; trap-and-emulate; instrucciones sensibles no privilegiadas (POPF); alternativas (trap-and-emulate, emulación completa, paravirtualización, traducción binaria dinámica).
4. **Arquitectura de VMware Workstation** (págs. 14–23): de Disco a VMware (de MIPS a x86, de ahí la DBT); componentes VMX, VMware driver y VMM; world switch frente a context switch; ejecución directa y DBT; algoritmo de decisión del VMM; protección del VMM (segmentación, 4 MB superiores, ring 1); memoria (3 espacios de direcciones, shadow page tables); dispositivos virtuales (multiplexación, emulación front-end/back-end).
5. **VMware ESX Server y administración de memoria** (págs. 24–30): consolidación de servidores; arquitectura ESX (Tipo 1, VMM + VMkernel); memory overcommitment (ejemplo 16 GB / 4×6 GB); ballooning; hypervisor swapping; content-based page sharing (hash, COW, ≈60 %); shares, working set (muestreo) e idle memory tax.
6. **Resultados y conclusiones** (págs. 31–33).

### Tema 2. Docker (`Docker y Kubernetes.txt`, slides 1–16)
1. **Motivación: límites de las VMs** (s2): kernels, FS y cachés duplicados; redundancia de memoria; complejidad innecesaria.
2. **Contenedores** (s3–4): empaquetan código, datos y configuración; portabilidad.
3. **Funcionamiento básico** (s5): Dockerfile, `docker build` (imagen) y `docker run` (contenedor aislado); ejemplo con FROM, RUN y CMD.
4. **Arquitectura** (s6–10): namespaces (vista parcial del FS y traducción de peticiones); cliente-servidor (CLI → API → `dockerd`); imágenes por capas incrementales con hash; instancia de contenedor (`containerd` configura namespaces).
5. **Docker en Linux frente a macOS/Windows** (s11–13): comparte el kernel de Linux; en otros SO usa una VM en segundo plano (LinuxKit, HyperKit, WSL2).
6. **Networking y almacenamiento** (s14–15): vpnkit/SLIRP; bind mounts; virtio-fs/FUSE.
7. **Evolución y desafíos** (s16): CPU Intel/ARM (QEMU, Rosetta, multiarch); seguridad (socket forwarding, **TEEs**); GPU/IA (drivers del kernel frente a librerías).

### Tema 3. Kubernetes (`Docker y Kubernetes.txt`, slides 17–37)
1. **Escalabilidad y orquestación** (s17–21): definición de orquestación; Kubernetes (despliegue automatizado, escalado horizontal, self-healing, recursos); Docker frente a K8s.
2. **Arquitectura** (s22–26): control plane (API server, etcd, scheduler, controller manager); worker nodes (kubelet, kube-proxy, container runtime); adicionales (registry, Service, ConfigMaps, Secrets).
3. **Pods** (s27).
4. **Características** (s28–32): escalabilidad (auto/manual scaling, replication controller); disponibilidad (health checks, self-healing, load balancing); adaptive deployment (rollout/rollback) y extras; workloads (Deployment, StatefulSet, CronJob, DaemonSet).
5. **Mejores prácticas** (s33–35): seguridad (no root, FS de solo lectura, un proceso por contenedor); ConfigMaps/Secrets; ClusterIP; Helm, 12-factor; liveness/readiness probes; sintaxis declarativa.
6. **Patrones** (s36–37): Sidecar, Ambassador, Adapter.
7. **Extra que solo aparece en las preguntas**: Raft/etcd (consenso, quórum, CAP) y TEE / Confidential Containers.

### Solapamientos entre presentaciones (cuentan como repetición)
| Concepto | VMware | Docker/K8s | Comentario |
|---|---|---|---|
| Máquina virtual / hipervisor | págs. 6–8, 16–28 | s2, s12, s13 | Docker abre criticando las VMs. HyperKit es un VMM y WSL2 es una VM, porque en macOS/Windows Docker **sí** usa virtualización. |
| Aislamiento | pág. 7 (garantía del VMM) | s5, s7, s10, s11, s21 (namespaces) | Aislamiento por hardware virtual frente a aislamiento a nivel de SO. |
| Kernel compartido frente a kernel propio | págs. 6, 16 (guest OS completo) | s2, s11, s12 | Es la clave de PD#1. |
| Redundancia de memoria | págs. 27–29 (overcommit, page sharing) | s2 ("buen manejo de memoria para reducir la redundancia") | Docker evita el problema que ESX resuelve con page sharing. |
| Hash para identificar contenido | pág. 29 (hash de páginas) | s9 (hash de imagen) | Uso parecido: verificar la identidad del contenido. |
| Uso de extensiones de virtualización del CPU | págs. 10–13, 32 (x86 sin soporte HW) | s13 (HyperKit usa las capacidades de virtualización del CPU) | Contraste histórico: VMware tuvo que usar DBT porque ese soporte no existía. |
| Escalabilidad / consolidación | págs. 3, 24, 26 | s17–21, s29 | Consolidación de servidores (ESX) frente a orquestación de clusters (K8s). |

---

## Tabla Tema 1: Virtualización / VMware

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 1.1 Antecedentes: mainframes, máquinas escalables, Disco | IBM/370; multiprocesadores; Disco = VMM sobre CC-NUMA (FLASH); de MIPS a x86 | VMware 2–4, 15 | 4 págs. (regex: 6, incluye la bibliografía) | — (0) | 2 | 10 |
| 1.2 Máquina virtual e hipervisor (VMM) | Guest OS; ilusión de máquina dedicada; compatibilidad, rendimiento y aislamiento | VMware 6–7 (+ uso transversal) | 16 págs. VMware + 3 Docker (s2, 12, 13) | PD#1 (parcial: VM frente a contenedor) | 5 | 15 |
| 1.3 Hipervisores Tipo 1 y Tipo 2 | Nativo sobre HW (ESX) frente a hosted sobre SO anfitrión (Workstation) | VMware 8, 16–17, 24, 26, 32 | 7 págs. | — (indirecta en P#2 por la arquitectura hosted y en P#4 por ESX) | 5 | 10 |
| 1.4 Desafíos de x86 y trap-and-emulate | Por qué x86; 4 desafíos; rings 0–3; trap-and-emulate; instrucciones sensibles no privilegiadas; POPF/IF sin excepción | VMware 10–12 | 4 págs. núcleo (regex: 12) | **P#1** (las 4 viñetas de la rúbrica) | 9 | 35 |
| 1.5 Alternativas para virtualizar x86 | Trap-and-emulate, emulación completa, paravirtualización y DBT (ventaja/desventaja de cada una) | VMware 13, 15 | 5 págs. | P#1 (parcial: la DBT como solución) | 6 | 15 |
| 1.6 Arquitectura hosted: VMX, VMware driver, VMM | VMX en espacio de usuario (UI, emulación de dispositivos); driver en el kernel del host (transferencia de control, bloqueo de páginas); VMM en contexto privilegiado propio (CPU, memoria, traps, DBT) | VMware 16–17, 32 | 3 págs. (regex: 5) | **P#2**, **P#3** | 8 | 25 |
| 1.7 World switch frente a context switch | Cambia entre los mundos host y VMM; cambia espacios de direcciones del sistema y manejadores de interrupción; recorrido de una interrupción física (VMM → world switch → driver → handler del host); por qué no va al guest | VMware 18 | 1 pág. | **P#2**, **P#3** | 8 | 25 |
| 1.8 Ejecución directa, DBT y algoritmo de decisión | DBT: analiza bloques, transforma, cachea traducciones. Ejecución directa cuando es segura. DBT obligatoria con ring 0 virtual, privilegios de I/O/IF o modo real. La decisión es dinámica. | VMware 19–20 (13, 15, 32) | 6 págs. | P#1 | 8 | 25 |
| 1.9 Protección del VMM | Segmentación; 4 MB superiores reservados; código traducido en ring 1 | VMware 21 | 1 pág. (regex: 3) | — (0) | 3 | 10 |
| 1.10 Virtualización de memoria | 3 espacios (virtual del guest, "física" del guest, de máquina); shadow page tables; la MMU real hace los accesos | VMware 22 | 1 pág. | — (0; P#2 solo dice "virtualiza ... la memoria") | 5 | 20 |
| 1.11 Dispositivos virtuales | Multiplexación (CPU, memoria) frente a emulación; front-end/back-end; disco virtual = archivo del host; diversidad de periféricos | VMware 11, 23 (16) | 3 págs. (regex: 5) | P#2 (VMX emula dispositivos), P#3 (interrupción de dispositivo) (ambas parciales) | 4 | 15 |
| 1.12 De Workstation a ESX: consolidación y arquitectura | Un servidor por app desperdicia recursos; ESX Tipo 1; VMM + VMkernel; objetivos (consolidar, garantías, ajuste dinámico) | VMware 24–26, 32 | 4 págs. (regex: 11) | P#4 (contexto) | 5 | 15 |
| 1.13 Memory overcommitment e hypervisor swapping | Suma configurada > RAM (24 GB sobre 16 GB); no todo se usa a la vez; el swap del hipervisor es el último recurso (costoso, no conoce el valor de las páginas) | VMware 27–28 | 2–3 págs. | **P#4** | 8 | 20 |
| 1.14 Ballooning | Balloon driver en el guest; el guest libera memoria con sus propias políticas; ESX recupera los marcos; desinflado; limitación: si no basta, swap | VMware 27–28 | 2 págs. | **P#4** | 9 | 25 |
| 1.15 Content-based page sharing | Hash → tabla global → comparación completa → página compartida + copy-on-write; ≈60 % recuperado | VMware 27, 29 | 2 págs. (+ hash en Docker s9) | **P#4** | 8 | 20 |
| 1.16 Shares, working set e idle memory tax | Prioridad proporcional; working set por muestreo; las páginas inactivas "cuestan" más; ejemplo VM A/B | VMware 30, 32 | 2 págs. | P#4 (parcial: "en qué circunstancias") | 5 | 15 |
| 1.17 Conclusiones | Workstation: x86 sin soporte HW, DE + DBT, hosted. ESX: memoria y prioridades. | VMware 32–33 | 2 págs. | — | 2 | 5 |

**Subtotal Tema 1: 17 subtemas, 305 min (≈5.1 h).**

## Tabla Tema 2: Docker

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 2.1 Motivación: VM frente a contenedor (solapamiento) | VMs = kernels, FS y cachés duplicados; el contenedor comparte el kernel del host; arranque más rápido y menos recursos | Docker s2, s11–12 (+ VMware 6–8) | 4 slides Docker (regex "VM/kernel": 7) + todo VMware | **PD#1** | 8 | 20 |
| 2.2 Contenedores y portabilidad | Empaquetar código, datos y configuración; evitar conflictos de dependencias | Docker s4 (s21) | 21 slides con "contenedor" (31 líneas) | PD#1, PD#2 (parciales) | 6 | 10 |
| 2.3 Funcionamiento básico: Dockerfile, build y run | Dockerfile parecido a un shell script; build → imagen; run → contenedor aislado; FROM/RUN/CMD | Docker s5, 9–10 | 3 slides | PD#2 | 6 | 15 |
| 2.4 Arquitectura cliente-servidor | CLI → API → demonio `dockerd` (recursos, ensambla imágenes, instancia contenedores); `containerd` | Docker s6, 8, 10 | 2–3 slides | — (0) | 4 | 10 |
| 2.5 Namespaces y aislamiento | Cada proceso ve solo su parte del FS; las peticiones se traducen al FS completo; descriptor de archivo convencional; `containerd` configura los namespaces; mecanismos del kernel de Linux | Docker s7, 10, 11 (s5, s21) | 5 slides | **PD#1** | 8 | 25 |
| 2.6 Imágenes por capas y contenedor como instancia | Capas incrementales por comando; la primera capa es una distro mínima; hash como llave de verificación; imagen = plantilla, contenedor = instancia en ejecución | Docker s9–10 | 3 slides (regex "imagen": 8) | **PD#2** | 7 | 20 |
| 2.7 Docker en macOS/Windows | Kernels distintos, así que usa una VM en segundo plano: LinuxKit (distro), HyperKit (VMM con extensiones del CPU), WSL2 | Docker s12–13 | 2 slides | — (0) | 4 | 15 |
| 2.8 Networking y almacenamiento | vpnkit/SLIRP (red de Linux → sockets nativos; firewalls/VPN); bind mounts; virtio-fs vía FUSE | Docker s14–15 | 2 slides | — (0) | 3 | 10 |
| 2.9 Evolución y desafíos: CPU y GPU | Intel/ARM: QEMU, Rosetta, imágenes multiarch; GPU: drivers del kernel frente a librerías del contenedor | Docker s16 | 1 slide | — (0) | 2 | 5 |
| 2.10 Seguridad: TEE / Confidential Computing | Socket forwarding y TEEs (slide). En las preguntas: aislamiento por HW, datos en uso, atestación, SGX/TDX/SEV-SNP/TrustZone, CoCo/Kata, Secrets en base64 | Docker s16 (1 mención) | 1 slide | **PD#7**, **PP§3**, **PP-A5** | 7 | 20 |

**Subtotal Tema 2: 10 subtemas, 150 min (2.5 h).**

## Tabla Tema 3: Kubernetes

| Subtema | Conceptos clave | Fuente/Págs | Menciones en slides | Preguntas (archivo#n) | Importancia (1-10) | Tiempo (min) |
|---|---|---|---|---|---|---|
| 3.1 Escalabilidad, orquestación y qué es K8s | Orquestación = automatizar despliegue, coordinación y ciclo de vida; funciones de K8s; Docker (empaquetar/ejecutar) frente a K8s (coordinar a escala, estado deseado) | Docker s17–21 | 5 slides (regex: 9) | PD#3 (autoescalado), PP§4a (self-healing) (parciales) | 5 | 15 |
| 3.2 Control plane (API server, etcd, scheduler, controller manager) | API server = única puerta (el único que habla con etcd); etcd = estado del cluster; scheduler elige el nodo; controller manager hace el bucle de reconciliación (estado real contra deseado) | Docker s23–24 | 2 slides | **PP§2**, **PP§4a**, **PP-A1**, **PP-A4**, **PD#6** | 9 | 25 |
| 3.3 Worker nodes | Nodo; kubelet; kube-proxy; container runtime | Docker s23, 25 | 2 slides | PP§2 (los kubelets pasan por el API server) | 5 | 10 |
| 3.4 Objetos adicionales: Registry, Service, ConfigMaps, Secrets | Service = acceso estable a un conjunto de Pods (y no manda tráfico a Pods no listos); ConfigMaps (no confidencial) frente a Secrets (sensible, solo base64); ClusterIP | Docker s26, 34 | 2 slides | PD#3 (Service), **PP§3**, **PP-A6** | 6 | 15 |
| 3.5 Pods | Unidad mínima desplegable; 1 o más contenedores; comparten red y almacenamiento; IP propia que cambia si el Pod se reemplaza | Docker s27 | 1 slide núcleo (la palabra "Pod" aparece en 10) | PD#3, PP§4d (parciales) | 6 | 15 |
| 3.6 Escalabilidad: auto/manual scaling, Replication controller | Autoescalado de instancias; RC mantiene N Pods (hoy ReplicaSet, gestionado por Deployment) | Docker s20, 29 | 2 slides | **PD#3**, **PP§4b** | 6 | 15 |
| 3.7 Disponibilidad: health checks, self-healing, load balancing | Self-healing (reiniciar/reemplazar); liveness (reinicia) frente a readiness (deja de mandar tráfico) | Docker s20, 30, 35 | 3 slides (regex: 5) | **PD#3**, **PP§4a**, **PP§4c** | 8 | 20 |
| 3.8 Adaptive deployment y funciones adicionales | Rollout/rollback automatizados; DNS, monitoreo, registros, almacenamiento | Docker s28, 31 | 2 slides | — (0) | 3 | 10 |
| 3.9 Workloads: Deployment, StatefulSet, CronJob, DaemonSet | Sin estado con réplicas intercambiables; con estado (identidad y almacenamiento fijos); tareas programadas; un Pod por nodo | Docker s28, 32 | 2 slides | **PD#4**, **PP§4d**, PP§4b | 8 | 15 |
| 3.10 Mejores prácticas | No root; FS de solo lectura; un proceso por contenedor; terminar bien ante errores; ConfigMaps/Secrets aparte; ClusterIP; Helm; 12-factor; probes; sintaxis declarativa | Docker s33–35 | 3 slides | PP§4a (declarativa), PP§4c y PD#3 (probes) (parciales) | 6 | 15 |
| 3.11 Patrones Sidecar, Ambassador, Adapter | Sidecar complementa; Ambassador intermedia hacia recursos externos; Adapter estandariza la interfaz | Docker s36–37 | 2 slides | — (0) | 3 | 10 |
| 3.12 Raft y etcd (solo en preguntas) | Consenso; roles leader/follower/candidate; heartbeats y timeouts aleatorios; log replicado; quórum ⌊n/2⌋+1; 3→1 fallo, 5→2, 4 no conviene; sin quórum no hay escrituras; etcd es CP en CAP | No está en los slides (solo etcd en s24) | 0 slides (etcd: 1) | **PP§1**, **PP§2**, **PP-A1**, **PP-A2**, **PP-A3**, **PP-A4**, **PD#5**, **PD#6** | 9 | 30 |

**Subtotal Tema 3: 12 subtemas, 195 min (3.25 h).**

---

## Listado completo de preguntas del tema, mapeadas a subtemas

### `Preguntas.txt` (P): 4 de 4 son del tema
| # | Pregunta (resumen) | Subtemas |
|---|---|---|
| P#1 | ¿Por qué trap-and-emulate no bastaba para x86? (instrucciones privilegiadas frente a sensibles; POPF/IF; falta de excepción; la DBT como solución) | 1.4, 1.5, 1.8 |
| P#2 | Relacionar VMX, VMware Driver, VMM y World Switch con sus descripciones | 1.6, 1.7 (1.11 parcial) |
| P#3 | Recorrido de una interrupción física del host mientras corre una VM (contexto, VMM, world switch, driver, handler, por qué no va al guest) | 1.7, 1.6 (1.11 parcial) |
| P#4 | 16 GB de RAM con 4 VMs de 6 GB: overcommitment, ballooning, page sharing, hypervisor swapping (cuándo usar cada uno, ventajas y costos) | 1.13, 1.14, 1.15, 1.12 (1.16 parcial) |

### `Preguntas_Docker_Kubernetes.txt` (PD): 7 de 7 son del tema
| # | Pregunta (resumen) | Subtemas |
|---|---|---|
| PD#1 | Contenedor frente a VM; kernel de Linux y namespaces | 2.1, 2.5, 1.2 (2.2 parcial) |
| PD#2 | Imagen frente a contenedor | 2.6, 2.3 (2.2 parcial) |
| PD#3 | Pico de tráfico: autoescalado frente a readiness probe (y Service) | 3.6, 3.7, 3.4, 3.10 (3.1, 3.5 parciales) |
| PD#4 | Web con réplicas, BD con identidad y reportes periódicos: Deployment, StatefulSet, CronJob | 3.9 |
| PD#5 | ¿Qué es Raft? (roles, elección, replicación, quórum) | 3.12 |
| PD#6 | Raft dentro de Kubernetes (etcd, kube-apiserver, pérdida de quórum) | 3.12, 3.2 |
| PD#7 | ¿Qué es un TEE y qué protege? (datos en uso, atestación, CoCo/Kata) | 2.10 |

### `Preguntas preentaciones.txt` (PP): 13 ítems del tema (el resto es Linux o Windows)
| # | Pregunta (resumen) | Subtemas |
|---|---|---|
| PP§1 | ¿Qué es Raft? | 3.12 |
| PP§2 | ¿Qué tiene que ver Raft con Kubernetes? (etcd, réplicas 3/5, pérdida de quórum, CP; solo el apiserver habla con etcd) | 3.12, 3.2, 3.3 |
| PP§3 | ¿Qué es TEE? (+ CoCo, multi-cloud, edge, Secrets en base64) | 2.10, 3.4 |
| PP§4a | Bucle de reconciliación (estado deseado frente a real; explica el self-healing y lo declarativo) | 3.2, 3.7, 3.10 (3.1 parcial) |
| PP§4b | Nombres actuales: Control Plane/Worker; ReplicationController → ReplicaSet (Deployment) | 3.6, 3.9 |
| PP§4c | Liveness frente a readiness | 3.7, 3.10 |
| PP§4d | Deployment frente a StatefulSet | 3.9 (3.5 parcial) |
| PP-A1 | ¿Qué algoritmo usa etcd y para qué? | 3.12, 3.2 |
| PP-A2 | Con 5 nodos de etcd, ¿cuántos pueden fallar? | 3.12 |
| PP-A3 | ¿Por qué no usar 4 nodos? | 3.12 |
| PP-A4 | ¿Qué pasa si etcd pierde el quórum? | 3.12, 3.2 |
| PP-A5 | ¿Qué protege un TEE que el cifrado normal no? | 2.10 |
| PP-A6 | ¿Los Secrets están cifrados por defecto? | 3.4 |

Sin relación con el tema: PP "Pregunta 1–4" (Linux: BSS, buddy, journal, CFS/árbol RB), PP Windows 1–4 y las preguntas del correo. La pregunta Windows 2 menciona *working set*, pero es del gestor de memoria de Windows, no de ESX. `PreguntasWindows11.txt` no tiene ninguna pregunta del tema (0 de 4).

---

## Resumen y prioridades

| Tema | Subtemas | Preguntas directas del tema | Tiempo |
|---|---|---|---|
| Virtualización / VMware | 17 | 4 (P#1–4) | 305 min |
| Docker | 10 | 2 (PD#1–2) + 3 de TEE (PD#7, PP§3, PP-A5) | 150 min |
| Kubernetes (incluye Raft) | 12 | 15 (PD#3–6, PP§1, §2, §4a–d, A1–A4, A6) | 195 min |
| **Total** | **39** | **24 ítems de pregunta** (P 4 + PD 7 + PP 13; W11 0) | **650 min ≈ 10.8 h** |

**Importancia ≥ 8 (estudiar primero, ≈ 310 min):** 1.4 trap-and-emulate/POPF (9), 1.14 ballooning (9), 3.2 control plane/etcd (9), 3.12 Raft (9), 1.6 VMX/driver/VMM (8), 1.7 world switch (8), 1.8 ejecución directa + DBT (8), 1.13 overcommit/swapping (8), 1.15 page sharing (8), 2.1 VM frente a contenedor (8), 2.5 namespaces (8), 3.7 disponibilidad/probes (8), 3.9 workloads (8).

**Observaciones**
- Raft (3.12) es el subtema con más referencias en las preguntas (8) y **no aparece en los slides**: hay que estudiarlo con las propias notas de PP/PD. TEE tiene un caso parecido: 1 mención en los slides y 3 preguntas.
- En VMware, las 4 preguntas piden *explicar el mecanismo* y siguen casi al pie de la letra las págs. 12, 16–18 y 27–29.
- El solapamiento VM/contenedor (2.1) es el puente entre las dos presentaciones y la base de PD#1.
