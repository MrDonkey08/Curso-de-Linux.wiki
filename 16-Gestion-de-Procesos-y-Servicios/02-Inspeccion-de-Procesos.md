# Inspección de Procesos

## La Tabla de Procesos

La **tabla de procesos** es un registro que resume los procesos que se están
ejecutando actualmente en un sistema. Permite al administrador dar seguimiento a
todos los procesos ejecutados por diferentes usuarios. Algunos de los detalles
que se muestran en la tabla de procesos incluyen el PID, el PPID (identificador
del proceso padre), el usuario propietario del proceso, la prioridad y el
_niceness_, el estado del proceso, el tamaño del programa en memoria, la
terminal asociada y el tiempo de CPU consumido.

## Visualización de Procesos

### Visualizando el Árbol de Procesos con `pstree`

El comando `pstree` nos permite visualizar el árbol de procesos de nuestro
sistema, permitiéndonos ver cómo se relacionan los procesos entre sí, es decir,
ver cuáles procesos cuelgan de cuáles.

```console
donkey@debian:$ pstree
systemd─┬─agetty
        ├─cron
        ├─dbus-daemon
        ├─dhcpcd─┬─dhcpcd───4*[dhcpcd]
        │        └─2*[dhcpcd]
        ├─sshd───sshd-session───sshd-session───bash───pstree
        ├─systemd───(sd-pam)
        ├─systemd-journal
        ├─systemd-logind
        ├─systemd-timesyn───{systemd-timesyn}
        └─systemd-udevd
```

Como podemos observar, el proceso raíz es el **init**, en este caso **systemd**,
y todos los demás procesos son sus procesos hijos, directa o indirectamente.
`pstree` utiliza además cierta notación especial para condensar la salida:

- `n*[proceso]`: indica que existen `n` procesos idénticos con el mismo padre
  (e.g., `4*[dhcpcd]` significa cuatro procesos `dhcpcd` hijos del mismo padre).
- `{proceso}`: indica un hilo (_thread_) perteneciente a un proceso multihilo
  (e.g., `{systemd-timesyn}` es un hilo del proceso `systemd-timesyn`).

### Opciones y Argumentos de `pstree`

Para ver un árbol de procesos con solamente aquellos procesos que le pertenecen
a un usuario podemos especificar el nombre del usuario. Por ejemplo:

```console
donkey@debian:$ pstree donkey
sshd-session───bash───pstree

systemd───(sd-pam)
```

Para ver las opciones y argumentos de cada uno de los comandos ejecutados
podemos agregar la opción `-a`:

```console
donkey@debian:$ pstree -a
systemd
  ├─agetty -o -- \\u --noreset --noclear - linux
  ├─cron -f
  ├─dbus-daemon --system --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
  ├─dhcpcd
  │   ├─dhcpcd
  │   │   ├─dhcpcd
  │   │   ├─dhcpcd
  │   │   ├─dhcpcd
  │   │   └─dhcpcd
  │   ├─dhcpcd
  │   └─dhcpcd
  ├─sshd
  │   └─sshd-session
  │       └─sshd-session
  │           └─bash --login --posix
  │               └─pstree -a
  ├─systemd --user
  │   └─(sd-pam)
  ├─systemd-journal
  ├─systemd-logind
  ├─systemd-timesyn
  │   └─{systemd-timesyn}
  └─systemd-udevd
```

Para visualizar el `pid` asociado a cada proceso, podemos agregar la opción `-p`
o `--show-pids` respectivamente:

```console
donkey@debian:$ pstree -p
systemd(1)─┬─agetty(719)
           ├─cron(622)
           ├─dbus-daemon(623)
           ├─dhcpcd(638)─┬─dhcpcd(640)─┬─dhcpcd(791)
           │             │             ├─dhcpcd(793)
           │             │             ├─dhcpcd(799)
           │             │             └─dhcpcd(816)
           │             ├─dhcpcd(641)
           │             └─dhcpcd(642)
           ├─sshd(725)───sshd-session(822)───sshd-session(844)───bash(845)───pstree(1530)
           ├─systemd(828)───(sd-pam)(831)
           ├─systemd-journal(263)
           ├─systemd-logind(1303)
           ├─systemd-timesyn(310)───{systemd-timesyn}(317)
           └─systemd-udevd(1495)
```

