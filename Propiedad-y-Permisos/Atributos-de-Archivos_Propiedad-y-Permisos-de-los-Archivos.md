# Atributos de Archivos: Propiedad y Permisos de los Archivos

## Tabla de Contenidos

<!--toc:start-->

- [Atributos de Archivos: Permisos y Propiedad de los Archivos](#atributos-de-archivos-permisos-y-propiedad-de-los-archivos)
  - [Qué son los Atributos de Archivos](#qué-son-los-atributos-de-archivos)
    - [Tipos de Archivos](#tipos-de-archivos)
    - [File Mode (Permisos del Archivo)](#file-mode-permisos-del-archivo)
      - [Efectos de los Atributos `r`, `w` y `x`](#efectos-de-los-atributos-r-w-y-x)
  - [Visualizando los Atributos de Archivos](#visualizando-los-atributos-de-archivos)
  - [Recursos Recomendados](#recursos-recomendados)
  - [Referencias](#referencias)
  <!--toc:end-->

## Qué son los Atributos de Archivos

En Linux y otros sistemas Unix-like, cada archivo ―sin importar su tipo― tiene
definidos sus **atributos de archivo**. Estos atributos son parte del estándar
POSIX y están presentes en cualquier sistema de archivos compatible con Linux
(e.g., ext4, XFS, Btrfs):

- El tipo de archivo
- El modo del archivo

### Tipos de Archivos

En sistemas Unix y Unix-like como Linux **todo es un archivo:** archivos
normales, directorios, terminales, dispositivos de almacenamiento (e.g., HDD,
SSD, USB), periféricos (e.g., mouses, teclados, impresoras), etc.

Cada uno de estos archivos tiene un tipo de archivo definido. A continuación se
muestra una tabla con los diferentes _tipos de archivos_:

| Atributo | Tipo de Archivo              | Descripción                                                                                                                                                                      |
| :------: | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    -     | Archivo regular              | Archivos ordinarios: texto, binarios, imágenes, scripts, etc.                                                                                                                    |
|    d     | Directorio                   | Contiene archivos y otros directorios dentro de él (lógicamente)                                                                                                                 |
|    l     | Link simbólico               | Apunta (hace referencia) a otro archivo o directorio. Nótese que el _modo de archivo_ siempre es `rwxrwxrwx`. Los atributos reales del archivo son los del archivo al que apunta |
|    c     | Archivo especial de caracter | Archivos que manejan datos como un stream de bytes, tal como una terminal o `/dev/null`                                                                                          |
|    s     | Socket                       | Archivos usados para la comunicación entre procesos (IPC) en el mismo sistema, como los sockets de dominio Unix                                                                  |
|    p     | Tubería nombrada             | Representa archivos FIFO, usados para la comunicación entre procesos                                                                                                             |
|    b     | Archivo de bloque especial   | Archivos que manejan información en bloques, como discos y particiones (e.g., `/dev/sda`, `/dev/sda1`). Se encuentran ubicados en `/dev`                                         |

### File Mode (Permisos del Archivo)

El **_file mode_ (modo del archivo)** o **permisos del archivo** son todos
aquellos permisos que se le asigna (automáticamente o manualmente) a un archivo.

Un archivo tiene permisos de **lectura (read)**, **escritura (write)**, y
**ejecución (execute)** ―representados como **rwx**― para cada uno de las
siguientes entidades:

- **Owner:** usuario propietario del archivo. Cuando un usuario crea un archivo,
  este es el propietario del archivo. Se puede cambiar el propietario de un
  archivo.

- **Group:** Grupo propietario del archivo. Cuando un usuario crea un archivo,
  el grupo propietario es el grupo primario del propietario del archivo; este
  grupo se puede cambiar por cualquier otro.

- **Others:** Hace referencia a todos aquellos usuarios y grupos que no son
  propietarios del archivo.

#### Efectos de los Atributos `r`, `w` y `x`

| Atributo | Archivos                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Directorios                                                                                             |
| :------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
|   `r`    | Permite abrir o leer el archivo                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Permite listar el contenido de un directorio si también posee el atributo `x`                           |
|   `w`    | Permite escribir en el archivo (modificar su contenido) o truncarlo (vaciar su contenido)                                                                                                                                                                                                                                                                                                                                                                                                    | Permite crear, eliminar y renombrar los archivos dentro del directorio si también posee el atributo `x` |
|   `x`    | Permite que el archivo sea ejecutado como un programa. Para programas compilados (binarios) basta con este atributo; para programas interpretados (scripts) se ocupa el atributo `r` para que el intérprete pueda leer el código fuente. Para ejecutarlo directamente (e.g., `./script.sh`) se ocupa un shebang válido (e.g., `#!/bin/bash`) y los atributos `r` y `x`, en cambio para ejecutarlo explícitamente con el intérprete (e.g., `python3 script.py`) solo se ocupa el atributo `r` | Permite ingresar al directorio (e.g., `cd directorio`)                                                  |

## Visualizando los Atributos de Archivos

Para visualizar todos los atributos de un archivo podemos usar el comando
`ls -l` sobre dicho archivo, por ejemplo:

```console
$ ls -l /usr/bin/bash
-rwxr-xr-x 1 root root 1162312 Dec 10 16:02 /usr/bin/bash
```

Los primeros diez caracteres del archivo (`-rwxr-xr-x`) representan los
**atributos del archivo** donde:

- El primer carácter es el **tipo de archivo** (`-`). En este caso un **archivo
  regular**.

- Los siguientes nueve caracteres (`rwxr-xr-x`) son el **modo del archivo**
  (permisos del archivo) de los cuales:
  - Los primeros tres caracteres (`rwx`) son los **permisos de _owner_**. En
    este caso permisos de lectura, escritura y ejecución.

  - Los siguientes tres caracteres (`r-x`) son los **permisos de _group_**. En
    este caso permisos de lectura y ejecución.

  - Los últimos tres caracteres (`r-x`) son los **permisos de _others_**. En
    este caso permisos de lectura y ejecución.

Adicionalmente el comando `ls -l` nos muestra la siguiente información del
archivo:

- El **número de hard links** del archivo (`1`).
- El **nombre del usuario y del grupo propietario del archivo** (`root root`).
- El **tamaño del archivo** en bytes (`1162312`).
- La **fecha y hora de la última modificación** (`Dec 10 16:02`).
- El **nombre del archivo** (`/usr/bin/bash`).

## Recursos Recomendados

- [LinuxCommand.org -- Permissions](https://linuxcommand.org/lc3_lts0090.php)
- [Arch Wiki -- File permissions and attributes](https://wiki.archlinux.org/title/File_permissions_and_attributes)
- [Arch Wiki -- Permissions and ownership](https://wiki.archlinux.org/title/Users_and_groups#Permissions_and_ownership)
- [inode(7)](https://manned.org/man/inode.7)

## Referencias

- Shotts, W. (2019). Permissions. _The Linux Command Line_ (2nd ed., pp. 81–85).
  No Starch Press.
