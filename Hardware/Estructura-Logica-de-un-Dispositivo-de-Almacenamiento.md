# Estructura Lógica de una Dispositivo de Almacenamiento

## Tabla de Contenidos

<!--toc:start-->

- [Introducción](#introducción)
- [Particionado](#particionado)
  - [Particiones](#particiones)
    - [Tipos de Particiones](#tipos-de-particiones)
  - [Tablas de Particiones](#tablas-de-particiones)
    - [MBR vs. GPT](#mbr-vs-gpt)
  - [Comandos para Visualizar Información de Particionado](#comandos-para-visualizar-información-de-particionado)
    - [`lsblk` (List Block Devices)](#lsblk-list-block-devices)
    - [`fdisk -l` (Disk Utility)](#fdisk-l-disk-utility)
    - [`parted -l` (Partition Editor)](#parted-l-partition-editor)
- [Sistemas de Archivos](#sistemas-de-archivos)
  - [Sistemas de Archivos Comunes](#sistemas-de-archivos-comunes)
  - [Comandos para Visualizar los Sistemas de Archivos de cada Partición](#comandos-para-visualizar-los-sistemas-de-archivos-de-cada-partición)
    - [`lsblk -f`](#lsblk-f)
    - [`df -T`](#df-t)
    - [`blkid`](#blkid)
    - [`file -s /dev/<partición>`](#file-s-devpartición)
- [Conclusión](#conclusión)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Introducción

Todos los dispositivo de almacenamiento (HDDs, SSDs, memorias USB, tarjetas
SD,...) comparten una estructura lógica la cual permite al usuario interactuar
con ellos para leer o escribir archivos. Esta estructura consiste en una
jerarquía que se compone de los siguientes niveles:

1. Tabla de particiones
2. Particiones
3. Sistemas de archivos

```mermaid
graph TD
    A[Dispositivo de almacenamiento físico<br/>HDD, SSD, USB, tarjeta SD...]
    B[Tabla de particiones<br/>MBR o GPT]
    C1[Partición 1]
    C2[Partición 2]
    C3[Partición 3]
    D1[ext4]
    D2[NTFS]
    D3[FAT32]
    E1[Archivos / carpetas]
    E2[Archivos / carpetas]
    E3[Archivos / carpetas]

    A --> B
    B --> C1
    B --> C2
    B --> C3
    C1 --> D1
    C2 --> D2
    C3 --> D3
    D1 --> E1
    D2 --> E2
    D3 --> E3
```

> [!TIP]
>
> Para entender mejor cómo se relacionan cada uno de estos niveles de la
> jerarquía, les recomiendo abrir programas como `GParted` en Linux,
> `Administrador de Discos` en Windows o cualquier otro administrador de discos
> gráfico.

Para explicar mejor en qué consisten y cómo se relacionan cada uno de los
niveles de esta jerarquía, las explicaré en el orden que considere más fácil de
entender.

## Particionado

### Particiones

Una **partición** es una _división lógica de un dispositivo de almacenamiento_
que el sistema operativo trata como si cada una fuese uno independiente. Se
pueden ver las _particiones_ como dispositivo de almacenamiento virtuales que se
desprenden de uno físico. Las particiones nos permiten dividir el espacio en
áreas separadas e independientes, cada una con sus propios datos y
configuración.

En un dispositivo de almacenamiento puede crearse una o más particiones para
casos tales como dual-boot/multi-boot (dos o más SOs instalados en diferentes
particiones del mismo dispositivo de almacenamiento), creación de una partición
swap (memoria virtual) o separación lógica de los datos.

#### Tipos de Particiones

Existen tres tipos principales de particiones (exclusivos de MBR; GPT no los
distingue):

- **Primaria**: partición que puede contener un sistema operativo. Un
  dispositivo de almacenamiento puede tener hasta 4 particiones primarias
  (limitación de MBR).
- **Extendida**: partición especial (solo en MBR) que actúa como contenedor para
  particiones lógicas. Se cuenta como una de las 4 particiones primarias
  máximas.
- **Lógica**: partición dentro de una partición extendida. Permite superar el
  límite de 4 particiones en discos MBR. No tienen un límite teórico en número
  (limitación práctica del sistema operativo).

> [!NOTE]
>
> GPT no tiene esta limitación: soporta hasta 128 particiones sin distinción de
> tipos, lo que la hace más flexible para discos modernos.

### Tablas de Particiones

Una **tabla de particiones** es una estructura de datos que define cómo se
divide un dispositivo de almacenamiento en particiones. Actúa como un "mapa" que
el sistema operativo consulta al iniciar para saber dónde comienza y termina
cada partición, así como sus características.

Existen dos tipos de tablas de particiones:

- **MBR** (Master Boot Record)
- **GPT** (GUID Partition Table)

#### MBR vs. GPT

| Característica             | MBR (_Master Boot Record_)                      | GPT (_GUID Partition Table_)             |
| -------------------------- | ----------------------------------------------- | ---------------------------------------- |
| **Antigüedad**             | 1983 (DOS/IBM)                                  | Años 2000 (estándar UEFI)                |
| **Ubicación**              | Primeros 512 bytes                              | Primeros sectores + copia al final       |
| **Particiones máximas**    | 4 primarias (o 3 + 1 extendida con lógicas)     | Hasta 128 particiones                    |
| **Tamaño máximo de disco** | 2 TiB                                           | ~8 ZiB (zettabytes)                      |
| **Direccionamiento**       | 32 bits                                         | 64 bits                                  |
| **Redundancia**            | No                                              | Sí (copia de seguridad al final)         |
| **Identificadores**        | Números de tipo                                 | UUID/GUID únicos                         |
| **Compatibilidad**         | Muy amplia (sistemas antiguos)                  | Moderna (UEFI), limitada en BIOS antiguo |
| **Mejor para**             | Discos pequeños (<2 TiB), compatibilidad máxima | Discos modernos, múltiples particiones   |

> [!TIP]
>
> La mayoría de discos modernos utilizan **GPT** debido a sus ventajas. Se
> recomienda usar **MBR** solo si es necesaria la compatibilidad extrema con
> sistemas muy antiguos o discos menores a 2 TiB en equipos heredados
> (_legacy_).

### Comandos para Visualizar Información de Particionado

Existen varias maneras de visualizar las particiones de un dispositivo de
almacenamiento. Los comandos más comunes son `lsblk`, `fdisk -l` y `parted -l`:

#### `lsblk` (List Block Devices)

Muestra una vista de árbol clara y legible de todos los dispositivos de bloque y
sus particiones, indicando tamaño, tipo y punto de montaje:

```console
$ lsblk
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
nvme0n1     259:0    0 953.9G  0 disk
├─nvme0n1p1 259:1    0     1G  0 part /boot
├─nvme0n1p2 259:2    0    16M  0 part
├─nvme0n1p3 259:3    0   200G  0 part
├─nvme0n1p4 259:4    0     1G  0 part
├─nvme0n1p5 259:5    0   300G  0 part /
├─nvme0n1p6 259:6    0   400G  0 part /home
└─nvme0n1p7 259:7    0  51.9G  0 part [SWAP]
```

#### `fdisk -l` (Disk Utility)

Lista las tablas de particiones de todos los discos del sistema, mostrando
sectores de inicio/fin, tamaño y tipo de cada partición:

```console
# fdisk -l
Disk /dev/nvme0n1: 953.87 GiB, 1024209543168 bytes, 2000409264 sectors
Disk model: XPG GAMMIX S70 BLADE
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: A568C2CE-2096-4E57-AC4C-464C7022E217

Device              Start        End   Sectors  Size Type
/dev/nvme0n1p1       2048    2099199   2097152    1G EFI System
/dev/nvme0n1p2    2099200    2131967     32768   16M Microsoft reserved
/dev/nvme0n1p3    2131968  421562367 419430400  200G Microsoft basic data
/dev/nvme0n1p4  421562368  423659519   2097152    1G Windows recovery environment
/dev/nvme0n1p5  423659520 1052805119 629145600  300G Linux filesystem
/dev/nvme0n1p6 1052805120 1891665919 838860800  400G Linux filesystem
/dev/nvme0n1p7 1891665920 2000408575 108742656 51.9G Linux swap
```

#### `parted -l` (Partition Editor)

Presenta la información de particionado en un formato más legible, incluyendo el
sistema de archivos detectado en cada partición:

```console
# parted -l
Model: Generic NVMe SSD (nvme)
Disk /dev/nvme0n1: 1024GB
Sector size (logical/physical): 512B/512B
Partition Table: gpt
Disk Flags:

Number  Start   End     Size    File system     Name  Flags
 1      1049kB  1075MB  1074MB  fat32                 boot, esp
 2      1075MB  1092MB  16.8MB                        msftres
 3      1092MB  216GB   215GB   ntfs                  msftdata
 4      216GB   217GB   1074MB                        diag
 5      217GB   539GB   322GB   ext4
 6      539GB   969GB   429GB   ext4
 7      969GB   1024GB  55.7GB  linux-swap(v1)        swap
```

## Sistemas de Archivos

Un **sistema de archivos** es una estructura jerárquica que define cómo se
organizan, almacenan, acceden los datos dentro de una partición. Actúa como el
"intermediario" entre el usuario/aplicaciones y el hardware, permitiendo
trabajar con archivos y carpetas de manera intuitiva en lugar de sectores de
disco.

Los sistemas de archivos definen características tales como los tipos de
archivos, las estructuras de los diferentes tipos de archivos, sus propiedades,
tamaño máximo de archivo, etc.

### Sistemas de Archivos Comunes

| Característica                 | ext4                                                     | ext3                           | NTFS                                           | FAT32                                                                                   | exFAT                                                        | APFS                              |
| ------------------------------ | -------------------------------------------------------- | ------------------------------ | ---------------------------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------ | --------------------------------- |
| **Sistema operativo**          | Linux                                                    | Linux                          | Windows                                        | Universal                                                                               | Universal                                                    | macOS                             |
| **Antigüedad**                 | 2008 (moderno)                                           | 2001 (moderno)                 | 1993 (moderno)                                 | 1996/1997 (FAT32)                                                                       | 2006 (moderno)                                               | 2017 (muy moderno)                |
| **Tamaño máximo de archivo**   | 16 TiB                                                   | 2 TiB                          | 16 EiB (teórico, 256 TB práctico)              | 4 GiB                                                                                   | 16 EiB                                                       | 8 EiB                             |
| **Tamaño máximo de partición** | 1 EiB                                                    | 16 TiB                         | 8 PiB (256 TB recomendado)                     | 2 TiB                                                                                   | 128 PiB                                                      | 8 EiB                             |
| **Journaling**                 | Sí                                                       | Sí                             | Sí                                             | No                                                                                      | No                                                           | Sí (metadatos, copy-on-write)     |
| **Permisos POSIX**             | Sí                                                       | Sí                             | Parcial                                        | No                                                                                      | No                                                           | Sí                                |
| **Control de acceso**          | Completo (permisos POSIX, ACL)                           | Completo (permisos POSIX, ACL) | Avanzado (ACL)                                 | Ninguno                                                                                 | Ninguno                                                      | Completo (permisos POSIX, ACL)    |
| **Encriptación nativa**        | Parcial (vía dm-crypt/LUKS, no integrada en el FS)       | Parcial (vía dm-crypt/LUKS)    | Sí (EFS/BitLocker)                             | No                                                                                      | No                                                           | Sí (FileVault)                    |
| **Compatibilidad Windows**     | Mediante terceros                                        | Mediante terceros              | Nativa                                         | Nativa                                                                                  | Sí (Windows 10+)                                             | No                                |
| **Compatibilidad Linux**       | Nativa                                                   | Nativa                         | Sí (lectura/escritura)                         | Nativa                                                                                  | Sí (con módulos modernos)                                    | No (soporte limitado de terceros) |
| **Compatibilidad macOS**       | Mediante terceros                                        | Mediante terceros              | Solo lectura (de forma nativa)                 | Lectura/escritura                                                                       | Sí                                                           | Nativa                            |
| **Mejor para**                 | Linux puro, servidores Linux, particiones de datos Linux | Linux _legacy_                 | Windows puro, discos compartidos Windows-Linux | Compatibilidad extrema con dispositivos de almacenamiento muy antiguos (no recomendado) | Memorias USB, tarjetas SD, discos portátiles multiplataforma | macOS puro, almacenamiento en Mac |

### Comandos para Visualizar los Sistemas de Archivos de cada Partición

Además del comando `parted -l`, existen más comandos que nos permiten visualizar
el sistema de archivos de cada partición.

#### `lsblk -f`

Extiende la salida de lsblk añadiendo el sistema de archivos, etiqueta, UUID y
espacio disponible/usado de cada partición:

```console
$ lsblk -f
NAME        FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
nvme0n1
├─nvme0n1p1 vfat   FAT32       AAAA-AAAA                             956.3M     6% /boot
├─nvme0n1p2
├─nvme0n1p3 ntfs         W11   1111111111111111
├─nvme0n1p4
├─nvme0n1p5 ext4   1.0         11111111-1111-1111-1111-111111111111  225.7G    18% /
├─nvme0n1p6 ext4   1.0         22222222-2222-2222-2222-222222222222  261.1G    28% /home
└─nvme0n1p7 swap   1           33333333-3333-3333-3333-333333333333                [SWAP]
```

#### `df -T`

Muestra el espacio en disco de los sistemas de archivos montados, incluyendo su
tipo, junto con el espacio usado y disponible:

```console
$ df -T
Filesystem     Type     1K-blocks      Used Available Use% Mounted on
/dev/nvme0n1p5 ext4     308521792  56135144 236641624  20% /
devtmpfs       devtmpfs   3891492         0   3891492   0% /dev
tmpfs          tmpfs      3998264    179520   3818744   5% /dev/shm
efivarfs       efivarfs       128        88        36  71% /sys/firmware/efi/efivars
tmpfs          tmpfs      1599308      8332   1590976   1% /run
none           tmpfs         1024         0      1024   0% /run/credentials/systemd-journald.service
none           tmpfs         1024         0      1024   0% /run/credentials/systemd-resolved.service
tmpfs          tmpfs      3998268     39276   3958992   1% /tmp
/dev/nvme0n1p6 ext4     411725224 116918640 273818680  30% /home
/dev/nvme0n1p1 vfat       1046512     67212    979300   7% /boot
tmpfs          tmpfs       799652        96    799556   1% /run/user/1000
```

#### `blkid`

Lista los identificadores de bajo nivel (UUID, PARTUUID, etiquetas y tipo de
sistema de archivos) de cada dispositivo de bloque:

```console
# blkid
/dev/nvme0n1p1: UUID="AAAA-AAAA" BLOCK_SIZE="512" TYPE="vfat" PARTUUID="00000000-0000-0000-0000-000000000001"
/dev/nvme0n1p3: LABEL="W11" BLOCK_SIZE="512" UUID="1111111111111111" TYPE="ntfs" PARTUUID="00000000-0000-0000-0000-000000000002"
/dev/nvme0n1p5: UUID="11111111-1111-1111-1111-111111111111" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="00000000-0000-0000-0000-000000000003"
/dev/nvme0n1p6: UUID="22222222-2222-2222-2222-222222222222" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="00000000-0000-0000-0000-000000000004"
/dev/nvme0n1p7: UUID="33333333-3333-3333-3333-333333333333" TYPE="swap" PARTUUID="00000000-0000-0000-0000-000000000005"
/dev/nvme0n1p4: PARTUUID="00000000-0000-0000-0000-000000000006"
/dev/nvme0n1p2: PARTUUID="00000000-0000-0000-0000-000000000007"
```

#### `file -s /dev/<partición>`

Inspecciona directamente el superbloque de una partición para identificar su
sistema de archivos y mostrar metadatos adicionales:

```console
# file -s /dev/nvme0n1p5
/dev/nvme0n1p5: Linux rev 1.0 ext4 filesystem data, UUID=11111111-1111-1111-1111-111111111111 (needs journal recovery) (extents) (64bit) (large files) (huge files)
```

## Conclusión

En retrospectiva, las unidades de almacenamiento primeramente deben de tener
instalado una tabla de particiones (MBR o GPT); esta tabla define y gestiona las
particiones dentro del dispositivo. Después sobre esta tabla se crean las
particiones (lógicas o virtuales). Una vez creada una partición, para que pueda
ser utilizada se le debe instalar un sistema de archivos (e.g., FAT32, exFAT,
NTFS, ext4), el cuál define los tipos de archivos, la estructura de los
archivos, entre otras características acerca de los archivos.

## Recursos Recomendados

- [Arch Linux Wiki ― Partitioning](https://wiki.archlinux.org/title/Partitioning)
- [Arch Linux Wiki ― File Systems](https://wiki.archlinux.org/title/File_systems)
- [Easeus ― MBR vs. GPT](https://www.easeus.com/partition-master/mbr-vs-gpt.html)

## Referencias

- Arch Linux Wiki (18 de febrero de 2026). _Partitioning_.
  <https://wiki.archlinux.org/title/Partitioning>

- Arch Linux Wiki (09 de enero de 2026). _File systems_.
  <https://wiki.archlinux.org/title/File_systems>

- Wikipedia (09 de enero de 2026). _Comparison of file systems_.
  <https://en.wikipedia.org/wiki/Comparison_of_file_systems>
