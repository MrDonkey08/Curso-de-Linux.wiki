# Compresión y Archivado de Archivos

## Tabla de Contenidos

<!-- toc -->

- [Compresión de Archivos](#compresion-de-archivos)
  - [Compresión con `gzip`](#compresion-con-gzip)
  - [Compresión con `bzip2`](#compresion-con-bzip2)
  - [Compresión con `xz`](#compresion-con-xz)
  - [Más Útilidades de Compresión](#mas-utilidades-de-compresion)
- [Archivado/Empaquetado de Archivos](#archivadoempaquetado-de-archivos)
  - [Archivado con `tar`](#archivado-con-tar)
  - [Opciones Adicionales de `tar`](#opciones-adicionales-de-tar)
- [Archivado y Compresión](#archivado-y-compresion)
  - [Archivado y Compresión con tar](#archivado-y-compresion-con-tar)
    - [Opciones de Compresión](#opciones-de-compresion)
  - [Archivado y Compresión con `zip`](#archivado-y-compresion-con-zip)
  - [Archivado y Compresión con `7zip`](#archivado-y-compresion-con-7zip)
  - [Archivado y Compresión con `rar`](#archivado-y-compresion-con-rar)
- [Resumen](#resumen)
  - [Comparación de Formatos de compresión](#comparacion-de-formatos-de-compresion)
- [Conclusión](#conclusion)
- [Referencias](#referencias)

<!-- tocstop -->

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
> multimedia) con programas como `gzip`, puedes estar comprimiendo un archivo
> que ya viene comprimido (optimizado), lo cual puede resultar incluso en un
> archivo más grande que el original, por ejemplo:
>
> ```console
> admin@server:~$ gzip imagen.jpg
> ```
>
> Si quieres reducir el espacio de archivos binarios, mejor utiliza herramientas
> de optimización específicas. Estas herramientas reducen el tamaño aplicando
> técnicas como eliminación de redundancia y metadatos, sin cambiar el formato
> del archivo.

### Compresión con `gzip`

| Comando                                           | Descripción                                                            | Ejemplo                     |
| ------------------------------------------------- | ---------------------------------------------------------------------- | --------------------------- |
| **gzip** archivo...                               | Comprime archivos con formato `gzip`, reemplazando al archivo original | `gzip documento.txt`        |
| **gzip** _-d_ archivo...<br>**gunzip** archivo... | Descomprime archivos con formato `gzip`                                | `gzip -d documento.txt.gz`  |
| **gzip** _-\#_ archivo...                         | Comprime con nivel específico (1-9). Predeterminado: 6                 | `gzip -9 documento.txt`     |
| **gzip** _-\-fast_ archivo...                     | Comprime con nivel más rápido (1)                                      | `gzip --fast documento.txt` |
| **gzip** _-\-best_ archivo...                     | Comprime con nivel más alto (9)                                        | `gzip --best documento.txt` |
| **gzip** _-k_ archivo...                          | Mantiene el archivo original después de comprimir                      | `gzip -k documento.txt`     |
| **gzip** _-r_ directorio                          | Comprime recursivamente todos los archivos en un directorio            | `gzip -r /home/user/docs`   |
| **gzip** _-t_ archivo...                          | Verifica la integridad de archivos `gzip`                              | `gzip -t documento.txt.gz`  |
| **gzip** _-l_ archivo...                          | Lista información sobre archivos comprimidos                           | `gzip -l documento.txt.gz`  |

### Compresión con `bzip2`

| Comando                                             | Descripción                                                    | Ejemplo                    |
| --------------------------------------------------- | -------------------------------------------------------------- | -------------------------- |
| **bzip2** archivo...                                | Comprime con formato `bzip2`, reemplazando al archivo original | `bzip2 archivo.log`        |
| **bzip2** _-d_ archivo...<br>**bunzip2** archivo... | Descomprime archivos `bzip2`                                   | `bzip2 -d archivo.log.bz2` |
| **bzip2** _-\#_ archivo...                          | Comprime con nivel específico (1-9). Predeterminado: 9         | `bzip2 -1 archivo.log`     |
| **bzip2** _-\-fast_ archivo...                      | Comprime con nivel más rápido (1)                              | `bzip2 --fast archivo.log` |
| **bzip2** _-\-best_ archivo...                      | Comprime con nivel más alto (9)                                | `bzip2 --best archivo.log` |
| **bzip2** _-k_ archivo...                           | Mantiene el archivo original                                   | `bzip2 -k archivo.log`     |
| **bzip2** _-t_ archivo...                           | Verifica la integridad de archivos `bzip2`                     | `bzip2 -t archivo.log.bz2` |

### Compresión con `xz`

| Comando                                       | Descripción                                                 | Ejemplo                  |
| --------------------------------------------- | ----------------------------------------------------------- | ------------------------ |
| **xz** archivo...                             | Comprime con formato `xz`, reemplazando el archivo original | `xz database.sql`        |
| **xz** _-d_ archivo...<br>**unxz** archivo... | Descomprime archivos `xz`                                   | `xz -d database.sql.xz`  |
| **xz** _-\#_ archivo...                       | Comprime con nivel específico (0-9). Predeterminado: 6      | `xz -9 database.sql`     |
| **xz** _-\-fast_ archivo...                   | Comprime con nivel más rápido (0)                           | `xz --fast database.sql` |
| **xz** _-\-best_ archivo...                   | Comprime con nivel más alto (9)                             | `xz --best database.sql` |
| **xz** _-k_ archivo...                        | Mantiene el archivo original                                | `xz -k database.sql`     |
| **xz** _-t_ archivo...                        | Verifica la integridad del archivo comprimido               | `xz -t database.sql.xz`  |
| **xz** _-l_ archivo...                        | Lista información sobre archivos comprimidos                | `xz -l database.sql.xz`  |

### Más Útilidades de Compresión

| Comando                    | Descripción                                      | Ejemplo                       |
| -------------------------- | ------------------------------------------------ | ----------------------------- |
| **pigz** archivo...        | Versión paralela de gzip (más rápida)            | `pigz -9 database.sql`        |
| **pigz** _-d_ archivo...   | Descomprime archivos pigz/gzip                   | `pigz -d database.sql.gz`     |
| **pigz** _-k_ archivo...   | Mantiene archivo original                        | `pigz -k database.sql`        |
| **pbzip2** archivo...      | Versión paralela de bzip2 (más rápida)           | `pbzip2 -9 largefile.txt`     |
| **pbzip2** _-d_ archivo... | Descomprime archivos pbzip2/bzip2                | `pbzip2 -d largefile.txt.bz2` |
| **pbzip2** _-k_ archivo... | Mantiene archivo original                        | `pbzip2 -k largefile.txt`     |
| **compress** archivo...    | Comprime usando el algoritmo LZW (formato `.Z`)  | `compress datos.txt`          |
| **uncompress** archivo...  | Descomprime archivos `.Z`                        | `uncompress datos.txt.Z`      |
| **lzop** archivo...        | Compresión rápida con `lzop`                     | `lzop -9 video.mp4`           |
| **lz4** archivo...         | Compresión ultrarrápida con `lz4`                | `lz4 archivo.bin`             |
| **zstd** archivo...        | Comprime con Zstandard (balance velocidad/ratio) | `zstd -19 backup.img`         |

## Archivado/Empaquetado de Archivos

El **archivado de archivos** o **empaquetado de archivos** consiste en
empaquetar una serie de archivos y directorios dentro de un único archivo. El
archivado por sí solo no comprime los archivos. Al desempaquetar dicho archivo,
recuperas los archivos originales.

### Archivado con `tar`

| Comando                                       | Descripción                                | Ejemplo                                  |
| --------------------------------------------- | ------------------------------------------ | ---------------------------------------- |
| **tar** _-cf_ archivo.tar archivo...          | Crea un archivo `tar`                      | `tar -cf backup.tar Documents/`          |
| **tar** _-xf_ archivo.tar                     | Extrae todos los archivos de un `tar`      | `tar -xf backup.tar`                     |
| **tar** _-xf_ archivo.tar archivo...          | Extrae archivos específicos                | `tar -xf backup.tar file1.txt`           |
| **tar** _-xf_ archivo.tar _-C_ directorio     | Extrae en directorio específico            | `tar -xf backup.tar -C /tmp/`            |
| **tar** _-tf_ archivo.tar                     | Lista contenido del archivo `tar`          | `tar -tf backup.tar`                     |
| **tar** _-rf_ archivo.tar archivo...          | Añade archivos a un `tar` existente        | `tar -rf backup.tar newfile.txt`         |
| **tar** _-uf_ archivo.tar archivo...          | Actualiza archivos en el `tar`             | `tar -uf backup.tar Documents/`          |
| **tar** _-df_ archivo.tar                     | Compara contenido del `tar` con filesystem | `tar -df backup.tar`                     |
| **tar** _-\-delete -f_ archivo.tar archivo... | Elimina archivos del `tar`                 | `tar --delete -f backup.tar oldfile.txt` |

### Opciones Adicionales de `tar`

| Opción         | Descripción                                | Ejemplo                                           |
| -------------- | ------------------------------------------ | ------------------------------------------------- |
| _-v_           | Modo verboso (muestra archivos procesados) | `tar -cvf backup.tar Documents/`                  |
| _-p_           | Preserva permisos                          | `tar -cpf backup.tar /etc/`                       |
| _-\-exclude_   | Excluye archivos/patrones                  | `tar -cf backup.tar --exclude='*.tmp' Documents/` |
| _-\-wildcards_ | Permite comodines al extraer               | `tar -xf backup.tar --wildcards '*.txt'`          |

## Archivado y Compresión

### Archivado y Compresión con tar

| Comando                                                | Descripción                                       | Ejemplo                                    |
| ------------------------------------------------------ | ------------------------------------------------- | ------------------------------------------ |
| **tar** _-czf_ archivo.tar.gz archivo...               | Crea y comprime con `gzip`                        | `tar -czf proyecto.tar.gz src/`            |
| **tar** _-cjf_ archivo.tar.bz2 archivo...              | Crea y comprime con `bzip2`                       | `tar -cjf proyecto.tar.bz2 src/`           |
| **tar** _-cJf_ archivo.tar.xz archivo...               | Crea y comprime con `xz`                          | `tar -cJf proyecto.tar.xz src/`            |
| **tar** _-xzf_ archivo.tar.gz                          | Extrae archivo comprimido con `gzip`              | `tar -xzf proyecto.tar.gz`                 |
| **tar** _-xjf_ archivo.tar.bz2                         | Extrae archivo comprimido con `bzip2`             | `tar -xjf proyecto.tar.bz2`                |
| **tar** _-xJf_ archivo.tar.xz                          | Extrae archivo comprimido con `xz`                | `tar -xJf proyecto.tar.xz`                 |
| **tar** _-tzf_ archivo.tar.gz                          | Lista contenido de archivo `tar.gz`               | `tar -tzf proyecto.tar.gz`                 |
| **tar** _-I_ "gzip -9" _-cf_ archivo.tar.gz archivo... | Crea y comprime con `gzip` con compresión nivel 9 | `tar -I "pigz -9" -cf backup.tar.gz /etc/` |
| **tar** _-I_ pigz _-cf_ archivo.tar.gz archivo...      | Crea y comprime usando pigz (paralelo)            | `tar -I pigz -cf backup.tar.gz Documents/` |
| **tar** _-I_ pbzip2 _-cf_ archivo.tar.bz2 archivo...   | Crea y comprime usando pbzip2 (paralelo)          | `tar -I pbzip2 -cf backup.tar.bz2 src/`    |

#### Opciones de Compresión

| Opciones de compresión                  | Descripción                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------- |
| _-a_, _-\-auto-compress_                | Usa el sufijo (extensión) del archivo para determinar el programa de compresión |
| _-I_, _-\-use-compress-program=COMMAND_ | Filtra los datos a través de `COMMAND`                                          |
| _-j_, _-\-bzip2_                        | Filtra el archivo a través de `bzip2`                                           |
| _-J_, _-\-xz_                           | Filtra el archivo a través de `xz`                                              |
| _-\-lzip_                               | Filtra el archivo a través de `lzip`                                            |
| _-\-lzma_                               | Filtra el archivo a través de `lzma`                                            |
| _-\-lzop_                               | Filtra el archivo a través de `lzop`                                            |
| _-z_, _-\-gzip_                         | Filtra el archivo a través de `gzip`                                            |
| _-Z_, _-\-compress_                     | Filtra el archivo a través de `compress`                                        |
| _-\-zstd_                               | Filtra el archivo a través de `zstd`                                            |

### Archivado y Compresión con `zip`

| Comando                               | Descripción                           | Ejemplo                       |
| ------------------------------------- | ------------------------------------- | ----------------------------- |
| **zip** archivo.zip archivo...        | Archiva y comprime archivos           | `zip docs.zip *.txt`          |
| **zip** _-r_ archivo.zip directorio/  | Archiva recursivamente un directorio  | `zip -r proyecto.zip src/`    |
| **zip** _-\#_ archivo.zip archivo...  | Comprime con nivel específico (0-9)   | `zip -9 docs.zip *.txt`       |
| **zip** _-e_ archivo.zip archivo...   | Crea archivo protegido con contraseña | `zip -e secure.zip datos.txt` |
| **zip** _-u_ archivo.zip archivo...   | Actualiza archivos en el zip          | `zip -u docs.zip nuevo.txt`   |
| **zip** _-d_ archivo.zip archivo...   | Elimina archivos del zip              | `zip -d docs.zip viejo.txt`   |
| **unzip** archivo.zip                 | Extrae todos los archivos             | `unzip proyecto.zip`          |
| **unzip** archivo.zip archivo...      | Extrae archivos específicos           | `unzip docs.zip readme.txt`   |
| **unzip** _-d_ directorio archivo.zip | Extrae en directorio específico       | `unzip -d /tmp/ docs.zip`     |
| **unzip** _-l_ archivo.zip            | Lista contenido sin extraer           | `unzip -l proyecto.zip`       |
| **unzip** _-t_ archivo.zip            | Verifica integridad del archivo       | `unzip -t proyecto.zip`       |

### Archivado y Compresión con `7zip`

| Comando                                | Descripción                                    | Ejemplo                       |
| -------------------------------------- | ---------------------------------------------- | ----------------------------- |
| **7z a** archivo.7z archivo...         | Archiva y comprime archivos                    | `7z a backup.7z *.txt`        |
| **7z a** _-r_ archivo.7z directorio/   | Archiva recursivamente un directorio           | `7z a -r proyecto.7z src/`    |
| **7z a** _-mx_=# archivo.7z archivo... | Comprime con nivel específico (0-9)            | `7z a -mx=9 docs.7z *.pdf`    |
| **7z a** _-p_ archivo.7z archivo...    | Crea archivo protegido con contraseña          | `7z a -p secure.7z datos.txt` |
| **7z a** _-t_ formato archivo...       | Especifica formato de compresión               | `7z a -tzip docs.zip *.txt`   |
| **7z x** archivo.7z                    | Extrae manteniendo estructura de directorios   | `7z x proyecto.7z`            |
| **7z e** archivo.7z                    | Extrae todos los archivos al directorio actual | `7z e backup.7z`              |
| **7z x** archivo.7z _-o_ directorio    | Extrae en directorio específico                | `7z x backup.7z -o/tmp/`      |
| **7z l** archivo.7z                    | Lista contenido del archivo                    | `7z l proyecto.7z`            |
| **7z t** archivo.7z                    | Verifica integridad del archivo                | `7z t backup.7z`              |
| **7z u** archivo.7z archivo...         | Actualiza archivos en el archivo               | `7z u docs.7z nuevo.txt`      |
| **7z d** archivo.7z archivo...         | Elimina archivos del archivo                   | `7z d docs.7z viejo.txt`      |

### Archivado y Compresión con `rar`

| Comando                                          | Descripción                                  | Ejemplo                          |
| ------------------------------------------------ | -------------------------------------------- | -------------------------------- |
| **rar a** archivo.rar archivo...                 | Archiva y comprime archivos                  | `rar a backup.rar *.txt`         |
| **rar a** _-r_ archivo.rar directorio/           | Archiva recursivamente un directorio         | `rar a -r proyecto.rar src/`     |
| **rar a** _-m_# archivo.rar archivo...           | Comprime con nivel específico (0-5)          | `rar a -m5 docs.rar *.pdf`       |
| **rar a** _-hp_ archivo.rar archivo...           | Crea archivo protegido con contraseña        | `rar a -hp secure.rar datos.txt` |
| **rar x** archivo.rar<br>**unrar x** archivo.rar | Extrae manteniendo estructura de directorios | `rar x proyecto.rar`             |
| **rar e** archivo.rar<br>**unrar e** archivo.rar | Extrae archivos al directorio actual         | `rar e backup.rar`               |
| **rar x** archivo.rar directorio/                | Extrae en directorio específico              | `rar x backup.rar /tmp/`         |
| **rar l** archivo.rar<br>**unrar l** archivo.rar | Lista contenido del archivo                  | `rar l proyecto.rar`             |
| **rar t** archivo.rar<br>**unrar t** archivo.rar | Verifica integridad del archivo              | `rar t backup.rar`               |
| **rar u** archivo.rar archivo...                 | Actualiza archivos en el archivo             | `rar u docs.rar nuevo.txt`       |
| **rar d** archivo.rar archivo...                 | Elimina archivos del archivo                 | `rar d docs.rar viejo.txt`       |

> [!NOTE]
>
> `unrar` es la versión libre para extraer archivos RAR, mientras que `rar`
> requiere licencia comercial para crear archivos.

## Resumen

### Comparación de Formatos de compresión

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

En Linux existen infinidad de herramientas de archivado y compresión. Es difícil
que tengas que utilizar todas las mencionadas anteriormente. Las que
personalmente recomiendo aprender son `tar`, `gzip`, `bzip2`, y `xz`, ya que son
los formatos más populares y utilizados.

Herramientas como `7z`, `rar` y `zip` no suelen ser muy utilizadas en Linux, son
más comunes en Windows. Por lo general, solo las usarás cuando descargues
archivos en estos formatos, ya que los programas de Windows suelen contar con
opciones para descomprimir formatos como `gzip`, `bzip2`, `xz`, entre otros.

Por último, no es necesario memorizar cada comando y sus opciones. Aprende las
esenciales y consulta la documentación oficial (e.g., `-h`, `--help`, _man
pages_) cuando sea necesario.

## Referencias

- GoalKicker (s.f.). Chapter 8: File Compression with 'tar' command. _Linux
  Notes for Professionals_ (pp. 30-31). <https://goalkicker.com/LinuxBook>

- Shotts, W. (2019). Archiving and Backup. _The Linux Command Line_ (2nd ed.,
  pp. 209-223). No Starch Press.
