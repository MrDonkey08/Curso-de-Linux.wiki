# Unidades de Almacenamiento

## Tabla de Contenidos

<!--toc:start-->

- [Qué son las Unidades de Almacenamiento](#qué-son-las-unidades-de-almacenamiento)
- [Dispositivos de Almacenamiento Internos](#dispositivos-de-almacenamiento-internos)
  - [Unidades de Disco Duro (HDD)](#unidades-de-disco-duro-hdd)
    - [Formatos de Disco Duro (HDD)](#formatos-de-disco-duro-hdd)
    - [Velocidad de Rotación](#velocidad-de-rotación)
    - [Buses de los Discos Duros](#buses-de-los-discos-duros)
  - [Unidades de Estado Sólido (SSD)](#unidades-de-estado-sólido-ssd)
    - [Formato de 2.5"](#formato-de-25)
    - [Formato M.2](#formato-m2)
      - [Dimensiones (Factor de Forma)](#dimensiones-factor-de-forma)
      - [Interfaz (Tipos de Clave)](#interfaz-tipos-de-clave)
- [Dispositivos de Almacenamiento Externo](#dispositivos-de-almacenamiento-externo)
  - [Memorias USB](#memorias-usb)
  - [Tarjetas SD](#tarjetas-sd)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Qué son las Unidades de Almacenamiento

Las **unidades de almacenamiento** o **dispositivos de almacenamiento** son una
memoria **no volátil** (i.e., no pierden su información cuando dejan de recibir
energía) que permite guardar la información de la memoria RAM "permanentemente"
comúnmente a través de archivos. Son más baratas y de mayor capacidad, pero
menos veloces frente a la memoria RAM.

Existen varios dispositivos de almacenamiento tales como HDDs y SSDs internos y
externos, memorias USB, tarjetas SD, CDs, cintas magnéticas, etc. Estos
dispositivos de almacenamiento pueden estar conectados a una computadora a
través de un bus IDE, ATA (PATA o SATA), PCI, USB, entre otros.

Estos dispositivos de almacenamiento pueden ser clasificados en dos categorías:
dispositivos de almacenamiento internos y externos.

## Dispositivos de Almacenamiento Internos

Los **dispositivos de almacenamiento internos** son todos aquellos que vienen
instalados en la computadora y que para removerlos es necesario apagar la
computadora.

> [!NOTE]
>
> A los dispositivos internos (e.g., CPU, GPU, RAM, HDD, SSD) se les denomina
> **cold-plug** porque requieren apagar el equipo para desconectarse.

### Unidades de Disco Duro (HDD)

Las **unidades de disco duro**, **discos duros** o **HDD** (_Hard Disk Drive_)
son unidades de almacenamiento mecánicas que guardan la información en discos
magnéticos giratorios. La información es leída y escrita a través de un cabezal
de lectura/escritura que se desplaza sobre los platos.

<div align="center">
  <img
    src="./img/HDD.webp"
    alt="HDD"
  >
</div>

A día de hoy, el disco duro con mayor ancho de banda es el Seagate IronWolf Pro,
con velocidades de lectura y escritura secuencial de 286.6 MB/s y 279 MB/s
respectivamente.

<div align="center">
  <img
    src="./img/HDD_Seagate-IronWolf-Pro.webp"
    alt="El mejor disco duro: Seagate IronWolf Pro"
  >
</div>

Los discos duros son ideales para guardar datos de acceso poco frecuente o que
no requieren lectura/escritura rápida (e.g., copias de seguridad, archivos
multimedia, almacenamiento en frío para data centers).

#### Formatos de Disco Duro (HDD)

- **3.5"**: formato estándar para computadoras de escritorio y servidores. Mayor
  capacidad y velocidad de rotación. Capacidad típica: 1 TB - 20 TB.

- **2.5"**: formato compacto usado en laptops, servidores compactos y sistemas
  externos. Capacidad típica: 500 GB - 5 TB.

<div align="center">
  <img
    src="./img/HDD_Formats.webp"
    alt="HDD 3.5 Pulgadas"
  >
</div>

#### Velocidad de Rotación

Los discos duros se especifican también por sus RPM (_Revolutions Per Minute_):

- **5400 RPM**: velocidad típica para laptops, genera menos calor y consumo
  energético.
- **7200 RPM**: velocidad estándar para PCs de escritorio, mejor rendimiento.
- **10000 RPM** y **15000 RPM**: velocidades encontradas en servidores y
  almacenamiento empresarial.

#### Buses de los Discos Duros

Los discos duros históricamente han utilizado varios buses (PATA (e.g.,
_Parallel ATA_), IDE). En la actualidad, los más utilizados son SATA I, II y
III, siendo SATA III el más común.

### Unidades de Estado Sólido (SSD)

Las **unidades de estado sólido** o **SSD** (_Solid State Drive_) son unidades
de almacenamiento que se destacan por ser más rápidas (mayor ancho de banda) y
menos propensas a fallos que los HDD, ya que no cuentan con piezas mecánicas
susceptibles al movimiento físico, sino que utilizan memorias flash. Cabe
destacar que los SSDs, a diferencia de los HDDs, tienen un límite de escritura
expresado en **TBW** (_Terabytes Written_), lo que determina su tiempo de vida
útil esperado basado en el ciclo de vida de las celdas flash.

Los SSDs son ideales para sistemas operativos, aplicaciones, datos de acceso
frecuente y cualquier escenario donde la velocidad y la baja latencia sean
críticos (e.g., gaming, edición multimedia, bases de datos). Son particularmente
efectivos como disco de arranque (_boot drive_).

> [!NOTE]
>
> El término disco o disco duro técnicamente solo se refiere a los discos duros
> (HDD), sin embargo, también son comúnmente utilizados para referirse a los
> unidades de estado sólido (SSD).

#### Formato de 2.5"

Mismo factor de forma que los HDD de 2.5". Utilizan el bus SATA III con un ancho
de banda máximo de 600 MB/s. Capacidad típica: 120 GB - 4 TB.

<div align="center">
  <img
    src="./img/SSD_2.5.webp"
    alt="SSD 2.5 Pulgadas"
  >
</div>

> [!NOTE]
>
> El formato 2.5" SATA está siendo gradualmente reemplazado por M.2 NVMe debido
> a su superior rendimiento y densidad.

#### Formato M.2

**M.2** es un formato más compacto que el de 2.5". Los módulos M.2 se definen
por su **factor de forma** (dimensiones físicas) y su **tipo de clave**
(interfaz eléctrica).

<div align="center">
  <img
    src="./img/NVMe.webp"
    alt="SSD M.2 NVMe"
  >
</div>

##### Dimensiones (Factor de Forma)

El estándar comercial más común es el de 22 mm de ancho. El segundo número
indica la longitud en milímetros:

| Tipo  | Tamaño      | Interfaz Soportada     | Capacidad Típica | Función Principal                                                                                |
| ----- | ----------- | ---------------------- | ---------------- | ------------------------------------------------------------------------------------------------ |
| 2230  | 22 x 30 mm  | SATA, PCIe x2          | 64 GB - 512 GB   | Formato compacto para SSDs de baja capacidad, módulos Wi-Fi/Bluetooth y conexiones inalámbricas. |
| 2242  | 22 x 42 mm  | SATA, PCIe x2, PCIe x4 | 256 GB - 1 TB    | Formato común de SSDs en Mini-PCs, laptops y sistemas compactos.                                 |
| 2260  | 22 x 60 mm  | PCIe x4                | 512 GB - 2 TB    | SSDs de alta velocidad y capacidad, poco común en el mercado.                                    |
| 2280  | 22 x 80 mm  | SATA, PCIe x4          | 256 GB - 4 TB    | El tamaño más común en PCs de escritorio y laptops modernas.                                     |
| 22110 | 22 x 110 mm | PCIe x4                | 1 TB - 8 TB      | SSDs de alto rendimiento, capacidad máxima; típicamente en servidores.                           |

<div align="center">
  <img
    src="./img/M2_Form-Factors.webp"
    alt="M.2 Factores de Forma"
  >
</div>

##### Interfaz (Tipos de Clave)

Para saber si un M.2 es SATA o NVMe, se puede identificar el tipo de muesca en
el conector, ya que este determina los protocolos soportados:

| Clave                | Protocolos soportados | Dispositivos típicos          | Muesca                                       |
| -------------------- | --------------------- | ----------------------------- | -------------------------------------------- |
| **Key B (Socket 2)** | SATA                  | SSDs M.2 SATA                 | Tiene una muesca a partir del sexto pin      |
| **Key M (Socket 3)** | PCIe x4               | SSDs NVMe de alto rendimiento | Tiene una muesca antes del quinto último pin |
| **Key B+M**          | SATA y PCIe x2        | SSDs M.2 SATA y NVMe          | Tiene las muecas de las claves Key B y Key M |

<div align="center">
  <img
    src="./img/M2_Slot-Types.webp"
    alt="M.2 Tipos de Interfaces"
  >
</div>

## Dispositivos de Almacenamiento Externo

Los **dispositivos de almacenamiento externo** son todos aquellos, que no vienen
instalados en la computadora y que para removerlos es importante desmontarlos
(_unmount_) para evitar pérdida de datos o corrupción del sistema de archivos.

### Memorias USB

Las **memorias USB** también conocidas como **_flash drives_**, **_pendrives_**
o **_thumb drives_** son todas aquellas memorias flash conectadas a través de un
puerto USB y/o un puerto tipo C.

### Tarjetas SD

Las **tarjetas SD** (_Secure Digital_ ) o sus variaciones, **miniSD** o
**microSD** son una variación de memoria flash que son usadas comúnmente en
dispositivos como cámaras, reproductores de música y vídeo, celulares, entre
otros.

## Recursos Recomendados

- [Nate Gentile ― ¿¿POR QUÉ TANTAS MEMORIAS??](https://www.youtube.com/watch?v=IwUq0RiUank)
- [Wikipedia ― External Storage](https://wikipedia.org/wiki/External_storage)
- [Wikipedia ― SD Card](https://wikipedia.org/wiki/SD_card)

## Referencias

- IBM (s.f.). _Hard disk drive (HDD) versus Solid-state drive (SSD): What's the
  difference?_.
  <https://www.ibm.com/think/topics/hard-disk-drive-vs-solid-state-drive>

- Athow, D. (30 de enero de 2025). _Fastest hard drive 2025_.
  <https://www.techradar.com/pro/fastest-hard-drives-of-year>

- Bailejos, L. (02 de Febrero de 2026). _Double Data Rate Memory: A Generational
  Overview of RAM_. <https://www.ninjaone.com/blog/double-data-rate-memory/>

- Editorial Team (19 de diciembre de 2022). _M.2 Slot – What is it?_.
  <https://computermesh.com/m2-slot-on-the-motherboard-explained/>
