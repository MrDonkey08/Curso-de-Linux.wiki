# Gestión de Jobs

## Qué es un Job

Un **job** es una abstracción del shell el cual representa un proceso (o un
_pipeline_ de procesos) que la shell lanzó desde una terminal interactiva y
sobre la cual puede ejercer control (pausar, reanudar, mandar a _background_).

Un ejemplo de un _pipeline_ de procesos es el siguiente:

```console
grep "error" log.txt | sort | uniq -c &
```

Esto crea únicamente un job, pero tres procesos (uno por cada comando del
_pipeline_), cada uno con su propio PID.

## Estados de un Job

| Estado     | Descripción                                                              |
| ---------- | ------------------------------------------------------------------------ |
| Running    | Ejecutándose en foreground o background                                  |
| Stopped    | Detenido (e.g., con <kbd>Ctrl</kbd> + <kbd>Z</kbd>, que envía `SIGTSTP`) |
| Done       | Terminó su ejecución                                                     |
| Terminated | Finalizado forzosamente por una señal (e.g., `SIGTERM`` vía`kill %N`)    |

## Inspección de Jobs

Para inspeccionar los jobs, es necesario primeramente ejecutarlos en segundo
plano para que no bloqueen la terminal, para ello podemos agregarle un `&`
ampersand al final, por ejemplo:

```console
$ sleep 15 &
[1] 109211
$ find / -iname "*.conf" 2> /dev/null | sort | uniq -c > /dev/null 2>&1 &
[2] 109223
```

> [!NOTE]
>
> En el segundo job, redirecciono el _stderr_ (`2>`) para descartar los mensajes
> de "Permission denied" y al final, el _stdin_ (`>`) y _stdout_ (`2>&1`) hacia
> `/dev/null` para que no muestre _output_ en la terminal.

Como podemos observar, al ejecutar los jobs en segundo plano nos muestra el
número de job asignado y su respectivo PID. En el segundo job, al ser un
_pipeline_ nos muestra únicamente el PID correspondiente al último proceso del
_pipeline_.

Para ver el estado de los jobs, podemos ejecutar el comando `jobs`:

```console
$ jobs
[1]-  Running                    sleep 15 &
[2]+  Running                    find / -iname "*.conf" 2> /dev/null | sort | uniq -c > /dev/null 2>&1 &
```

Adicionalmente, podemos ver los PIDs de todos los procesos de todos los jobs con
el comando `jobs -l`:

```console
$ jobs -l
[1]- 109211 Running                    sleep 15 &
[2]+ 109221 Running                    find / -iname "*.conf" 2> /dev/null
     109222 Running                    | sort
     109223 Running                    | uniq -c > /dev/null 2>&1 &
```

> [!NOTE]
>
> `109221` es el PID del primer proceso del _pipeline_ (`find`) y, a su vez, el
> PGID (_Process Group ID_) que agrupa a los tres procesos del job.

Nuevamente ejecuto el comando `jobs` un par de veces:

```console
$ jobs
[1]-  Running                    sleep 15 &
[2]+  Done                       find / -iname "*.conf" 2> /dev/null | sort | uniq -c > /dev/null 2>&1
$ jobs
[1]+  Done                       sleep 15
$ jobs
```

Como podemos observar, en la primera corrida del comando `jobs` muestra que el
segundo job ha finalizado (`[2]+  Done`), mientras que en la segunda corrida el
primer job (`[1]+  Done`). Por último, al volver a ejecutar el comando `jobs`,
no muestra ningún _output_, confirmándonos que ya no existen jobs.

## Suspensión y Reanudación de Jobs

Para suspender o detener (_stop_) un job en primer plano, podemos usar el atajo
<kbd>Ctrl</kbd> + <kbd>Z</kbd>. Por ejemplo:

```console
$ sleep 60
^Z
[1]+  Stopped                    sleep 60
```

Para reanudar un job, primeramente ejecutamos el comando `jobs` para conocer su
número de job:

```console
$ jobs
[1]+  Stopped                    sleep 60
```

Para reanudar un job a primer plano (_foreground_) podemos ejecutar el comando
`fg %N`, donde `N` es el número del job a reanudar:

```console
$ fg %1
sleep 60
```

Alternativamente, para reanudar un job a segundo plano (_background_) podemos
ejecutar el comando `bg %N`, donde `N` es el número del job a reanudar:

```console
$ bg %1
[1]+ sleep 60 &
```

> [!NOTE]
>
> Tanto `fg` como `bg` únicamente aceptan **un job a la vez** como argumento. Si
> se les pasa más de uno, solo se toma el primero y se ignoran o se reporta
> error en los demás:
>
> ```console
> $ sleep 60 &
> [1] 62701
> $ sleep 50 &
> [2] 62702
> $ bg %1 %2
> bash: bg: %2: no such job
> [1]+ sleep 60 &
> ```

## Finalización (_Kill_) de Jobs

Una de las manera más comunes de finalizar o matar (_kill_) jobs,
específicamente en primer plano, es usar el atajo <kbd>Ctrl</kbd> +
<kbd>C</kbd>.

Otra manera matar jobs, es haciendo uso del comando `kill`, pasándole como
argumento los números del job a matar:

```console
$ sleep 60 &
[1] 62727
$ sleep 50 &
[2] 62775
$ kill %1 %2
$ jobs
[1]-  Terminated                 sleep 60
[2]+  Terminated                 sleep 50
```

> [!NOTE]
>
> El comando `kill` no solo sirve para matar procesos, sino para enviar señales
> a los procesos, para que estos ejecuten una acción ante dicha señal. Para
> aprender más acerca sobre señales y la herramienta `kill` véase
> [Señales](./04-Gestion-de-Procesos#señales)

## Cómo Desprender (_Detach_) un Job de la Shell

Cuando ejecutamos un job en la terminal esta se liga a nuestra shell y cuando
cerramos dicha shell (o la terminal), este job se muere. Para impedir esto,
podemos desprenderlo (_detaching it_) de la shell. Esto es muy útil, por
ejemplo, para programas con interfaz gráfica. Existen varias maneras de hacerlo,
pero las más comunes son usando los comandos `nohup`, `setsid` y `disown`. Por
ejemplo:

```console
$ nohup xlogo &> /dev/null &
$ setsid xlogo &> /dev/null &
$ xlogo &> /dev/null &
[1] 82551
$ disown %1
```

> [!TIP]
>
> En programas con interfaz gráfica, por lo general no es necesario ver el
> _stdin_ y el _stdout_, por ello recomiendo redirigirlos a `/dev/null`, tal
> como en los ejemplos.

## Recursos Recomendados

- [JOBS(1)](https://manned.org/man/jobs.1)
- [KILL(1)](https://manned.org/man/kill.1)
- [NOHUP(1)](https://manned.org/man/nohup.1)
- [SETSID(1)](https://manned.org/man/setsid.1)
- [DISWON(1)](https://manned.org/man/diswon.1)

## Referencias

- Shotts, W. (2019). Processes. _The Linux Command Line_ (3rd ed., pp. 103-119).
  No Starch Press.

- Quora (noviembre de 2025). _What is the meaning of job in Linux?_.
  <https://www.quora.com/What-is-the-meaning-of-job-in-Linux>
