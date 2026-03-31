# Comandos de Navegación y Gestión de Archivos

## Tabla de Contenidos

<!--toc:start-->

- [Navegación de Archivos](#navegación-de-archivos)
  - [Desplazamiento](#desplazamiento)
  - [Listado de Archivos](#listado-de-archivos)
  - [Visualización de Contenido de Archivos](#visualización-de-contenido-de-archivos)
  - [Información sobre Archivos](#información-sobre-archivos)
- [Manipulación de Archivos](#manipulación-de-archivos)
- [Referencias](#referencias)
<!--toc:end-->

## Navegación de Archivos

### Desplazamiento

| Comando             | Descripción                                                                         | Ejemplo                                  |
| ------------------- | ----------------------------------------------------------------------------------- | ---------------------------------------- |
| **pwd**             | Muestra la ruta completa del directorio actual de trabajo (cwd)                     | `pwd`                                    |
| **cd** \[dir\]      | Te posiciona en el directorio especificado                                          | `cd /tmp`                                |
| **cd** \[~\|$HOME\] | Te posiciona en el directorio home del usuario actual                               | `cd`<br>`cd ~`<br>`cd $HOME`             |
| **cd** -            | Te posiciona en el directorio previo al cwd, es decir, antes de posicionarte al cwd | `cd -`                                   |
| **cd** \.\.         | Te posiciona en el directorio padre del directorio actual                           | `cd ../images`                           |
| **cd** ~usuario     | Dado el nombre de usuario, te posiciona en el directorio home de dicho usuario      | `cd ~user`<br>`cd ~admin` <br>`cd ~root` |

### Listado de Archivos

| Comando                      | Descripción                                                                         | Ejemplo               |
| ---------------------------- | ----------------------------------------------------------------------------------- | --------------------- |
| **ls** \[archivo\]...        | Lista los archivos y directorios de un directorio                                   | `ls ~`                |
| **ls** _-l_ \[archivo\]...   | Lista los archivos y directorios en formato largo (tabla)                           | `ls -l *.txt`         |
| **ls** _-ld_ \[archivo\]...  | Lista la información del directorio en formato largo, en lugar de su contenido      | `ls -ld /var/log`     |
| **ls** _-a_ \[archivo\]...   | Lista todos los archivos y directorios, incluyendo los ocultos                      | `ls -a ~`             |
| **ls** _-A_ \[archivo\]...   | Lista lo mismo que `ls -a` exceptuando al cwd (`.`) y al directorio padre (`..`)    | `ls -A /etc`          |
| **ls** _-la_ \[archivo\]...  | Lista `ls -a` en formato largo (tabla)                                              | `ls -la ~`            |
| **ls** _-lA_ \[archivo\]...  | Lista `ls -A` en formato largo (tabla)                                              | `ls -lA /tmp`         |
| **ls** _-lh_ \[archivo\]...  | Lista `ls -l` mostrando el tamaño de los archivos en formato legible para humanos   | `ls -lh *.log`        |
| **ls** _-lt_ \[archivo\]...  | Lista `ls -l` ordenado de la fecha de modificación más reciente a la menos reciente | `ls -lt /var/log`     |
| **ls** _-r_ \[archivo\]...   | Lista los archivos en el orden contrario al original                                | `ls -r /bin`          |
| **ls** _-lSr_ \[archivo\]... | Lista `ls -l` ordenado del más pequeño al más grande en tamaño                      | `ls -lSr /usr/bin`    |
| **ls** _-lR_ \[archivo\]...  | Lista los archivos de todos los directorios recursivamente                          | `ls -lR /etc/network` |

| Comando                             | Descripción                                                                   | Ejemplo             |
| ----------------------------------- | ----------------------------------------------------------------------------- | ------------------- |
| **tree** \[directorio\]...          | Genera un árbol de archivos de un directorio                                  | `tree ~`            |
| **tree** _-d_ \[directorio\]...     | Genera un árbol de directorios de un directorio                               | `tree -d /var`      |
| **tree** _-L_ num \[directorio\]... | Genera un árbol de archivos de un directorio hasta cierta profundidad o nivel | `tree -L 2 /usr`    |
| **tree** _-a_ \[directorio\]...     | Genera un árbol de archivos de un directorio, incluyendo los archivos ocultos | `tree -a ~/.config` |

### Visualización de Contenido de Archivos

| Comando                      | Descripción                                                                 | Ejemplo                         |
| ---------------------------- | --------------------------------------------------------------------------- | ------------------------------- |
| **head** archivo...          | Imprime las primeras 10 líneas de un archivo                                | `head nota.md`                  |
| **head** _-n_ num archivo... | Imprime las primeras `num` líneas de un archivo                             | `head -n 5 archivo.txt`         |
| **tail** archivo...          | Imprime las últimas 10 líneas de un archivo                                 | `tail log.txt`                  |
| **tail** _-n_ num archivo... | Imprime las últimas `num` líneas de un archivo                              | `tail -n 20 archivo.log`        |
| **tail** _-f_ archivo        | Imprime las últimas líneas y sigue mostrando nuevas líneas en tiempo real   | `tail -f /var/log/syslog`       |
| **more** archivo...          | Imprime el contenido de un archivo página por página                        | `more log.txt`                  |
| **less** archivo             | Similar a `more`, pero con funcionalidad extra (e.g., búsqueda interactiva) | `less main.c`                   |
| **cat** archivo...           | Concatena el contenido de archivos y lo imprime                             | `cat archivo1.txt archivo2.txt` |
| **tac** archivo...           | Similar a `cat`, pero imprime el contenido en orden inverso                 | `tac archivo1.txt archivo2.txt` |

### Información sobre Archivos

| Comando                     | Descripción                                                                              | Ejemplo            |
| --------------------------- | ---------------------------------------------------------------------------------------- | ------------------ |
| **file** archivo...         | Muestra información (referente al tipo de archivo) de un archivo                         | `file /bin/bash`   |
| **stat** archivo...         | Muestra estadísticas de un archivo (e.g., fecha de modificación, tamaño, permisos)       | `stat archivo.txt` |
| **du** \[archivo\]...       | Muestra el uso de espacio de archivos y directorios                                      | `du ~`             |
| **du** _-h_ \[archivo\]...  | Muestra el espacio que ocupa un archivo o directorio (recursivamente) en formato legible | `du -h /var/log`   |
| **du** _-s_ \[archivo\]...  | Muestra el espacio total que ocupa un archivo o directorio                               | `du -s /usr`       |
| **du** _-sh_ \[archivo\]... | Muestra el espacio total que ocupa un archivo o directorio en formato legible            | `du -sh ~`         |

## Manipulación de Archivos

> [!TIP]
>
> Al trabajar con archivos en Linux, se recomienda evitar espacios o caracteres
> especiales como metacaracteres (`*?[]{}|()^$`) u otros caracteres especiales
> como `#$@!~`, entre otros.
>
> Esto ayudará a evitar problemas al utilizar comandos de Linux, debido a que
> estos caracteres están reservados para un uso específico.
>
> Si necesitas utilizar estos caracteres especiales, será necesario escaparlos
> (e.g., `Actividad\ \(1\).docx`) o escribirlos entre comillas simples o dobles
> (e.g., `'Actividad (1).docx'`).

| Comando                                       | Descripción                                                                                                                                    | Ejemplo                           |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| **touch** archivo...                          | Crea un archivo vacío si no existe; en caso contrario, actualiza el timestamp del archivo a la hora actual                                     | `touch archivo.txt`               |
| **mkdir** directorio...                       | Crea un directorio vacío                                                                                                                       | `mkdir proyecto`                  |
| **mkdir** _-p_ directorio/directorio/...      | Crea directorios en base a una ruta. Crea los directorios padres que no existen                                                                | `mkdir -p proyecto/src/utils`     |
| **cp** fuente... destino                      | Copia uno o más archivos a una ruta destino                                                                                                    | `cp archivo.txt /tmp/`            |
| **cp** _-r_ dir-fuente dir-destino            | Copia un directorio recursivamente a una ruta destino                                                                                          | `cp -r ~/docs /tmp/`              |
| **cp** _-i_ fuente... destino                 | Copia archivos de manera interactiva (pregunta antes de sobrescribir)                                                                          | `cp -i archivo.txt backup.txt`    |
| **cp** _-n_ fuente... destino                 | (En desuso) Copia archivos sin sobrescribir aquellos existentes en la ruta destino. Equivalente a `cp --update=none`. Véase `cp --update`      | `cp -n *.txt backup/`             |
| **cp** _-\-update_\[=WHEN\] fuente... destino | Copia archivos especificando cuándo actualizar: `all` (siempre), `none` (nunca), `older` (solo si son más nuevos, por defecto)                 | `cp --update=older *.txt backup/` |
| **cp** _-u_ fuente... destino                 | Copia archivos solo si son más nuevos que los del destino o si no existen en el destino                                                        | `cp -u *.txt backup/`             |
| **mv** fuente destino                         | Mueve un archivo o directorio a la ruta especificada. También se utiliza para renombrar archivos y directorios                                 | `mv archivo.txt documento.txt`    |
| **mv** _-i_ fuente... destino                 | Mueve archivos de manera interactiva (pregunta antes de sobrescribir)                                                                          | `mv -i archivo.txt /tmp/`         |
| **mv** _-f_ fuente... destino                 | Mueve archivos sin preguntar antes de sobrescribir archivos existentes                                                                         | `mv -f *.txt /tmp/`               |
| **mv** _-n_ fuente... destino                 | Mueve archivos sin sobrescribir aquellos existentes en la ruta destino                                                                         | `mv -n *.txt backup/`             |
| **rm** archivo...                             | Elimina archivos permanentemente                                                                                                               | `rm archivo.txt`                  |
| **rm** _-i_ archivo...                        | Elimina archivos interactivamente, es decir, te permite confirmar cada eliminación                                                             | `rm -i *.tmp`                     |
| **rm** _-r_ directorio...                     | Elimina directorios recursivamente. Utilizado para eliminar directorios con contenido                                                          | `rm -r directorio_viejo`          |
| **rm** _-f_ archivo...                        | Elimina archivos forzadamente, ignorando archivos no existentes y no pidiendo confirmación                                                     | `rm -f archivo_inexistente.txt`   |
| **rm** _-v_ archivo...                        | Elimina archivos en modo verbose (muestra qué archivos se están eliminando)                                                                    | `rm -v *.tmp`                     |
| **rm** _-ri_ directorio...                    | Elimina directorios de manera recursiva e interactiva. Usado para confirmar qué archivos eliminar dentro de un directorio                      | `rm -ri directorio_temporal`      |
| **rm** _-rf_ directorio...                    | Elimina directorios de manera recursiva y forzada. Ignora directorios no existentes                                                            | `rm -rf /tmp/directorio_temp`     |
| **rmdir** directorio...                       | Elimina directorios solo si se encuentran vacíos                                                                                               | `rmdir directorio_vacio`          |
| **ln** fuente destino                         | Crea un enlace duro de un archivo. Un enlace duro es un archivo que apunta hacia los mismos datos (inode) de otro archivo                      | `ln archivo.txt enlace_duro.txt`  |
| **ln** _-s_ fuente destino                    | Crea un enlace simbólico de un archivo o directorio. Un enlace simbólico es un archivo que apunta a otro archivo (similar a un acceso directo) | `ln -s /usr/bin/python3 python`   |

> [!NOTE]
>
> El el comando `mv`, si especificas más de una de estas opciones `-i`, `-f`,
> `-n`, solo la última toma efecto.

## Referencias

- Deyimar A. (noviembre 21, 2024). _Los 40 comandos de Linux más populares e
  imprescindibles_. Consultado el 04 de diciembre de 2024 de
  <https://www.hostinger.mx/tutoriales/linux-comandos>

- Geeksforgeeks (julio 12, 2024). _ZIP command in Linux with examples_.
  Consultado el 08 de diciembre de 2024 de
  <https://www.geeksforgeeks.org/zip-command-in-linux-with-examples/>

- GoalKicker (s.f.) _Linux Notes for Professionals_.
  <https://goalkicker.com/LinuxBook>
