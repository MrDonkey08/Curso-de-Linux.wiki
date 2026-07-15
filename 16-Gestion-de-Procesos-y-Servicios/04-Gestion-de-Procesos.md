# Gestión de Procesos

## Detención de un Proceso

La forma más común de detener un proceso en la terminal es ejecutando el atajo
<kbd>Ctrl</kbd> + <kbd>C</kbd>. Por ejemplo:

```console
$ sleep 30
^C
$
```

Al ejecutar dicho atajo, estamos solicitándole al proceso que finalice. La
mayoría de los comandos pueden ser detenidos de esta manera. Más adelante
veremos otras formas de detener los programas.

## Prioridad (_Niceness_) de los Procesos

Como vimos previamente, el **_niceness_** es una propiedad de los procesos que
define el nivel de prioridad de _scheduling_ (planificación) de un proceso,
permitiéndole recibir más o menos tiempo de uso en la CPU. El _niceness_ es un
valor entero entre -20 (mayor prioridad) y 19 (menor prioridad), con un valor
predeterminado de 0.

> [!NOTE]
>
> Solo el usuario root puede asignar valores de _niceness_ negativos (i.e.,
> aumentar la prioridad de un proceso por encima del valor predeterminado). Un
> usuario sin privilegios solo puede aumentar el _niceness_ de sus propios
> procesos (es decir, disminuir su prioridad), no reducirlo.

### Ejecución de un Proceso Especificando su _Niceness_

Para ejecutar un proceso especificando su _niceness_, podemos usar el comando
`nice` de la siguiente manera:

```bash
nice -n <niceness> <comando>
```

Por ejemplo:

```console
nice -n 10 grep -r 'error' / &> /dev/null &
```

### Modificación del _Niceness_ de un Proceso

El comando `renice` nos permite modificar el _niceness_ de un proceso que ya se
está ejecutando. Para establecer un nuevo _niceness_ podemos usar el comando de
la siguiente manera:

```bash
renice [-n] <niceness> [-p] <PID>
```

Por ejemplo:

```console
$ grep -r 'error' / &> /dev/null &
[1] 1173
$ renice -n -5 -p 1173
```

El comando `renice` también nos permite establecer un valor relativo (i.e.,
aumentar o disminuir el _niceness_ actual en lugar de fijar un valor absoluto):

```console
$ grep -r 'error' / &> /dev/null &
[1] 1185
$ renice --relative -n -10 -p 1185
```

En este caso estamos disminuyendo el _niceness_ del proceso 1185 en 10 unidades
respecto a su valor actual (i.e., aumentando su prioridad).

> [!NOTE]
>
> Al igual que con `nice`, solo el usuario root puede usar `renice` para asignar
> o resultar en un _niceness_ negativo.

## Señales

El comando `kill` es una herramienta comúnmente usada para finalizar programas.
Por ejemplo:

```console
$ sleep 60 &
[1] 56369
$ kill 56369
$ jobs
[1]+  Terminated                 sleep 60
```

En este ejemplo, ejecutamos el comando `sleep 60` en _background_ y después
mandamos la señal predeterminada TERM (_terminate_) hacia el proceso con el PID
`56369`, solicitándole que se detenga.

Es importante destacar que el comando `kill` no es una herramienta que
exactamente mata (_kill_) procesos, sino que envía señales hacia los procesos.

Las **señales** son una de las muchas formas de comunicación entre el kernel y
los procesos (o entre procesos). En Linux, cada señal enviada a un proceso
provoca cierto efecto predeterminado en él.

Dos señales populares son INT (misma que enviamos a un proceso _foreground_ al
usar el atajo <kbd>Ctrl</kbd> + <kbd>C</kbd>), que por defecto detiene el
proceso; y TSTP (misma que enviamos a un proceso _foreground_ al usar el atajo
<kbd>Ctrl</kbd> + <kbd>Z</kbd>), la cual suspende el proceso en lugar de
finalizarlo.

### Comportamiento Personalizado ante Señales

Los programadores pueden alterar el cómo su programa se comporta ante las
diferentes señales. Por eso algunos programas, al recibir atajos como
<kbd>Ctrl</kbd> + <kbd>C</kbd> o <kbd>Ctrl</kbd> + <kbd>Z</kbd> (o cualquier
otra señal), tienen un comportamiento distinto, impidiendo incluso, en estos dos
casos, que el programa finalice o se suspenda.

Por otra parte, hay señales que no pueden ser personalizadas ni ignoradas, como
KILL y STOP. La señal KILL provoca que el kernel fuerce el cierre inmediato del
programa sin darle oportunidad de liberar recursos o guardar su estado; por esta
razón, es recomendable usarla solo cuando es necesario finalizar el programa y
no hay otra opción (i.e., cuando el proceso no responde a TERM).