Para visualizar solo el árbol de un proceso en específico, podemos pasarle su
`PID` como argumento:

```console
donkey@debian:$ pstree 638
dhcpcd─┬─dhcpcd───4*[dhcpcd]
       └─2*[dhcpcd]
```

### Visualizando Procesos con `ps`

Una de las herramientas más utilizadas para visualizar procesos es `ps`. `ps`
reporta un _snapshot_ de los procesos, es decir, muestra información acerca de
una selección de procesos activos. Cuenta con una gran cantidad de opciones. Por
defecto, `ps` solo muestra información sobre los procesos que pertenecen al
usuario actual y que están asociados a la terminal actual.

```console
donkey@debian:$ ps
    PID TTY          TIME CMD
    845 pts/0    00:00:00 bash
    971 pts/0    00:00:00 ps
```

Como podemos observar tenemos dos procesos: `845` y `971` que corresponden a los
comandos `bash` (la sesión de shell abierta en la terminal) y el propio comando
`ps` respectivamente. También nos muestra que ambos procesos están siendo
controlados por la `TTY` `pts/0`. Por último nos muestra que el `TIME` consumido
de cada proceso es `00:00:00`.

### Campos Mostrados por `ps`

| Campo   | Descripción                                                                                                                                                                                                                    | Mostrado en    |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------- |
| USER    | Usuario propietario del proceso.                                                                                                                                                                                               | `ps u`         |
| PID     | Identificador único del proceso.                                                                                                                                                                                               | `ps`, `ps u`   |
| %CPU    | Porcentaje del tiempo de CPU utilizado por el proceso.                                                                                                                                                                         | `ps u`         |
| %MEM    | Porcentaje de la memoria física (RAM) que el proceso está utilizando.                                                                                                                                                          | `ps u`         |
| VSZ     | _Virtual size_: Tamaño de la memoria virtual utilizada por el proceso, en kilobytes (incluye memoria no residente, como bibliotecas compartidas).                                                                              | `ps u`         |
| RSS     | _Resident set size_: Cantidad de memoria física (RAM) que el proceso está usando, en kilobytes.                                                                                                                                | `ps u`, `ps l` |
| TTY     | Terminal controladora (_controlling terminal_). Dispositivo de terminal asociado con el proceso.                                                                                                                               | `ps u`         |
| STAT    | Estado actual del proceso. Véase la tabla de estados descrita anteriormente.                                                                                                                                                   | `ps u`, `ps l` |
| START   | Hora en la que el proceso inició. Se muestra una fecha en vez de la hora para procesos iniciados hace más de 24 horas.                                                                                                         | `ps u`         |
| TIME    | Tiempo total de CPU consumido por el proceso desde que inició en formato `HH:MM:SS`.                                                                                                                                           | `ps`, `ps u`   |
| COMMAND | Comando ejecutado junto con sus argumentos y ruta completa.                                                                                                                                                                    | `ps u`         |
| PRI     | Prioridad del _kernel scheduling_ (planificación del kernel) del proceso, computada dinámicamente por el kernel. Entre menor sea el valor, mayor será la prioridad.                                                            | `ps l`         |
| NI      | Valor _nice_ del proceso, un entero entre -20 (prioridad más alta) y 19 (prioridad más baja). Un `NI` más bajo le da al proceso un _scheduling priority_ (prioridad de planificación) más alto, es decir, mayor tiempo de CPU. | `ps l`         |
| WCHAN   | Función del kernel en la cual el proceso está actualmente suspendido (bloqueado), si hay alguno.                                                                                                                               | `ps l`         |

