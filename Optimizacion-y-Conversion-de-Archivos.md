# Optimización y Conversión de Archivos

## Tabla de Contenidos

<!-- toc -->

- [Optimización de Archivos](#optimizacion-de-archivos)
  - [Optimización sin Pérdida (_Lossless_)](#optimizacion-sin-perdida-_lossless_)
    - [Comandos de Optimización sin Pérdida (_Lossless_)](#comandos-de-optimizacion-sin-perdida-_lossless_)
  - [Optimización con Pérdida (_Lossy_)](#optimizacion-con-perdida-_lossy_)
    - [Comandos de Optimización con Pérdida (_Lossy_)](#comandos-de-optimizacion-con-perdida-_lossy_)
- [Conversión de Archivos](#conversion-de-archivos)
  - [Comandos de Conversión de Archivos](#comandos-de-conversion-de-archivos)

<!-- tocstop -->

## Optimización de Archivos

La **optimización de archivos**, conocida también como **compresión de
archivos** (no confundir con _archivos comprimidos_ como `.zip`, `.gz`, etc.),
se refiere a la **reducción del tamaño de un archivo binario** (e.g., imágenes,
videos o documentos de ofimática) **sin cambiar su formato**.

Esto es posible porque muchos archivos binarios pueden:

- Contener **información redundante o innecesaria** (como metadatos, miniaturas
  embebidas, datos no visibles, etc.).

- **Representarse de forma más eficiente** mediante algoritmos de compresión
  diseñados para ese tipo de archivo.

### Optimización sin Pérdida (_Lossless_)

La **optimización sin pérdida (_lossless_)** es aquella en la cual **no se
pierde ninguna información del archivo original**. el contenido puede ser
reconstruido **exactamente** como estaba antes de ser optimizado.

Este tipo de optimización se utiliza en:

- Archivos de ofimática (e.g., `.docx`, `.xlsx`)
- PDFs
- Archivos multimedia como imágenes PNG o audio FLAC
- Cualquier archivo donde sea esencial preservar la integridad de los datos

#### Comandos de Optimización sin Pérdida (_Lossless_)

| Comando                         | Descripción                                                                 | Ejemplo                         |
| ------------------------------- | --------------------------------------------------------------------------- | ------------------------------- |
| **oxipng** _-o_ 4 archivo.png   | Optimiza imágenes PNG eliminando metadatos y aplicando compresión eficiente | `oxipng -o 4 imagen.png`        |
| **exiftool** _-all_= archivo    | Elimina todos los metadatos de un archivo (útil para imágenes, PDFs, etc.)  | `exiftool -all= foto.jpg`       |
| **pdfcpu optimize** archivo.pdf | Optimiza un PDF reduciendo estructura y eliminando redundancia              | `pdfcpu optimize documento.pdf` |

### Optimización con Pérdida (_Lossy_)

La **optimización con pérdida (_lossy_)** implica **eliminar parte de la
información** del archivo original, sacrificando precisión o calidad para lograr
una mayor reducción de tamaño.

Este tipo de optimización se utiliza principalmente en archivos multimedia,
donde es posible eliminar información que no es perceptible para el usuario
final.

#### Comandos de Optimización con Pérdida (_Lossy_)

| Comando                                                 | Descripción                                                                               | Ejemplo                                        |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------- |
| **ffmpeg** _-i_ entrada.mp4 _-b:v_ 1000k salida.mp4     | Reduce el bitrate de un video para disminuir su tamaño                                    | `ffmpeg -i video.mp4 -b:v 1000k video_out.mp4` |
| **magick convert** entrada.jpg _-quality_ 70 salida.jpg | Reduce la calidad de una imagen JPEG (requiere ImageMagick)                               | `convert foto.jpg -quality 70 foto_opt.jpg`    |
| **jpegoptim** _-\-max_=80 imagen.jpg`                   | Comprime una imagen JPEG ajustando la calidad máxima                                      | `jpegoptim --max=80 imagen.jpg`                |
| **pngquant** archivo.png                                | Convierte una imagen PNG a 256 colores, reduciendo tamaño con pérdida de fidelidad visual | `pngquant imagen.png`                          |

## Conversión de Archivos

La **conversión de archivos** consiste en cambiar un archivo de un formato a
otro, por ejemplo:

- De PNG a JPG
- De MP4 a MP3
- De Markdown (`.md`) a documento de Word (`.docx`)
- De presentación PowerPoint (`.pptx`) a PDF

> [!IMPORTANT]
>
> Algunas herramientas permiten **convertir archivos aplicando compresión**, ya
> sea con pérdida (_lossy_) o sin pérdida (_lossless_), dependiendo del formato
> de destino y los parámetros usados.

### Comandos de Conversión de Archivos

| Comando                                | Descripción                                                                                                 | Ejemplo                             |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------- |
| **magick** entrada salida              | Convierte el formato de una imagen a otro (requiere instalar ImageMagick)                                   | `magick entrada.png salida.jpg`     |
| **ffmpeg** _-i_ entrada salida         | Conversión universal de archivos multimedia (e.g., audio, video). También puede cortar, escalar, unir, etc. | `ffmpeg -i entrada.mp4 salida.mp3`  |
| **pandoc** entrada.md _-o_ salida.docx | Convertidor de texto universal. Convierte entre formatos como Markdown, HTML, LaTeX, Word, PDF, etc.        | `pandoc archivo.md -o archivo.docx` |
