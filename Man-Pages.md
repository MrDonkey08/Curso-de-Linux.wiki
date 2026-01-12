# Man Pages

## Tabla de Contenidos

<!-- toc -->

- [Qué es un Man Page](#que-es-un-man-page)
- [Cómo Visualizar los Man Pages](#como-visualizar-los-man-pages)
- [Secciones dentro de un Man Page](#secciones-dentro-de-un-man-page)
  - [NAME](#name)
  - [SYNOPSIS](#synopsis)
  - [DESCRIPTION](#description)
  - [OPTIONS](#options)
  - [FILES](#files)
  - [AUTHOR](#author)
  - [REPORTING BUGS](#reporting-bugs)
  - [COPYRIGHT](#copyright)
  - [SEE ALSO](#see-also)
- [Organización de Man Pages por Secciones](#organizacion-de-man-pages-por-secciones)
- [Referencias](#referencias)

<!-- tocstop -->

## Qué es un Man Page

Los **manual pages** o simplemente **man pages** ― introducidos por UNIX ― son
manuales de comandos. Estos _man pages_ son usados para describir las
funcionalidades de un comando. Proveen una descripción básica de un comando, su
propósito, detalles, opciones disponibles, etc.

> [!NOTE]
>
> Los _man pages_ son almacenados comúnmente en el directorio `/usr/share/man`,
> o en sistemas Unix-like viejos en el directorio `/usr/share/man`.

## Cómo Visualizar los Man Pages

Para mostrar el _man page_ de un comando se utiliza el comando `man` de la
siguiente manera:

```bash
man comando
```

Por ejemplo:

```bash
man rm
```

> [!IMPORTANT]
>
> el comando `man` utiliza el comando `less` para mostrar los _man pages_. Si no
> sabes cómo navegar a través `less`, puedes presionar la tecla `h` para mostrar
> información de ayuda.

## Secciones dentro de un Man Page

> [!TIP]
>
> Para más información, puedes ejecutar el comando `man 7 man-pages`.

Las secciones dentro de un _man page_ pueden cambiar según el comando, sin
embargo, por lo general, los _man pages_ suelen compartir las siguientes
secciones:

- NAME
- SYNOPSIS
- DESCRIPTION
- OPTIONS
- FILES
- AUTHOR
- REPORTING BUGS
- COPYRIGHT
- SEE ALSO

> [!NOTE]
>
> Todos los ejemplos mostrados son respecto al _man page_ del comando `rm`, a
> excepción del ejemplo de la sección FILES, el cual pertenece al _man page_ del
> comando `passwd`.

### NAME

Muestra el nombre del comando y una breve descripción.

```text
NAME
     rm - remove files or directories
```

### SYNOPSIS

Provee ejemplos de cómo ejecutar el comando. Las opciones y argumentos que se
encuentran dentro de corchetes `[]`, son opcionales, en caso contrario,
significa que son obligatorias.

```text
SYNOPSIS
     rm [OPTION]... [FILE]...
```

### DESCRIPTION

Provee una descripción más detallada sobre el comando.

```text
DESCRIPTION
     This manual page documents the GNU version of rm.  rm removes each
     specified file.  By default, it does not remove directories.
     ...
```

### OPTIONS

Muestra las opciones disponibles para el comando; asimismo muestra una breve una
descripción de estos. Por lo general, esta información se encuentra en la
sección de DESCRIPTION, en lugar de una sección OPTIONS a parte.

```text
OPTIONS
     Remove (unlink) the FILE(s).

     -f, --force
            ignore nonexistent files and arguments, never prompt

     -i     prompt before every removal
    ...
```

### FILES

Lista los archivos relacionados con el comando, tal como archivos de
configuración del comando o del sistema; asimismo muestra una breve descripción
de estos. Por lo general, esta información se encuentra en la sección de
DESCRIPTION, en lugar de una sección FILES a parte.

```text
FILES
     /etc/passwd
         User account information.

     /etc/shadow
         Secure user account information.

     /etc/pam.d/passwd
         PAM configuration for passwd.
```

### AUTHOR

Provee el nombre de los autores del _man page_ y, algunas veces, cómo
contactarlos.

```text
AUTHOR
     Written by Paul Rubin, David MacKenzie, Richard M. Stallman, and Jim
     Meyering.
```

### REPORTING BUGS

Provee detalles de cómo reportar problemas con el comando.

```text
REPORTING BUGS
     GNU coreutils online help: <https://www.gnu.org/software/coreutils/>
     Report any translation bugs to <https://translationproject.org/team/>
```

### COPYRIGHT

Provee información básica del copyright.

```text
COPYRIGHT
     Copyright © 2025 Free Software Foundation, Inc.  License GPLv3+: GNU
     GPL version 3 or later <https://gnu.org/licenses/gpl.html>.
     This is free software: you are free to change and redistribute it.
     There is NO WARRANTY, to the extent permitted by law.
```

### SEE ALSO

Provee información acerca de dónde puedes buscar información adicional o
relacionada al comando, como comandos relacionados.

```text
SEE ALSO
     unlink(1), unlink(2), chattr(1), shred(1)

     Full documentation <https://www.gnu.org/software/coreutils/rm>
     or available locally via: info '(coreutils) rm invocation'
```

## Organización de Man Pages por Secciones

> [!TIP]
>
> Para más información, puedes ejecutar el comando `man 7 man-pages`.

Existen diferentes tipos de _man pages_ organizados por secciones. Los _man
pages_ mostrados previamente son _comandos generales_ (o _comandos de usuario_),
pertenecientes a la sección 1. Existen varias secciones, tal como se muestra en
la tabla siguiente:

| Sección | Contenidos                                                  |
| ------- | ----------------------------------------------------------- |
| 1       | Comandos generales (herramientas y utilidades)              |
| 2       | Llamadas del sistema y números de error                     |
| 3       | Funciones de librerías de C                                 |
| 3p      | Guía de referencia de programadores de perl(1)              |
| 4       | Archivos especiales, tal como dispositivos, nodos y drivers |
| 5       | Formatos de archivos                                        |
| 6       | Juegos                                                      |
| 7       | Varios (_Miscellaneous_)                                    |
| 8       | Comandos de administración del sistema                      |
| 9       | Rutinas del Kernel                                          |

> [!TIP]
>
> Al buscar un _man page_ podemos especificar una sección específica (útil
> cuando el mismo nombre aparece en varias secciones). Por ejemplo:
>
> ```bash
> man 5 passwd
> ```

## Referencias

- GoalKicker (s.f.). Section 1.4: Basic Linux Utilities. _Linux Notes for
  Professionals_ (pp. 4-5). <https://goalkicker.com/LinuxBook>

- Shotts, W. (2019). Working With Commands. _The Linux Command Line_ (2nd ed.,
  pp. 39-48). No Starch Press.

- NetDevGroup (s.f.). _6.2.4 Man Pages Categorized by Sections_.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/eng5GheM93/?xid=eyJpZCI6Imx0aTFwMy1sYXVuY2gtZjhiZDFmNTgtNzM4NS00ZmJjLTk2YTgtODc0NmEwMDY3YmVlIiwiY29udGV4dF9pZCI6ImZiNDc3ZDc3LTdhZGItNGQ4NS04ZGIzLTcyZjUwMGY2MDMxNSIsInJvbGUiOiJTIiwidXNlcl9pZCI6IjZiYzBiM2NkYmY1MDRhMTViZDU1NTUyODcwNGFkMjgyIn0:1udtAB:pzr7aYnkXVrQFxh5MvDGcR_NUXal2ev8SHzx_WkO3H8>
