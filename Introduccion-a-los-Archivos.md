# Introducción a los Archivos

## Tabla de Contenidos

<!-- toc -->

- [Tipos de Archivos](#tipos-de-archivos)
- [Archivos Ocultos](#archivos-ocultos)
- [Árbol de Sistemas de Archivos](#arbol-de-sistemas-de-archivos)
- [Directorio Home](#directorio-home)
  - [Estructura Básica del Directorio Home](#estructura-basica-del-directorio-home)

<!-- tocstop -->

## Tipos de Archivos

En SO's Unix y Unix-like, como Linux existen varios tipos de archivos, los más
esenciales son:

- **Archivos normales:** comprenden los archivos de texto plano (e.g., código
  fuente, scripts, notas) o binarios (e.g., ejecutables, imágenes, música,
  videos).

- **Archivos de directorio:** también conocidos como solamente directorio o
  carpeta. Estos archivos ayudan a guardar cualquier tipo archivo dentro de
  ellos (lógicamente).

## Archivos Ocultos

En SO's Unix y Unix-like, como Linux, los archivos ocultos son aquellos que su
nombre inician con un punto `.`.

## Árbol de Sistemas de Archivos

En los SO's Unix y Unix-like, como Linux, todos los archivos y directorios son
organizados jerárquicamente. El primer directorio es el **directorio root
(`/`)**, del cual se desprenden todos los archivos y directorios en forma de
árbol.

## Directorio Home

El directorio `/home` es el directorio en donde se encuentran los archivos de la
mayoría de los usuarios del sistema. Por lo general, el directorio home de un
usuario se encuentra en el directorio `/home/<user>` bajo el nombre del usuario
(`user`). Por ejemplo, si el nombre del usuario (`user`) es alumno, entonces
tenemos que su directorio home se encuentra en la ruta `/home/alumno`.

Dentro del **directorio home del usuario**, se encuentran los archivos
personales y archivos de configuración a nivel usuario.

### Estructura Básica del Directorio Home

Dentro del directorio _home del usuario_ nos encontramos directorios personales
tales como:

- `Desktop`
- `Documents`
- `Downloads`
- `Music`
- `Pictures`
- `Public`
- `Templates`
- `Videos`

También nos podemos encontrar con directorios de aplicaciones y servicios del
usuario tales como:

- `.cache`: Archivos caché de los programas del usuario
- `.config`: Archivos de configuración de los programas del usuario
- `.ssh`: Llaves SSH del usuario

Por último, nos podemos encontrar con archivos de configuración e historial de
shells, tales como:

- `.bash_history`
- `.bash_login`
- `.bash_logout`
- `.bash_profile`
- `.bashrc`
- `.profile`

> [!NOTE]
>
> Más adelante en el curso, veremos en detalle todos estos archivos. De momento
> solo tenlos presentes.
