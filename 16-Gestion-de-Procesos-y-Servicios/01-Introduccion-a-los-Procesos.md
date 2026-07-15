# Introducción a los Procesos

## Qué es un Proceso

En términos simples, un **proceso** es una instancia de un programa en
ejecución. Cuando ejecutamos un programa, el sistema operativo (SO) lo carga en
memoria RAM (carga sus instrucciones, variables, datos de entrada, etc.) y
empieza a ejecutarlo. A cada proceso se le asigna un **_Process ID_ (PID)**
único (número entero positivo) y puede incluir recursos como memoria compartida,
temporizadores y procesos hijos.

> [!NOTE]
>
> En Linux, el PID máximo es dado por el pseudo-archivo
> `/proc/sys/kernel/pid_max`. `pid_max` ha sido históricamente establecido en
> 65,535 ($2^{16} - 1$), pero ahora puede ser configurado hasta 4,194,303
> ($2^{22} - 1$) en sistemas Linux de 64 bits.

## Qué es un Hilo (_Thread_)

Un **hilo (_thread_)** es la unidad mínima de ejecución de un proceso, es una
secuencia de instrucciones que el CPU Scheduler puede planificar y ejecutar de
forma independiente. Un proceso puede consistir de uno o más hilos
(subprocesos); al menos siempre tiene uno, denominado **hilo principal (_main
thread_)**. Los hilos de un mismo proceso comparten el mismo espacio de memoria
y recursos (e.g., descriptores de archivo, señales), pero cada uno mantiene su
propio contexto de ejecución (e.g., pila, registros, contador de programa).

## Sistemas Multitareas

Un SO ejecuta cientos de procesos "simultáneamente"; en efecto, nosotros mismos
ejecutamos múltiples programas al mismo tiempo. Sin embargo, los recursos de los
sistemas son limitados y los sistemas operativos deben asegurarse de
distribuirlos entre los diferentes procesos.

Desde sus principios, los sistemas operativos han sido desarrollados para ser
**multitarea**, creando la ilusión de ejecutar múltiples programas
"simultáneamente" al compartir los recursos del sistema (e.g., CPU, memoria RAM,
dispositivos de E/S) entre los procesos activos.

Uno de los componentes más importantes del kernel al momento de compartir
recursos es el **Planificador de CPU (_CPU Scheduler_)**. Los sistemas cuentan
con un número limitado de núcleos dentro de una CPU (algunos inclusive siendo
mononúcleo), por lo que es necesario compartir el tiempo de CPU entre los
procesos. El _CPU Scheduler_ determina qué proceso se ejecuta en un núcleo y
durante cuánto tiempo, permitiendo que los procesos se ejecuten intercaladamente
y creando así la ilusión de simultaneidad; a este modelo de ejecución
intercalada se le conoce como **concurrencia**.

> [!NOTE]
>
> La **concurrencia** y el **paralelismo** son términos que, aunque son
> diferentes, son comúnmente utilizados indistintamente.
>
> - **Concurrencia:** múltiples procesos progresan en solapamiento de tiempo,
>   pero no necesariamente al mismo instante. El _CPU Scheduler_ alterna entre
>   ellos rápidamente, creando la ilusión de simultaneidad. Posible en sistemas
>   mononúcleo y multinúcleo.
> - **Paralelismo:** dos o más procesos se ejecutan _literalmente al mismo
>   tiempo_, cada uno en un núcleo distinto. Solo es posible en sistemas
>   multinúcleo.
>
> En sistemas multinúcleo coexisten ambos: hay paralelismo real entre núcleos y
> concurrencia dentro de cada núcleo.

## Anatomía de un Proceso: PCB (_Process Control Block_)

En esencia, un **proceso** es más que un programa en ejecución. Un proceso se
define mediante un **PCB (_Process Control Block_)**, una estructura de datos
que contiene toda la información necesaria para gestionar el proceso,
incluyendo:

- Identificador único del proceso (PID)
- Estado actual (e.g., listo, ejecutando, en espera, finalizado)
- Contexto del procesador (registros, contador de programa, puntero de pila)
- Información de planificación (prioridad, tiempo de CPU consumido)
- Información de gestión de memoria (tabla de páginas, segmentos)
- Recursos asignados (archivos abiertos, dispositivos de E/S, sockets de red)
- Credenciales de seguridad (UID, GID, permisos)

