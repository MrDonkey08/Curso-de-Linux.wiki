# Redirección de Output

## Tabla de Contenidos

<!-- toc -->

- [File Descriptors](#file-descriptors)
- [Redirección del _stdout_](#redireccion-del-_stdout_)
- [Redirección del _stderr_](#redireccion-del-_stderr_)
- [Redirección de _stdout_ y _stderr_](#redireccion-de-_stdout_-y-_stderr_)
- [Descarte de _stdout_ y _stderr_](#descarte-de-_stdout_-y-_stderr_)
- [Referencias](#referencias)

<!-- tocstop -->

## File Descriptors

Los **file descriptors** son números enteros que el sistema operativo utiliza
para identificar los archivos abiertos de un proceso. Los tres file descriptors
estándar son:

- **0:** _stdin_
- **1:** _stdout_
- **2:** stderr

Estos números son los que utilizamos en los operadores de redirección (e.g.,
`2>` para redirigir stderr, `1>` o simplemente `>` para _stdout_).

## Redirección del _stdout_

Por defecto, el _stdout_ es mostrado en la terminal, pero podemos redirigirlo a
un archivo utilizando el operador `>` (_write_: sobreescribe el contenido de un
archivo), o el operador `>>` (_append_: añade texto en un archivo) de la
siguiente manera:

```console
admin@server:~$ comando > archivo
admin@server:~$ comando >> archivo
```

Por ejemplo:

```console
admin@server:~$ ls /var/log > ls_stdout_.txt
admin@server:~$ ls /var/log >> ls_stdout_.txt
```

Si el comando anterior produjo _stdout_, entonces este se habrá almacenado en el
archivo especificado. Si el comando anterior produjo _stderr_, este se mostrará
en la terminal.

## Redirección del _stderr_

Por defecto, el _stderr_ es mostrado en la terminal, pero podemos redirigirlo a
un archivo utilizando el operador `2>` (_write_: sobreescribe el contenido de un
archivo), o el operador `2>>` (_append_: añade texto en un archivo) de la
siguiente manera:

```console
admin@server:~$ comando 2> archivo
admin@server:~$ comando 2>> archivo
```

Por ejemplo:

```console
admin@server:~$ ls /root 2> ls_stderr.txt
admin@server:~$ ls /root 2>> ls_stderr.txt
```

Si el comando anterior produjo _stderr_, entonces este se habrá almacenado en el
archivo especificado. Si el comando anterior produjo _stdout_, este se mostrará
en la terminal.

## Redirección de _stdout_ y _stderr_

Existen ocasiones donde queremos redirigir el _stdout_ y _stderr_ a archivos
separados. Esto lo podemos lograr utilizando los operadores `>` y `2>`, por
ejemplo:

```console
admin@server:~$ ls /usr/bin /bin /root > ls_stdout_.txt 2> ls_stderr.txt
```

En caso de que queramos redirigir el _stdout_ y _stderr_ al mismo archivo,
podemos hacerlo de las siguientes maneras:

```console
admin@server:~$ comando > archivo 2>&1
admin@server:~$ comando 2> archivo 1>&2
admin@server:~$ comando &> archivo
```

> [!IMPORTANT]
>
> **El orden importa:** `> archivo 2>&1` NO es lo mismo que `2>&1 > archivo`:
>
> - En el primer caso, primero se redirige _stdout_ al archivo, luego stderr
>   sigue a _stdout_ (al archivo).
> - En el segundo caso, stderr se redirige a donde actualmente apunta _stdout_
>   (la terminal), luego _stdout_ se redirige al archivo.

Por ejemplo:

```console
admin@server:~$ ls /usr/bin /root > output.txt 2>&1
admin@server:~$ ls /usr/bin /root 2> output.txt 1>&2
admin@server:~$ ls /usr/bin /root &> output.txt
```

> [!NOTE]
>
> En estos ejemplos se utilizaron solo operadores de redirección _write_ (`>`,
> `2>`, `&>`). También podemos utilizar sus equivalentes _append_, para evitar
> sobreescritura (`>>`, `2>>`, `&>>`).

Los comandos anteriores funcionan de manera similar. Cabe destacar que:

- En el primer comando, el `2>&1` significa: manda el _stderr_ al mismo lugar
  que el _stream_ 1 (_stdout_), en este caso al archivo especificado.

- En el segundo comando, el `1>&2` significa: manda el _stdout_ al mismo lugar
  que el _stream_ 2 (_stderr_), en este caso al archivo especificado.

- En el tercer comando, el `&>` significa: redirige el _stdout_ y el _stderr_ a
  un mismo archivo.

> [!TIP]
>
> el operador `&>` ha sido introducido en versiones recientes de bash, por lo
> que recomiendo utilizarlo solo en la terminal. Para _bash scripting_
> recomiendo utilizar cualquiera de los métodos anteriores para garantizar una
> mayor compatibilidad.

## Descarte de _stdout_ y _stderr_

Hay algunos casos en los que no queremos el _stdout_ o _stderr_ de un comando,
para ello podemos redirigirlo al archivo especial `/dev/null` de la siguiente
manera:

```console
admin@server:~$ comando > /dev/null
admin@server:~$ comando 2> /dev/null
admin@server:~$ comando > /dev/null 2>&1
admin@server:~$ comando &> /dev/null
```

Por ejemplo:

```console
admin@server:~$ cat archivo > /dev/null
admin@server:~$ cat archivo 2> /dev/null
admin@server:~$ cat archivo > /dev/null 2>&1
admin@server:~$ cat archivo &> /dev/null
```

> [!TIP]
>
> Prueba estos cuatro comandos con archivos existentes e inexistentes y observa
> su comportamiento.

> [!NOTE]
>
> El archivo `/dev/null` es un archivo especial que, al escribir texto en él, es
> descartado (no se almacena). Ejecute `man 4 null` para más información.

## Referencias

- Shotts, W. (2019). Redirection. _The Linux Command Line_ (2nd ed., pp. 49-60).
  No Starch Press.
