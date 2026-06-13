# `umask`: Permisos Predeterminados de Archivos

## Tabla de Contenidos

<!--toc:start-->

- [Qué es `umask`](#qué-es-umask)
- [Definición del _File Mode_ Predeterminado](#definición-del-file-mode-predeterminado)
  - [Cálculo del _File Mode_ Predeterminado por Resta](#cálculo-del-file-mode-predeterminado-por-resta)
  - [Ejemplos de Cálculo del _File Mode_ Predeterminado](#ejemplos-de-cálculo-del-file-mode-predeterminado)
    - [Ejemplo 1: _Mode Mask_ `0022`](#ejemplo-1-mode-mask-0022)
    - [Ejemplo 2: _Mode Mask_ `0027`](#ejemplo-2-mode-mask-0027)
    - [Ejemplo 3: _Mode Mask_ `0077`](#ejemplo-3-mode-mask-0077)
- [Mostrar el Valor Actual del _Mode Mask_](#mostrar-el-valor-actual-del-mode-mask)
- [Establecer el Valor del _Mode Mask_](#establecer-el-valor-del-mode-mask)
  - [Establecer el Valor Actual del _Mode Mask_](#establecer-el-valor-actual-del-mode-mask)
  - [Establecer el Valor Predeterminado del _Mode Mask_](#establecer-el-valor-predeterminado-del-mode-mask)
    - [A Nivel Sistema](#a-nivel-sistema)
    - [A Nivel Usuario](#a-nivel-usuario)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Qué es `umask`

`umask` es una utilidad usada para controlar el _file-creation mode mask_
(máscara del modo de creación de archivos), el cual determina el _file mode_
(permisos) predeterminado para los archivos nuevos.

> [!NOTE]
>
> El comportamiento de esta utilidad está estandarizado por POSIX y se describe
> en el
> [Manual de programador POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/umask.html).
> Debido a que esta utilidad afecta al entorno de ejecución actual del shell,
> usualmente se implementa como un comando _built-in_ (integrado) en los shells.

## Definición del _File Mode_ Predeterminado

En sistemas Unix y Unix-like (e.g., Linux), los **permisos base** para archivos
nuevos son `666`, y para directorios nuevos son `777`. Estos valores, en
conjunto con el _file-creation mode mask_, definen el _file mode_ predeterminado
para los archivos y directorios nuevos.

El **_file-creation mode mask_** es un número octal de 4 dígitos que define los
permisos a remover de los permisos base, produciendo el _file mode_
predeterminado para los archivos nuevos.

Por definición, el _file mode_ predeterminado (`R`) se obtiene aplicando la
operación AND bit a bit (_bitwise conjunction_) entre los permisos base (`D`) y
el complemento del _file-creation mode mask_ (`M`):

$$
R = D \ \mathbin{\And} \ (\sim M)
$$

### Cálculo del _File Mode_ Predeterminado por Resta

Una manera más sencilla para obtener el _file mode_ predeterminado (`R`) es
restarle el _mode mask_ a los permisos base (`D`):

$$
R = D - M
$$

> [!IMPORTANT]
>
> Cuando la resta de dos dígitos dé como resultado un número negativo, lo
> interpretamos como si hubiera dado cero.

### Ejemplos de Cálculo del _File Mode_ Predeterminado

#### Ejemplo 1: _Mode Mask_ `0022`

Primero calculamos el _file mode_ predeterminado para los nuevos archivos:

```text
Cálculo por Definición     Cálculo por Resta
666  0b110_110_110  (D)    666 0b110_110_110   (D)
755  0b111_101_101  (¬M)   022 0b000_010_010   (M)
644  0b110_100_100  (R)    644 0b110_100_100   (R)
```

Ahora calculamos el _file mode_ predeterminado para los nuevos directorios:

```text
Cálculo por Definición     Cálculo por Resta
777  0b111_111_111  (D)    777 0b111_111_111  (D)
755  0b111_101_101  (¬M)   022 0b000_010_010  (M)
755  0b111_101_101  (R)    755 0b111_101_101  (R)
```

#### Ejemplo 2: _Mode Mask_ `0027`

Primero calculamos el _file mode_ predeterminado para los nuevos archivos:

```text
Cálculo por Definición      Cálculo por Resta
666  0b110_110_110   (D)    666 0b110_110_110  (D)
750  0b111_101_000   (¬M)   027 0b000_010_111  (M)
640  0b110_100_000   (R)    640 0b110_100_000  (R)
```

Ahora calculamos el _file mode_ predeterminado para los nuevos directorios:

```text
Cálculo por Definición      Cálculo por Resta
777  0b111_111_111   (D)    777 0b111_111_111  (D)
750  0b111_101_000   (¬M)   027 0b000_010_111  (M)
750  0b111_101_000   (R)    750 0b111_101_000  (R)
```

#### Ejemplo 3: _Mode Mask_ `0077`

Primero calculamos el _file mode_ predeterminado para los nuevos archivos:

```text
Cálculo por Definición      Cálculo por Resta
666  0b110_110_110   (D)    666 0b110_110_110  (D)
700  0b111_000_000   (¬M)   077 0b000_111_111  (M)
600  0b110_000_000   (R)    600 0b110_000_000  (R)
```

Ahora calculamos el _file mode_ predeterminado para los nuevos directorios:

```text
Cálculo por Definición      Cálculo por Resta
777  0b111_111_111   (D)    777 0b111_111_111  (D)
700  0b111_000_000   (¬M)   077 0b000_111_111  (M)
700  0b111_000_000   (R)    700 0b111_000_000  (R)
```

## Mostrar el Valor Actual del _Mode Mask_

Para mostrar el _mode mask_ actual, simplemente ejecuta el comando `umask`. El
formato del _output_ predeterminado depende de la implementación, pero
usualmente es octal:

```console
$ umask
0022
```

Para mostrar el _mode mask_ actual en modo simbólico, se puede usar la opción
`-S` (estandarizada por POSIX). Esta opción muestra el _file mode_ resultante
tomando `777` como permisos base (`D`):

```console
$ umask -S
u=rwx,g=rx,o=rx
```

## Establecer el Valor del _Mode Mask_

### Establecer el Valor Actual del _Mode Mask_

Para establecer el _mode mask_ actual, se puede utilizar el comando `umask`:

```bash
umask 027
```

### Establecer el Valor Predeterminado del _Mode Mask_

#### A Nivel Sistema

El valor predeterminado del _mode mask_ puede establecerse agregando el comando
`umask` (e.g., `umask 027`) en archivos de configuración globales del shell,
tales como `/etc/profile` o un archivo dentro de `/etc/profile.d/` (e.g.,
`/etc/profile.d/umask.sh`). Para un shell específico, puede agregarse en su
archivo de configuración global correspondiente (e.g., `/etc/bash.bashrc`).

La mayoría de las distribuciones de Linux establecen `022` como valor
predeterminado del _mode mask_ en `/etc/login.defs`:

```text
UMASK        022
```

#### A Nivel Usuario

El valor predeterminado del _mode mask_ para un usuario puede establecerse
agregando el comando `umask` (e.g., `umask 077`) en el archivo `.profile` o,
para un shell específico, en alguno de sus archivos de configuración
correspondientes (e.g., `.bashrc`, `.zshrc`).

## Recursos Recomendados

- [Manual de programador POSIX](https://pubs.opengroup.org/onlinepubs/9799919799/utilities/umask.html)
- [umask(1p)](https://manned.org/man/umask.1p)
- [027 umask — a compromise between security and simplicity](https://blogs.gentoo.org/mgorny/2011/10/18/027-umask-a-compromise-between-security-and-simplicity/)

## Referencias

- Arch Linux Wiki (05 de abril de 2026). _umask_.
  <https://wiki.archlinux.org/title/Umask>