> [!NOTE]
>
> El PCB varía según el sistema operativo. En Linux, la estructura equivalente
> es `task_struct`, definida en `<linux/sched.h>`, y es mantenida por el kernel
> para cada proceso e hilo del sistema.

Por lo tanto, un proceso representa no solo el ejecutable del programa, sino
todo el contexto y los recursos del sistema que requiere para su ejecución,
permitiendo al sistema operativo gestionar, aislar y planificar múltiples
procesos de manera concurrente.

## El Proceso init

Cuando un sistema arranca, el kernel inicia varios de sus componentes (CPU
Scheduler, Drivers de Dispositivos, System Call Interface, etc.). Después
ejecuta el programa **init** (proceso raíz del árbol de procesos) asignándole 1
como su PID (_Process ID_). Init se encarga de inicializar todos los daemons que
necesita el sistema para funcionar.

La primera implementación del programa init fue **SysVinit**, el cual ejecutaba
una serie de scripts de shell (ubicados en el directorio `/etc/init.d`) llamados
_init scripts_. Con el pasar del tiempo surgieron varias implementaciones de
init, pero ninguna llegó a sustituir realmente a SysVinit sino hasta la llegada
de **systemd**, convirtiéndose en el estándar de la industria. systemd trajo
muchas ventajas como la inicialización paralela de servicios, resolución
automática de dependencias entre servicios, activación por socket, entre otros.

> [!IMPORTANT]
>
> Si bien systemd solucionó muchos problemas y trajo muchas ventajas respecto a
> SysVinit, también trajo consigo mucha controversia, al por ejemplo,
> centralizar los logs bajo journalctl y al no adherirse al principio de Unix:
> "haz una cosa y hazla bien", ya que no se conformó con ser un buen init, sino
> que no ha parado de crecer, incluyendo componentes como:
>
> - `systemd-journald` para la recolección y almacenamiento centralizado de logs
> - `systemd-networkd` para la gestión de la red
> - `systemd-resolved` para la resolución DNS
> - `systemd-logind` para la gestión de sesiones de usuario
> - `systemd-timesyncd` para la sincronización de tiempo vía NTP
>
> Por mencionar unos cuantos.

## Tipos de Procesos

### Procesos en Primer Plano (_Foreground Processes_)

Los **procesos en primer plano** son aquellos procesos con los que el usuario
interactúa directamente. Estos procesos solicitan un _input_ y muestran un
_output_ directamente a través de una interfaz de usuario (CLI, GUI, TUI, etc.).
Cuando hablamos de comandos, decimos que un comando es un proceso en primer
plano si durante su ejecución bloquea la terminal hasta que haya finalizado.

### Procesos en Segundo Plano (_Background Processes_)

Los **procesos en segundo plano** son todos aquellos que no se ejecutan en
primer plano, es decir, aquellos en los que, durante su ejecución, el usuario no
interactúa directamente. Estos procesos permiten al sistema operativo ejecutar
múltiples procesos simultáneamente sin la necesidad de mostrarle una interfaz de
usuario mientras están siendo ejecutados. Para ejecutar un comando en segundo
plano, podemos añadir un `&` (ampersand) al final del comando.

### Daemons

Un **daemon** es un proceso que corre en segundo plano, desvinculado de
cualquier terminal de control, y generalmente es iniciado durante el arranque
del sistema. Su propósito es proveer servicios de forma continua sin interacción
directa con el usuario. Por convención, los daemons llevan una `d` al final de
su nombre (e.g., `sshd`, `httpd`, `crond`).

A nivel técnico, un proceso se convierte en daemon siguiendo una secuencia de
pasos:

1. Hacer el primer `fork()` y terminar el padre, de modo que el hijo continúe
   como proceso huérfano adoptado por `init`/`systemd`
2. Llamar a `setsid()` para crear una nueva sesión y desvincularse del terminal
   de control
3. Hacer un segundo `fork()` para garantizar que el proceso no pueda volver a
   adquirir un terminal de control