> [!NOTE]
>
> Los valores posibles dentro del campo TTY son los siguientes:
>
> - `pts/N` (e.g., `pts/0`) hace referencia a la _pseudo-terminal slave N_
>   (e.g., una terminal virtual o una sesión de SSH).
> - `ttyN` (e.g., `tty3`) hace referencia a una terminal física (e.g., una
>   terminal de texto accesible mediante <kbd>Ctrl</kbd> + <kbd>Alt</kbd> +
>   <kbd>F3</kbd>.).
> - `?` significa que el proceso no está asociado a ninguna terminal
>   controladora.

### Opciones de `ps`

Como mencioné previamente, el comando `ps` cuenta con una gran cantidad de
opciones disponibles, no obstante a continuación mostraré algunas de sus
opciones (y combinaciones de opciones) más populares.

> [!TIP]
>
> Para ver más opciones y ejemplos de uso véase
> [ps(1)](https://manned.org/man/ps.1)

Cabe destacar que el comando `ps` acepta varios tipos de opciones:

- Opciones de Unix, que pueden agruparse y deben ir precedidas de un guión.
- Opciones de BSD, que pueden agruparse y no deben ir precedidas de un guión.
- Opciones largas de GNU, que van precedidas de dos guiones.

La opción `--forest` nos muestra los procesos con líneas indicando las
relaciones de padre e hijo, similar al comando `pstree`.

```console
donkey@debian:$ ps --forest
    PID TTY          TIME CMD
    845 pts/0    00:00:00 bash
    975 pts/0    00:00:00  \_ ps
```

En este caso podemos observar que el proceso `ps` es hijo del proceso `bash`.

La opción `-u <usuario1>,<usuario2>,...,<usuarioN>` nos permite visualizar los
procesos que le pertenecen a la lista de usuarios especificados:

```console
donkey@debian:$ ps -u root
    PID TTY          TIME CMD
      1 ?        00:00:01 systemd
      2 ?        00:00:00 kthreadd
      3 ?        00:00:00 pool_workqueue_release
      4 ?        00:00:00 kworker/R-kvfree_rcu_reclaim
      5 ?        00:00:00 kworker/R-rcu_gp
      6 ?        00:00:00 kworker/R-sync_wq
      7 ?        00:00:00 kworker/R-slub_flushwq
      8 ?        00:00:00 kworker/R-netns
     10 ?        00:00:00 kworker/0:1-ata_sff
[output omitido]
```

La opción `a` (estilo BSD) elimina la restricción de mostrar solamente los
procesos que pertenecen al usuario actual, mostrando los de todos los usuarios
que estén asociados a una terminal (`TTY`):

```console
donkey@debian:$ ps a
    PID TTY      STAT   TIME COMMAND
    719 tty1     Ss+    0:00 /sbin/agetty -o -- \u --noreset --noclear - linux
    845 pts/0    Ss     0:00 /bin/bash --login --posix
    935 pts/0    R+     0:00 ps a
```

La opción `x` elimina la restricción de mostrar solamente procesos con una
terminal controladora, mostrando así todos los procesos pertenecientes al
usuario actual, incluyendo aquellos sin una `TTY` asociada (e.g., servicios de
usuario o procesos en segundo plano):

```console
donkey@debian:$ ps x
    PID TTY      STAT   TIME COMMAND
    828 ?        Ss     0:00 /usr/lib/systemd/systemd --user
    831 ?        S      0:00 (sd-pam)
    844 ?        S      0:00 sshd-session: donkey@pts/0
    845 pts/0    Ss     0:00 /bin/bash --login --posix
    941 pts/0    R+     0:00 ps x
```

| Estado | Significado                                          | Descripción                                                                                                                                                                                                                                          |
| ------ | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| R      | _Running_ (en ejecución)                             | El proceso está ejecutándose o listo para ejecutarse.                                                                                                                                                                                                |
| S      | _Sleeping_ (en reposo)                               | El proceso no está ejecutándose, sino que está esperando un evento, tal como una tecla o un paquete de red.                                                                                                                                          |
| D      | _Uninterruptible sleep_ (en reposo ininterrumpible)  | El proceso está esperando por una E/S tal como una unidad de almacenamiento, y no puede ser interrumpido mientras tanto (ni siquiera por señales).                                                                                                   |
| T      | _Stopped_ (detenido)                                 | Se le ha indicado al proceso que se detenga (e.g., mediante la señal `SIGSTOP` o al presionar <kbd>Ctrl</kbd> + <kbd>Z</kbd>).                                                                                                                       |
| Z      | _Zombie_ (proceso difunto o "zombie")                | Proceso hijo que ha finalizado, pero cuyo padre aún no ha leído su código de salida (véase la página anterior para más detalles sobre procesos zombie).                                                                                              |
| <      | _High priority process_ (proceso con alta prioridad) | Es posible asignarle una mayor o menor prioridad a un proceso, dándole más o menos tiempo en la CPU. Esta propiedad se denomina _niceness_, y es un valor entero entre -20 (mayor prioridad) y 19 (menor prioridad). El _niceness_ por defecto es 0. |
| N      | _Low priority process_ (proceso con baja prioridad)  | Indica que el proceso tiene un valor de _niceness_ mayor al normal, es decir, menor prioridad.                                                                                                                                                       |
| s      | _Session leader_ (líder de sesión)                   | El proceso es el líder de una sesión, es decir, el proceso que creó dicha sesión (típicamente la shell de _login_).                                                                                                                                  |
| +      | _Foreground process group_ (grupo de primer plano)   | El proceso pertenece al grupo de procesos en primer plano de su terminal (véase la página anterior para más detalles sobre procesos en primer y segundo plano).                                                                                      |

La opción `u` muestra los procesos en un formato orientado al usuario
`(-o user,pid,pcpu,pmem,vsz,rss,tty,stat,start_time,bsdtime,args a)`:

```console
donkey@debian:$ ps u
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
donkey       845  0.1  0.5   9008  5896 pts/0    Ss   09:37   0:00 /bin/bash --login --posix
donkey       938  200  0.4   9396  4268 pts/0    R+   09:39   0:00 ps u
```

Alternativamente la opción `l` muestra los procesos en el formato largo de BSD
`(-o f,uid,pid,ppid,pri,ni,vsz,rss,wchan,stat,tty,time,cmd a)`. Este formato
incluye los campos `PRI`, `NI` y `WCHAN` descritos en la tabla de campos de `ps`
anterior.

La combinación de opciones `ax` nos permite visualizar todos los procesos.

```console
donkey@debian:$ ps ax
    PID TTY      STAT   TIME COMMAND
      1 ?        Ss     0:02 /sbin/init
      2 ?        S      0:00 [kthreadd]
      3 ?        S      0:00 [pool_workqueue_release]
      4 ?        I<     0:00 [kworker/R-kvfree_rcu_reclaim]
      5 ?        I<     0:00 [kworker/R-rcu_gp]
      6 ?        I<     0:00 [kworker/R-sync_wq]
      7 ?        I<     0:00 [kworker/R-slub_flushwq]
      8 ?        I<     0:00 [kworker/R-netns]
     13 ?        I<     0:00 [kworker/R-mm_percpu_wq]
[output omitido]
```

Adicionalmente, si agregamos la opción `u` (i.e., `aux`), podemos ver todos los
procesos con un formato orientado al usuario.

```console
donkey@debian:$ ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.2  1.4  23448 14176 ?        Ss   09:36   0:01 /sbin/init
root           2  0.0  0.0      0     0 ?        S    09:36   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    09:36   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-kvfree_rcu_reclaim]
root           5  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-rcu_gp]
root           6  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-sync_wq]
root           7  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-slub_flushwq]
root           8  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-netns]
root          13  0.0  0.0      0     0 ?        I<   09:36   0:00 [kworker/R-mm_percpu_wq]
[output omitido]
```

### Visualizando Procesos Dinámicamente con `top`

El comando `top`, al igual que `ps`, muestra un _snapshot_ de los procesos, con
la diferencia de que va actualizando la información periódicamente (por defecto,
cada 3 segundos). La interfaz de `top` consiste de dos partes: un resumen del
sistema en la parte superior, seguido por una tabla de procesos organizada por
actividad de CPU. Al ejecutar el comando `top`, obtenemos una interfaz como la
siguiente:

```console
top - 10:01:10 up 24 min,  1 user,  load average: 0.08, 0.03, 0.00
Tasks:  96 total,   1 running,  95 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.2 sy,  0.0 ni, 99.8 id,  0.0 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    961.0 total,    710.6 free,    243.5 used,    140.9 buff/cache
MiB Swap:   1065.0 total,   1065.0 free,      0.0 used.    717.5 avail Mem

    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
   1117 donkey    20   0   10464   5932   3744 R   0.3   0.6   0:00.10 top
      1 root      20   0   23448  14232  10704 S   0.0   1.4   0:01.63 systemd
      2 root      20   0       0      0      0 S   0.0   0.0   0:00.01 kthreadd
      3 root      20   0       0      0      0 S   0.0   0.0   0:00.00 pool_workqueue_release
      4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-kvfree_rcu_reclaim
      5 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-rcu_gp
      6 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-sync_wq
      7 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-slub_flushwq
      8 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 kworker/R-netns
[output omitido]
```

> [!NOTE]
>
> Cabe mencionar que el programa `top` acepta comandos de teclado. Los dos más
> interesantes son `h`, el cual muestra una pantalla de _help_ (ayuda) y `q`, el
> cual _quits_ (abandona) `top`.

El resumen del sistema contiene mucha información valiosa:

| Fila | Campo          | Significado                                                                                                                                                                                                                                                                                                                                                                                                            |
| ---- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | `top`          | Nombre del programa.                                                                                                                                                                                                                                                                                                                                                                                                   |
|      | `10:01:10`     | Hora actual.                                                                                                                                                                                                                                                                                                                                                                                                           |
|      | `up 24 min`    | _Uptime_: Cantidad de tiempo desde que el sistema arrancó.                                                                                                                                                                                                                                                                                                                                                             |
|      | `1 user`       | Un usuario ha iniciado sesión.                                                                                                                                                                                                                                                                                                                                                                                         |
|      | `load average` | Cantidad de procesos que están esperando a ser ejecutados (i.e., procesos que están en el estado _running_ y están compartiendo la CPU). Tres valores son mostrados, cada uno correspondiente a un período de tiempo diferente: el primero es el promedio del último minuto, el segundo de los últimos 5 minutos y el tercero de los últimos 15 minutos. Valores menores a 1.0 indican que la máquina no está ocupada. |
| 2    | `Tasks:`       | Resumen de la cantidad de procesos y de sus estados.                                                                                                                                                                                                                                                                                                                                                                   |
| 3    | `%Cpu(s)`      | Esta fila describe el carácter de las actividades que la CPU está realizando.                                                                                                                                                                                                                                                                                                                                          |
|      | `0.0 us`       | 0.0% de la CPU está siendo usada por procesos de usuario.                                                                                                                                                                                                                                                                                                                                                              |
|      | `0.2 sy`       | 0.2% de la CPU está siendo usada por procesos del sistema (kernel).                                                                                                                                                                                                                                                                                                                                                    |
|      | `0.0 ni`       | 0.0% de la CPU está siendo usada por procesos con un valor de _niceness_ modificado (i.e., prioridad ajustada respecto al valor por defecto).                                                                                                                                                                                                                                                                          |
|      | `99.8 id`      | 99.8% de la CPU está _idle_ (en reposo).                                                                                                                                                                                                                                                                                                                                                                               |
|      | `0.0 wa`       | 0.0% de la CPU está esperando una E/S.                                                                                                                                                                                                                                                                                                                                                                                 |
|      | `0.0 hi`       | 0.0% de la CPU está siendo usada para atender interrupciones de hardware (_hardware interrupts_).                                                                                                                                                                                                                                                                                                                      |
|      | `0.0 si`       | 0.0% de la CPU está siendo usada para atender interrupciones de software (_software interrupts_).                                                                                                                                                                                                                                                                                                                      |
|      | `0.0 st`       | 0.0% del tiempo de CPU fue robado (_stolen_) por el hipervisor en favor de otra máquina virtual (solo relevante en entornos virtualizados).                                                                                                                                                                                                                                                                            |
| 4    | `MiB Mem :`    | Muestra cómo la memoria RAM física está siendo usada.                                                                                                                                                                                                                                                                                                                                                                  |
| 5    | `MiB Swap:`    | Muestra cómo la memoria swap (memoria virtual) está siendo usada.                                                                                                                                                                                                                                                                                                                                                      |

Por otra parte, la tabla de procesos incluye, además de campos ya vistos (`PID`,
`USER`, `%CPU`, `%MEM`, `COMMAND`), los siguientes:

| Campo | Campo equivalente en `ps` | Descripción                                                                        |
| ----- | ------------------------- | ---------------------------------------------------------------------------------- |
| PR    | `PRI`                     | Prioridad del proceso tal como la ve el kernel.                                    |
| NI    | `NI`                      | _Niceness_ del proceso (equivalente al descrito anteriormente).                    |
| VIRT  | `VSZ`                     | Memoria virtual total utilizada.                                                   |
| RES   | `RSS`                     | Memoria física (RAM) residente utilizada.                                          |
| SHR   |                           | Cantidad de memoria compartida con otros procesos (e.g., bibliotecas compartidas). |
| S     | `STAT`                    | Estado del proceso (`R`, `S`, `D`, `T`, `Z`, entre otros).                         |
| TIME+ |                           | Tiempo total de CPU consumido, con precisión de centésimas de segundo.             |

> [!TIP]
>
> Otras alternativas populares al comando `top` son `htop` y `btop` (no suelen
> venir preinstaladas).

## Identificación de Procesos

### Buscando el PID de un Proceso con `pidof`

El comando `pidof` nos permite obtener el `PID` de un proceso a partir de su
nombre exacto:

```console
donkey@debian:$ pidof bash
845 731
```

En este ejemplo, `pidof` nos indica que existen dos procesos `bash` en
ejecución, con `PID` `845` y `731` respectivamente.

### Buscando Procesos con `pgrep`

El comando `pgrep` es similar a `pidof`, pero más flexible: permite buscar
procesos utilizando expresiones regulares y filtrar por distintos criterios
(e.g., usuario propietario o terminal).

```console
donkey@debian:$ pgrep bash
731
845
```

Algunas opciones útiles de `pgrep` incluyen:

- `-l`: muestra el nombre del proceso junto a su `PID`.
- `-u <usuario>`: filtra los procesos por su usuario propietario.
- `-x`: exige una coincidencia exacta del nombre del proceso (en vez de una
  coincidencia parcial).
- `-c`: muestra únicamente la cantidad de procesos encontrados.

```console
donkey@debian:$ pgrep -l -u donkey bash
845 bash
```

## Recursos Recomendados

- [ps(1)](https://manned.org/man/ps.1)
- [pstree(1)](https://manned.org/man/pstree.1)
- [top(1)](https://manned.org/man/top.1)
- [pgrep(1)](https://manned.org/man/pgrep.1)
- [pidof(1)](https://manned.org/man/pidof.1)

## Referencias

- NetDevGroup (s.f.). _Where Data Is Stored_. Linux Essentials.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/B9DumRk8nc/>

- Shotts, W. (2019). Processes. _The Linux Command Line_ (3rd ed., pp. 103-119).
  No Starch Press.

- Akamai (s.f.). _The Process Table_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/k98WE/the-process-table>

- Linux man-pages. (23 de abril de 2025). _PS(1)_.
  <https://man.archlinux.org/man/ps.1>

- Linux man-pages. (21 de junio de 2021). _PSTREE(1)_.
  <https://man.archlinux.org/man/pstree.1>
