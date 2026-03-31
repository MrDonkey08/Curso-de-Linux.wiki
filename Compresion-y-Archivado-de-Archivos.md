# Compresión y Archivado de Archivos

## Tabla de Contenidos

<!--toc:start-->

- [Compresión de Archivos](#compresión-de-archivos)
  - [Compresión con `gzip`](#compresión-con-gzip)
    - [Qué es `gzip`](#qué-es-gzip)
    - [Sintaxis de `gzip`](#sintaxis-de-gzip)
    - [Comandos de `gzip`](#comandos-de-gzip)
  - [Compresión con `bzip2`](#compresión-con-bzip2)
    - [Qué es `bzip2`](#qué-es-bzip2)
    - [Sintaxis de `bzip2`](#sintaxis-de-bzip2)
    - [Comandos de `bzip2`](#comandos-de-bzip2)
  - [Compresión con `xz`](#compresión-con-xz)
    - [Qué es `xz`](#qué-es-xz)
    - [Sintaxis de `xz`](#sintaxis-de-xz)
    - [Comandos de `xz`](#comandos-de-xz)
  - [Más Utilidades de Compresión](#más-utilidades-de-compresión)
- [Archivado de Archivos](#archivado-de-archivos)
  - [Archivado con `tar`](#archivado-con-tar)
    - [Qué es `tar`](#qué-es-tar)
    - [Sintaxis de `tar`](#sintaxis-de-tar)
    - [Comandos de Archivado de `tar`](#comandos-de-archivado-de-tar)
      - [Opciones Adicionales de `tar`](#opciones-adicionales-de-tar)
    - [Comandos de Archivado y Compresión de `tar`](#comandos-de-archivado-y-compresión-de-tar)
      - [Opciones de Compresión de `tar`](#opciones-de-compresión-de-tar)
- [Archivado y Compresión](#archivado-y-compresión)
  - [Archivado y Compresión con `zip`](#archivado-y-compresión-con-zip)
    - [Qué es `zip`](#qué-es-zip)
    - [Sintaxis de `zip`](#sintaxis-de-zip)
    - [Comandos de `zip`](#comandos-de-zip)
    - [Comandos de `unzip`](#comandos-de-unzip)
  - [Archivado y Compresión con `7-Zip`](#archivado-y-compresión-con-7-zip)
    - [Qué es `7-Zip`](#qué-es-7-zip)
    - [Sintaxis de `7-Zip`](#sintaxis-de-7-zip)
    - [Comandos de `7-Zip`](#comandos-de-7-zip)
  - [Archivado y Compresión con `rar`](#archivado-y-compresión-con-rar)
    - [Qué es `rar`](#qué-es-rar)
    - [Sintaxis de `rar`](#sintaxis-de-rar)
    - [Comandos de `rar`](#comandos-de-rar)
- [Resumen](#resumen)
  - [Comparación de Formatos de Compresión](#comparación-de-formatos-de-compresión)
- [Conclusión](#conclusión)
- [Referencias](#referencias)
<!--toc:end-->

## Compresión de Archivos

La **compresión de archivos** consiste en convertir un archivo en uno más
pequeño al eliminar datos redundantes. Estos datos son reestructurados de tal
manera que ocupan menos espacio. Sin embargo, estos archivos comprimidos no
pueden ser utilizados como sus versiones originales, sino que solo sirven como
**archivos de respaldo**. Si se requiere utilizar el archivo original, es
necesario descomprimir el archivo.

> [!IMPORTANT]
>
> En archivos pequeños, la compresión suele ser pequeña, pero en archivos
> grandes, suele ser significativa.

> [!TIP]
>
> **Evita sobrecomprimir:** al comprimir archivos binarios (e.g., archivos
> multimedia) con utilidades como `gzip`, puedes estar comprimiendo un archivo
> que ya viene comprimido (optimizado), lo cual puede resultar incluso en un
> archivo más grande que el original, por ejemplo:
>
> ```console
> admin@server:~$ gzip imagen.jpg
> ```
>
> Si quieres reducir el espacio de archivos binarios, mejor utiliza utilidades
> de optimización específicas. Estas reducen el tamaño aplicando técnicas como
> eliminación de redundancia y metadatos, sin cambiar el formato del archivo.

### Compresión con `gzip`

#### Qué es `gzip`

GNU zip (**gzip**) es una utilidad de compresión que reduce el tamaño de los
archivos seleccionados.

Los archivos comprimidos con **gzip** comúnmente tienen la extensión `.gz`.

#### Sintaxis de `gzip`

**gzip** \[ opciones \] \{ archivo ... \}

#### Comandos de `gzip`

| Comando                                           | Descripción                                                                                | Ejemplo                                                |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| **gzip** archivo...                               | Comprime archivos en formato **GZIP**, reemplazando el archivo original.                   | `gzip documento.txt`                                   |
| **gzip** _-d_ archivo...<br>**gunzip** archivo... | Descomprime archivos en formato **GZIP**.                                                  | `gzip -d documento.txt.gz`                             |
| **gzip** _-\#_ archivo...                         | Comprime con nivel específico (1-9). Predeterminado: 6.                                    | `gzip -9 documento.txt`                                |
| **gzip** _-\-fast_ archivo...                     | Comprime con el nivel más rápido (equivalente a `-1`).                                     | `gzip --fast documento.txt`                            |
| **gzip** _-\-best_ archivo...                     | Comprime con el nivel más alto (equivalente a `-9`).                                       | `gzip --best documento.txt`                            |
| **gzip** _-k_ archivo...                          | Conserva el archivo original tras la compresión.                                           | `gzip -k documento.txt`                                |
| **gzip** _-r_ directorio                          | Comprime recursivamente todos los archivos en el directorio especificado.                  | `gzip -r /home/user/docs`                              |
| **gzip** _-t_ archivo...                          | Verifica la integridad de los archivos comprimidos.                                        | `gzip -t documento.txt.gz`                             |
| **gzip** _-l_ archivo...                          | Lista información sobre los archivos comprimidos.                                          | `gzip -l documento.txt.gz`                             |
| **gzip** _-v_ archivo...                          | Muestra el nombre y el porcentaje de reducción de cada archivo comprimido o descomprimido. | `gzip -dv documento.tar.gz`<br>`gzip -v documento.txt` |

### Compresión con `bzip2`

#### Qué es `bzip2`

**bzip2** es una utilidad de compresión de código abierto que reduce el tamaño
de los archivos utilizando el algoritmo Burrows-Wheeler (BWT) junto con la
codificación Huffman. Generalmente ofrece una mayor tasa de compresión que
`gzip`, aunque es más lenta.

Los archivos comprimidos con **bzip2** comúnmente tienen la extensión `.bz2`.

#### Sintaxis de `bzip2`

**bzip2** \[ opciones \] \{ archivo ... \}

#### Comandos de `bzip2`

| Comando                                             | Descripción                                                                                           | Ejemplo                                               |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| **bzip2** archivo...                                | Comprime archivos en formato **BZIP2**, reemplazando el archivo original.                             | `bzip2 archivo.log`                                   |
| **bzip2** _-d_ archivo...<br>**bunzip2** archivo... | Descomprime archivos en formato **BZIP2**.                                                            | `bzip2 -d archivo.log.bz2`                            |
| **bzip2** _-\#_ archivo...                          | Comprime con nivel específico (1-9). Predeterminado: 9.                                               | `bzip2 -1 archivo.log`                                |
| **bzip2** _-\-fast_ archivo...                      | Comprime con el nivel más rápido (equivalente a `-1`).                                                | `bzip2 --fast archivo.log`                            |
| **bzip2** _-\-best_ archivo...                      | Comprime con el nivel más alto (equivalente a `-9`).                                                  | `bzip2 --best archivo.log`                            |
| **bzip2** _-k_ archivo...                           | Conserva el archivo original tras la compresión.                                                      | `bzip2 -k archivo.log`                                |
| **bzip2** _-t_ archivo...                           | Verifica la integridad de los archivos comprimidos.                                                   | `bzip2 -t archivo.log.bz2`                            |
| **bzip2** _-v_ archivo...                           | Muestra el ratio de compresión de cada archivo procesado. Repetir la opción incrementa la verbosidad. | `bzip2 -dv archivo.log.bz2`<br>`bzip2 -v archivo.log` |

> [!NOTE]
>
> `bzip2` no cuenta con opciones `-l` ni `-r` equivalentes a las de `gzip`. Para
> listar el contenido de un archivo comprimido con `bzip2`, se utiliza
> `tar -tjf` en combinación. Para compresión recursiva, se puede combinar con
> `find` (e.g., `find . -type f -exec bzip2 {} \;`).

### Compresión con `xz`

#### Qué es `xz`

**xz** es una utilidad de compresión de propósito general que utiliza el
algoritmo LZMA2. Ofrece la mayor tasa de compresión entre las utilidades
comunes, a costa de mayor tiempo de procesamiento y uso de memoria. Es el
formato estándar para la distribución de código fuente en muchos proyectos de
software libre (e.g., el kernel de Linux).

Los archivos comprimidos con **xz** comúnmente tienen la extensión `.xz`.

#### Sintaxis de `xz`

**xz** \[ opciones \] \{ archivo ... \}

#### Comandos de `xz`

| Comando                                       | Descripción                                                               | Ejemplo                                          |
| --------------------------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------ |
| **xz** archivo...                             | Comprime archivos en formato **XZ**, reemplazando el archivo original.    | `xz database.sql`                                |
| **xz** _-d_ archivo...<br>**unxz** archivo... | Descomprime archivos en formato **XZ**.                                   | `xz -d database.sql.xz`                          |
| **xz** _-\#_ archivo...                       | Comprime con nivel específico (0-9). Predeterminado: 6.                   | `xz -9 database.sql`                             |
| **xz** _-\-fast_ archivo...                   | Comprime con el nivel más rápido (equivalente a `-0`).                    | `xz --fast database.sql`                         |
| **xz** _-\-best_ archivo...                   | Comprime con el nivel más alto (equivalente a `-9`).                      | `xz --best database.sql`                         |
| **xz** _-k_ archivo...                        | Conserva el archivo original tras la compresión.                          | `xz -k database.sql`                             |
| **xz** _-t_ archivo...                        | Verifica la integridad de los archivos comprimidos.                       | `xz -t database.sql.xz`                          |
| **xz** _-l_ archivo...                        | Lista información sobre los archivos comprimidos.                         | `xz -l database.sql.xz`                          |
| **xz** _-v_ archivo...                        | Muestra el nombre y el porcentaje de reducción de cada archivo procesado. | `xz -dv database.sql.xz`<br>`xz -v database.sql` |

> [!NOTE]
>
> `xz` no cuenta con una opción `-r` equivalente a la de `gzip`. Para compresión
> recursiva, se puede combinar con `find` (e.g.,
> `find . -type f -exec xz {} \;`).

### Más Utilidades de Compresión

| Comando                    | Descripción                                                        | Ejemplo                       |
| -------------------------- | ------------------------------------------------------------------ | ----------------------------- |
| **pigz** archivo...        | Comprime archivos en formato GZIP de forma paralela (más rápida).  | `pigz -9 database.sql`        |
| **pigz** _-d_ archivo...   | Descomprime archivos en formato pigz/gzip.                         | `pigz -d database.sql.gz`     |
| **pigz** _-k_ archivo...   | Conserva el archivo original tras la compresión.                   | `pigz -k database.sql`        |
| **pbzip2** archivo...      | Comprime archivos en formato BZIP2 de forma paralela (más rápida). | `pbzip2 -9 largefile.txt`     |
| **pbzip2** _-d_ archivo... | Descomprime archivos en formato pbzip2/bzip2.                      | `pbzip2 -d largefile.txt.bz2` |
| **pbzip2** _-k_ archivo... | Conserva el archivo original tras la compresión.                   | `pbzip2 -k largefile.txt`     |
| **compress** archivo...    | Comprime archivos en formato `.Z` utilizando el algoritmo LZW.     | `compress datos.txt`          |
| **uncompress** archivo...  | Descomprime archivos en formato `.Z`.                              | `uncompress datos.txt.Z`      |
| **lzop** archivo...        | Comprime archivos utilizando el algoritmo LZO (alta velocidad).    | `lzop -9 video.mp4`           |
| **lz4** archivo...         | Comprime archivos con LZ4 (compresión ultrarrápida).               | `lz4 archivo.bin`             |
| **zstd** archivo...        | Comprime archivos con Zstandard (balance entre velocidad y ratio). | `zstd -19 backup.img`         |

## Archivado de Archivos

El **archivado de archivos** consiste en empaquetar una serie de archivos y
directorios dentro de un único archivo. El archivado por sí solo no comprime los
archivos. Al desempaquetar el archivo, se recuperan los archivos originales.

### Archivado con `tar`

#### Qué es `tar`

La utilidad **GNU tar** o simplemente **tar** es una utilidad de archivado
(_archiving_) que permite crear y operar con archivos (_archives_) en formato
TAR. Un archivo TAR frecuentemente tiene la extensión `.tar`.

La utilidad **tar** se puede integrar con utilidades de compresión para
comprimir archivos TAR o desempaquetar archivos TAR comprimidos (e.g., GZIP).

> [!NOTE]
>
> **tar** proviene de _Tape ARchive_. Por muchos años, los respaldos se solían
> mantener en _tapes_ (cintas) debido a que eran menos costosos que otros tipos
> de almacenamiento.

#### Sintaxis de `tar`

**tar** \{ A|c|d|r|t|u|x \} \[ opciones \] \{ archivo-tar \} \{
archivo\|directorio ...\}

Donde `archivo-tar` puede ser un archivo TAR comprimido en otro formato, por
ejemplo GZIP (e.g., `archivo.tar.gz`).

> [!NOTE]
>
> Por razones de compatibilidad históricas, **tar** es una de las utilidades que
> pueden aceptar algunas opciones sin el guión `-`. Los siguientes comandos son
> equivalentes:
>
> ```console
> admin@server:~$ tar -cf archivo.tar archivo1 carpeta1
> admin@server:~$ tar cf archivo.tar archivo1 carpeta1
> ```

#### Comandos de Archivado de `tar`

| Comando                                       | Descripción                                                      | Ejemplo                                  |
| --------------------------------------------- | ---------------------------------------------------------------- | ---------------------------------------- |
| **tar** _-cf_ archivo.tar archivo...          | Crea un archivo TAR.                                             | `tar -cf backup.tar Documents/`          |
| **tar** _-xf_ archivo.tar                     | Extrae todos los archivos de un archivo TAR.                     | `tar -xf backup.tar`                     |
| **tar** _-xf_ archivo.tar archivo...          | Extrae archivos específicos de un archivo TAR.                   | `tar -xf backup.tar file1.txt`           |
| **tar** _-xf_ archivo.tar _-C_ directorio     | Extrae el contenido en el directorio especificado.               | `tar -xf backup.tar -C /tmp/`            |
| **tar** _-tf_ archivo.tar                     | Lista el contenido del archivo TAR.                              | `tar -tf backup.tar`                     |
| **tar** _-rf_ archivo.tar archivo...          | Añade archivos a un archivo TAR existente.                       | `tar -rf backup.tar newfile.txt`         |
| **tar** _-uf_ archivo.tar archivo...          | Actualiza archivos en el archivo TAR.                            | `tar -uf backup.tar Documents/`          |
| **tar** _-df_ archivo.tar                     | Compara el contenido del archivo TAR con el sistema de archivos. | `tar -df backup.tar`                     |
| **tar** _-\-delete -f_ archivo.tar archivo... | Elimina archivos del archivo TAR.                                | `tar --delete -f backup.tar oldfile.txt` |

##### Opciones Adicionales de `tar`

| Opción         | Descripción                                               | Ejemplo                                           |
| -------------- | --------------------------------------------------------- | ------------------------------------------------- |
| _-v_           | Activa el modo verboso (muestra los archivos procesados). | `tar -cvf backup.tar Documents/`                  |
| _-p_           | Conserva los permisos originales de los archivos.         | `tar -cpf backup.tar /etc/`                       |
| _-\-exclude_   | Excluye los archivos o patrones especificados.            | `tar -cf backup.tar --exclude='*.tmp' Documents/` |
| _-\-wildcards_ | Permite el uso de comodines al extraer archivos.          | `tar -xf backup.tar --wildcards '*.txt'`          |

#### Comandos de Archivado y Compresión de `tar`

| Comando                                                | Descripción                                                  | Ejemplo                                    |
| ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------ |
| **tar** _-czf_ archivo.tar.gz archivo...               | Crea un archivo TAR y lo comprime con `gzip`.                | `tar -czf proyecto.tar.gz src/`            |
| **tar** _-cjf_ archivo.tar.bz2 archivo...              | Crea un archivo TAR y lo comprime con `bzip2`.               | `tar -cjf proyecto.tar.bz2 src/`           |
| **tar** _-cJf_ archivo.tar.xz archivo...               | Crea un archivo TAR y lo comprime con `xz`.                  | `tar -cJf proyecto.tar.xz src/`            |
| **tar** _-xzf_ archivo.tar.gz                          | Extrae un archivo TAR comprimido con `gzip`.                 | `tar -xzf proyecto.tar.gz`                 |
| **tar** _-xjf_ archivo.tar.bz2                         | Extrae un archivo TAR comprimido con `bzip2`.                | `tar -xjf proyecto.tar.bz2`                |
| **tar** _-xJf_ archivo.tar.xz                          | Extrae un archivo TAR comprimido con `xz`.                   | `tar -xJf proyecto.tar.xz`                 |
| **tar** _-tzf_ archivo.tar.gz                          | Lista el contenido de un archivo TAR comprimido con `gzip`.  | `tar -tzf proyecto.tar.gz`                 |
| **tar** _-tjf_ archivo.tar.bz2                         | Lista el contenido de un archivo TAR comprimido con `bzip2`. | `tar -tjf proyecto.tar.bz2`                |
| **tar** _-tJf_ archivo.tar.xz                          | Lista el contenido de un archivo TAR comprimido con `xz`.    | `tar -tJf proyecto.tar.xz`                 |
| **tar** _-I_ "gzip -9" _-cf_ archivo.tar.gz archivo... | Crea un archivo TAR y lo comprime con `gzip` en nivel 9.     | `tar -I "gzip -9" -cf backup.tar.gz /etc/` |
| **tar** _-I_ pigz _-cf_ archivo.tar.gz archivo...      | Crea un archivo TAR y lo comprime con `pigz` (paralelo).     | `tar -I pigz -cf backup.tar.gz Documents/` |
| **tar** _-I_ pbzip2 _-cf_ archivo.tar.bz2 archivo...   | Crea un archivo TAR y lo comprime con `pbzip2` (paralelo).   | `tar -I pbzip2 -cf backup.tar.bz2 src/`    |

##### Opciones de Compresión de `tar`

| Opción                                  | Descripción                                                               |
| --------------------------------------- | ------------------------------------------------------------------------- |
| _-a_, _-\-auto-compress_                | Determina la utilidad de compresión a partir de la extensión del archivo. |
| _-I_, _-\-use-compress-program=COMMAND_ | Filtra los datos a través de la utilidad especificada en `COMMAND`.       |
| _-j_, _-\-bzip2_                        | Filtra el archivo a través de `bzip2`.                                    |
| _-J_, _-\-xz_                           | Filtra el archivo a través de `xz`.                                       |
| _-\-lzip_                               | Filtra el archivo a través de `lzip`.                                     |
| _-\-lzma_                               | Filtra el archivo a través de `lzma`.                                     |
| _-\-lzop_                               | Filtra el archivo a través de `lzop`.                                     |
| _-z_, _-\-gzip_                         | Filtra el archivo a través de `gzip`.                                     |
| _-Z_, _-\-compress_                     | Filtra el archivo a través de `compress`.                                 |
| _-\-zstd_                               | Filtra el archivo a través de `zstd`.                                     |

## Archivado y Compresión

> [!NOTE]
>
> Respecto a la utilidad `tar`, véase la sección:
> [Comandos de Archivado y Compresión de `tar`](#comandos-de-archivado-y-compresión-de-tar)

### Archivado y Compresión con `zip`

#### Qué es `zip`

La utilidad **zip** es una utilidad de archivado (_archiving_) con compresión
integrada que permite crear y operar con archivos (_archives_) en formato ZIP.
Un archivo ZIP frecuentemente tiene la extensión `.zip`.

#### Sintaxis de `zip`

**zip** \[ opciones \] \{ archivo-zip \} \{ archivo\|directorio ... \}

#### Comandos de `zip`

| Comando                              | Descripción                                                 | Ejemplo                       |
| ------------------------------------ | ----------------------------------------------------------- | ----------------------------- |
| **zip** archivo.zip archivo...       | Crea un archivo ZIP con los archivos especificados.         | `zip docs.zip *.txt`          |
| **zip** _-r_ archivo.zip directorio/ | Crea un archivo ZIP de forma recursiva desde un directorio. | `zip -r proyecto.zip src/`    |
| **zip** _-\#_ archivo.zip archivo... | Comprime con nivel específico (0-9).                        | `zip -9 docs.zip *.txt`       |
| **zip** _-e_ archivo.zip archivo...  | Crea un archivo ZIP protegido con contraseña.               | `zip -e secure.zip datos.txt` |
| **zip** _-u_ archivo.zip archivo...  | Actualiza archivos en el archivo ZIP.                       | `zip -u docs.zip nuevo.txt`   |
| **zip** _-d_ archivo.zip archivo...  | Elimina archivos del archivo ZIP.                           | `zip -d docs.zip viejo.txt`   |

#### Comandos de `unzip`

| Comando                               | Descripción                                        | Ejemplo                     |
| ------------------------------------- | -------------------------------------------------- | --------------------------- |
| **unzip** archivo.zip                 | Extrae todos los archivos del archivo ZIP.         | `unzip proyecto.zip`        |
| **unzip** archivo.zip archivo...      | Extrae archivos específicos del archivo ZIP.       | `unzip docs.zip readme.txt` |
| **unzip** _-d_ directorio archivo.zip | Extrae el contenido en el directorio especificado. | `unzip -d /tmp/ docs.zip`   |
| **unzip** _-l_ archivo.zip            | Lista el contenido del archivo ZIP sin extraer.    | `unzip -l proyecto.zip`     |
| **unzip** _-t_ archivo.zip            | Verifica la integridad del archivo ZIP.            | `unzip -t proyecto.zip`     |

### Archivado y Compresión con `7-Zip`

#### Qué es `7-Zip`

**7-Zip** (invocado como `7z` en Linux) es una utilidad de archivado con
compresión integrada de código abierto. Soporta múltiples formatos tanto para
creación (e.g., `.7z`, `.zip`, `.tar`) como para extracción (e.g., `.rar`,
`.gz`, `.iso`). Su formato nativo `.7z` utiliza el algoritmo LZMA/LZMA2 y ofrece
una de las mayores tasas de compresión disponibles.

#### Sintaxis de `7-Zip`

**7z** \{ a|d|e|l|t|u|x \} \{ archivo.7z \} \[ archivo\|directorio ... \] \[
opciones \]

#### Comandos de `7-Zip`

| Comando                                | Descripción                                                         | Ejemplo                       |
| -------------------------------------- | ------------------------------------------------------------------- | ----------------------------- |
| **7z a** archivo.7z archivo...         | Crea un archivo 7Z con los archivos especificados.                  | `7z a backup.7z *.txt`        |
| **7z a** _-r_ archivo.7z directorio/   | Crea un archivo 7Z de forma recursiva desde un directorio.          | `7z a -r proyecto.7z src/`    |
| **7z a** _-mx_=# archivo.7z archivo... | Comprime con nivel específico (0-9).                                | `7z a -mx=9 docs.7z *.pdf`    |
| **7z a** _-p_ archivo.7z archivo...    | Crea un archivo 7Z protegido con contraseña.                        | `7z a -p secure.7z datos.txt` |
| **7z a** _-t_ formato archivo...       | Crea un archivo en el formato especificado.                         | `7z a -tzip docs.zip *.txt`   |
| **7z x** archivo.7z                    | Extrae todos los archivos conservando la estructura de directorios. | `7z x proyecto.7z`            |
| **7z e** archivo.7z                    | Extrae todos los archivos en el directorio actual.                  | `7z e backup.7z`              |
| **7z x** archivo.7z _-o_ directorio    | Extrae el contenido en el directorio especificado.                  | `7z x backup.7z -o/tmp/`      |
| **7z l** archivo.7z                    | Lista el contenido del archivo 7Z.                                  | `7z l proyecto.7z`            |
| **7z t** archivo.7z                    | Verifica la integridad del archivo 7Z.                              | `7z t backup.7z`              |
| **7z u** archivo.7z archivo...         | Actualiza archivos en el archivo 7Z.                                | `7z u docs.7z nuevo.txt`      |
| **7z d** archivo.7z archivo...         | Elimina archivos del archivo 7Z.                                    | `7z d docs.7z viejo.txt`      |

### Archivado y Compresión con `rar`

#### Qué es `rar`

**RAR** (_Roshal ARchive_) es un formato de archivado con compresión propietario
desarrollado por Eugene Roshal. En Linux, se distribuyen dos utilidades: `rar`
(creación y extracción, requiere licencia comercial) y `unrar` (solo extracción,
versión libre). Utiliza su propio algoritmo de compresión y soporta
funcionalidades como archivos multi-volumen y recuperación de datos ante
corrupción.

#### Sintaxis de `rar`

**rar** \{ a|d|e|l|t|u|x \} \[ opciones \] \{ archivo.rar \} \[
archivo\|directorio ... \]

#### Comandos de `rar`

| Comando                                          | Descripción                                                         | Ejemplo                          |
| ------------------------------------------------ | ------------------------------------------------------------------- | -------------------------------- |
| **rar a** archivo.rar archivo...                 | Crea un archivo RAR con los archivos especificados.                 | `rar a backup.rar *.txt`         |
| **rar a** _-r_ archivo.rar directorio/           | Crea un archivo RAR de forma recursiva desde un directorio.         | `rar a -r proyecto.rar src/`     |
| **rar a** _-m_# archivo.rar archivo...           | Comprime con nivel específico (0-5).                                | `rar a -m5 docs.rar *.pdf`       |
| **rar a** _-hp_ archivo.rar archivo...           | Crea un archivo RAR protegido con contraseña.                       | `rar a -hp secure.rar datos.txt` |
| **rar x** archivo.rar<br>**unrar x** archivo.rar | Extrae todos los archivos conservando la estructura de directorios. | `rar x proyecto.rar`             |
| **rar e** archivo.rar<br>**unrar e** archivo.rar | Extrae todos los archivos en el directorio actual.                  | `rar e backup.rar`               |
| **rar x** archivo.rar directorio/                | Extrae el contenido en el directorio especificado.                  | `rar x backup.rar /tmp/`         |
| **rar l** archivo.rar<br>**unrar l** archivo.rar | Lista el contenido del archivo RAR.                                 | `rar l proyecto.rar`             |
| **rar t** archivo.rar<br>**unrar t** archivo.rar | Verifica la integridad del archivo RAR.                             | `rar t backup.rar`               |
| **rar u** archivo.rar archivo...                 | Actualiza archivos en el archivo RAR.                               | `rar u docs.rar nuevo.txt`       |
| **rar d** archivo.rar archivo...                 | Elimina archivos del archivo RAR.                                   | `rar d docs.rar viejo.txt`       |

> [!NOTE]
>
> `unrar` es la versión libre para extraer archivos RAR, mientras que `rar`
> requiere licencia comercial para crear archivos.

## Resumen

### Comparación de Formatos de Compresión

| Formato    | Velocidad  | Ratio     | Uso recomendado                       |
| ---------- | ---------- | --------- | ------------------------------------- |
| **gzip**   | Rápida     | Bueno     | Uso general, compatibilidad           |
| **pigz**   | Muy rápida | Bueno     | gzip paralelo, sistemas multi-núcleo  |
| **bzip2**  | Lenta      | Mejor     | Archivos grandes, mejor compresión    |
| **pbzip2** | Rápida     | Mejor     | bzip2 paralelo, sistemas multi-núcleo |
| **xz**     | Muy lenta  | Excelente | Distribución de software              |
| **lz4**    | Muy rápida | Regular   | Compresión en tiempo real             |
| **zstd**   | Rápida     | Muy bueno | Balance moderno velocidad/ratio       |
| **7z**     | Lenta      | Excelente | Máxima compresión, múltiples formatos |
| **rar**    | Media      | Muy bueno | Archivos multimedia, recuperación     |
| **zip**    | Rápida     | Bueno     | Compatibilidad universal              |

## Conclusión

En Linux existen múltiples utilidades de archivado y compresión. Es poco
probable que sea necesario utilizar todas las mencionadas anteriormente. Las más
recomendadas para aprender son `tar`, `gzip`, `bzip2` y `xz`, ya que
corresponden a los formatos más extendidos en entornos Linux.

Utilidades como `7z`, `rar` y `zip` son más comunes en entornos Windows. En
Linux, generalmente se utilizan al trabajar con archivos descargados en dichos
formatos, dado que los programas de Windows no suelen incluir soporte nativo
para formatos como `gzip`, `bzip2` o `xz`.

No es necesario memorizar cada comando y sus opciones. Se recomienda aprender
las opciones esenciales y consultar la documentación oficial (e.g., `-h`,
`--help`, _man pages_) cuando sea necesario.

## Referencias

- GoalKicker (s.f.). Chapter 8: File Compression with 'tar' command. _Linux
  Notes for Professionals_ (pp. 30-31). <https://goalkicker.com/LinuxBook>

- Shotts, W. (2019). Archiving and Backup. _The Linux Command Line_ (2nd ed.,
  pp. 209-223). No Starch Press.

- Akamai (s.f.). _gzip Command_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/ggSx5/gzip-command>

- Akamai (s.f.). _tar Command_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/SJqPO/tar-command>

- Akamai (s.f.). _unzip Command_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/IRqxZ/unzip-command>