4. Redirigir `stdin`, `stdout` y `stderr` a `/dev/null`
5. Cambiar el directorio de trabajo a `/` para no bloquear ningún punto de
   montaje

> [!NOTE]
>
> Con `systemd`, el doble `fork()` tradicional es innecesario. Un proceso puede
> declararse con `Type=simple` o `Type=notify` y es `systemd` quien gestiona su
> ciclo de vida directamente.

### Servicios

Un **servicio** es una abstracción de nivel superior gestionada por un sistema
de init (e.g., `systemd`). Se define mediante una **unit file** (e.g.,
`/etc/systemd/system/nginx.service`) y expone un ciclo de vida controlable
mediante herramientas como `systemctl` (iniciar, detener, habilitar,
deshabilitar, etc.).

A diferencia de un daemon, un servicio no tiene por qué ser un proceso
persistente: puede ser una tarea de ejecución única (`Type=oneshot`) que realiza
una acción y termina (e.g., montar un sistema de archivos, aplicar reglas de
`iptables`).

La relación entre ambos conceptos es:

- Daemons $\subset$ Servicios (la mayoría de daemons se gestionan como
  servicios)
- Servicios $\not \subset$ Daemons (no todo servicio es un daemon)

### Procesos Zombie (_Zombie Processes_)

Un **proceso zombie** es un proceso que ha terminado su ejecución pero cuya
entrada en la tabla de procesos aún no ha sido eliminada, porque su proceso
padre no ha llamado a `wait()` para leer su código de salida. Aparecen en `ps`
con estado `Z`.

Los zombies no consumen CPU ni memoria significativa, pero sí ocupan una entrada
en la tabla de procesos. Si el padre nunca hace `wait()`, los zombies se
acumulan y pueden agotar los PIDs disponibles del sistema.

### Procesos Huérfanos (_Orphan Processes_)

Un **proceso huérfano** es un proceso cuyo padre ha terminado antes que él.
Cuando esto ocurre, el kernel lo re-parentea automáticamente a `init`/`systemd`
(PID 1), que periódicamente llama a `wait()` para limpiarlos. A diferencia de
los zombies, los procesos huérfanos no representan un problema para el sistema.

## Recursos Recomendados

- [CoreDumped ― Canal de YouTube sobre Temas de Ciencias Computacionales: Sistemas Operativos, Arquitectura de Computadoras, Algoritmos, etc.](https://www.youtube.com/@CoreDumped)
- [GeeksforGeeks ― Process in Operating System](https://www.geeksforgeeks.org/operating-systems/process-in-operating-system/)
- [GeeksforGeeks ― CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/)
- [GeeksforGeeks ― States of Processes in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/)
- [Systemd(1)](https://manned.org/man/systemd.1)
- [Daemon(7)](https://manned.org/man/daemon.7)
- [No systemd](https://nosystemd.org/)

## Referencias

- CoreDumped (12 de septiembre de 2024). _A PROGRAM is not a PROCESS_.
  <https://www.youtube.com/watch?v=7ge7u5VUSbE>

- CoreDumped (27 de marzo de 2025). _The Fancy Algorithms That Make Your
  Computer Feel Smoother_. <https://www.youtube.com/watch?v=O2tV9q6784k>

- CoreDumped (04 de marzo de 2026). _The Question Nobody Ever Explains: Where
  Does the Kernel End?_. <https://www.youtube.com/watch?v=ZmPIxfCggFw>

- La Chica de Sistemas (01 de junio de 2026). _systemd: La historia del init más
  polémico de Linux_. <https://www.youtube.com/watch?v=stI9mYBBxiA>

- Desai, N. (s.f.). _Understanding the Linux Processes — Basic_.
  <https://medium.com/@nakuldesai123/understanding-the-linux-processes-basic-e6900de2454b>

- NetDevGroup (s.f.). _Where Data Is Stored_. Linux Essentials.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/B9DumRk8nc/>

- Shotts, W. (2019). Processes. _The Linux Command Line_ (3rd ed., pp. 103-119).
  No Starch Press.

- Wikipedia (29 de junio de 2025). _Process identifier_.
  <https://en.wikipedia.org/wiki/Process_identifier>