### Señales Comunes

| Número | Nombre | Acción Predeterminada | Descripción                                                                                                                                     |
| ------ | ------ | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | HUP    | Terminar              | _Hangup_: se envía cuando se cierra la terminal controladora; muchos _daemons_ la interpretan como una solicitud para recargar su configuración |
| 2      | INT    | Terminar              | Interrupción desde el teclado (<kbd>Ctrl</kbd> + <kbd>C</kbd>)                                                                                  |
| 9      | KILL   | Terminar              | Fuerza la finalización inmediata del proceso; no puede ser capturada, bloqueada ni ignorada                                                     |
| 15     | TERM   | Terminar              | Solicita la finalización del proceso de forma controlada; puede ser capturada o ignorada                                                        |
| 18     | CONT   | Continuar             | Reanuda un proceso previamente detenido (suspendido)                                                                                            |
| 19     | STOP   | Detener               | Suspende el proceso; no puede ser capturada, bloqueada ni ignorada                                                                              |
| 20     | TSTP   | Detener               | Solicita la suspensión del proceso desde la terminal (<kbd>Ctrl</kbd> + <kbd>Z</kbd>); a diferencia de STOP, puede ser capturada o ignorada     |

> [!WARNING]
>
> Los números de las señales CHLD, CONT, STOP y TSTP (17-20 en arquitecturas
> x86/ARM) pueden variar entre arquitecturas. Por esta razón, siempre es más
> seguro usar el nombre de la señal en lugar de su número al momento de escribir
> scripts portables.

> [!TIP]
>
> Para ver una lista exhaustiva de las señales disponibles, ejecuta el comando
> `kill -l` o `kill -L`.

### Enviando Señales Específicas a Procesos con `kill`

Para enviar una señal específica, podemos ejecutar `kill` de la siguiente forma:

```bash
kill [-signal] PID ...
```

Donde `-signal` puede ser el número de la señal o el nombre de la señal. Por
ejemplo, si queremos interrumpir un proceso con PID 845, podemos enviarle la
señal `INT` con cualquiera de los siguientes comandos:

```console
kill 845
kill -INT 845
kill -2 845
```

Si queremos matar (finalizar forzosamente) un proceso con PID 1034, podemos
enviarle la señal `KILL` con cualquiera de los siguientes comandos:

```console
kill -KILL 1034
kill -9 1034
```

Si queremos suspender un proceso con PID 2537, podemos enviarle la señal `TSTP`
con cualquiera de los siguientes comandos:

```console
kill -TSTP 2537
kill -20 2537
```

Y para reanudar dicho proceso posteriormente, podemos enviarle la señal `CONT`:

```console
kill -CONT 2537
kill -18 2537
```

### Enviando Señales Específicas a Varios Procesos con `killall`

A diferencia de `kill`, que requiere un PID, el comando `killall` nos permite
enviar señales a uno o más procesos especificando su **nombre** en lugar de su
PID. Esto es particularmente útil cuando no conocemos (o no queremos buscar) el
PID de un proceso.

```bash
killall [-signal] <nombre>
```

Por ejemplo, para finalizar todos los procesos llamados `firefox` con la señal
predeterminada (TERM):

```console
killall firefox
```

Para forzar su finalización con la señal KILL:

```console
killall -KILL firefox
```

> [!WARNING]
>
> `killall` busca coincidencias **exactas** con el nombre del proceso (a
> diferencia de `pkill`, que admite patrones). Es recomendable verificar qué
> procesos coinciden antes de enviar la señal, por ejemplo con
> `pgrep -a <nombre>`, para evitar finalizar procesos no deseados.

## Recursos Recomendados

- [NICE(1)](https://manned.org/man/nice.1)
- [RENICE(1)](https://manned.org/man/renice.1)
- [KILL(1)](https://manned.org/man/kill.1)
- [KILLALL(1)](https://manned.org/man/killall.1)
- [PKILL(1)](https://manned.org/man/killall.1)

## Referencias

- NetDevGroup (s.f.). _Where Data Is Stored_. Linux Essentials.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/B9DumRk8nc/>

- Shotts, W. (2019). Processes. _The Linux Command Line_ (3rd ed., pp. 103-119).
  No Starch Press.

- Core Dumped (15 de agosto de 2025). _Señales: Haz que Ctrl+C haga lo que
  quieras_. <https://www.youtube.com/watch?v=m6WXrC9Mxzo>

- Arch Linux man-pages. (17 de junio de 2026). _KILL(1)_.
  <https://man.archlinux.org/man/kill.1>
