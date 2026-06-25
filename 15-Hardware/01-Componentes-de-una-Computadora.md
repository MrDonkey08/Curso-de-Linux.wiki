# Componentes de una Computadora

## Tabla de Contenidos

<!--toc:start-->

- [Tarjeta Madre](#tarjeta-madre)
- [Procesador](#procesador)
  - [Tipos de Procesadores](#tipos-de-procesadores)
    - [CPU (_Central Processing Unit_)](#cpu-central-processing-unit)
    - [GPU (_Graphics Processing Unit_)](#gpu-graphics-processing-unit)
    - [APU (_Accelerated Processing Unit_)](#apu-accelerated-processing-unit)
  - [Arquitecturas de una CPU](#arquitecturas-de-una-cpu)
    - [Información Resumida sobre CISC y RISC](#información-resumida-sobre-cisc-y-risc)
    - [Información Detallada sobre CISC y RISC](#información-detallada-sobre-cisc-y-risc)
      - [CISC (_Complex Instruction Set Computing_)](#cisc-complex-instruction-set-computing)
        - [Características Principales de CISC](#características-principales-de-cisc)
        - [Arquitecturas Principales de CISC](#arquitecturas-principales-de-cisc)
      - [RISC (_Reduced Instruction Set Computing_)](#risc-reduced-instruction-set-computing)
        - [Características Principales de RISC](#características-principales-de-risc)
        - [Arquitecturas Principales de RISC](#arquitecturas-principales-de-risc)
- [Fuentes de Poder](#fuentes-de-poder)
- [Buses](#buses)
  - [Tipos de Buses](#tipos-de-buses)
    - [PCI (_Peripheral Component Interconnect_)](#pci-peripheral-component-interconnect)
    - [USB (_Universal Serial Bus_)](#usb-universal-serial-bus)
      - [Generaciones de USB](#generaciones-de-usb)
    - [SATA (_Serial ATA (Advanced Technology Attachment)_)](#sata-serial-ata-advanced-technology-attachment)
      - [Modos de Operación de SATA](#modos-de-operación-de-sata)
      - [Generaciones de SATA](#generaciones-de-sata)
    - [PCIe (_PCI Express_)](#pcie-pci-express)
      - [Generaciones de PCIe](#generaciones-de-pcie)
- [Memoria RAM](#memoria-ram)
  - [Memoria DRAM](#memoria-dram)
    - [Generaciones de DRAM](#generaciones-de-dram)
    - [Formatos de DRAM](#formatos-de-dram)
  - [Memoria SRAM](#memoria-sram)
- [Unidades de Almacenamiento](#unidades-de-almacenamiento)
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

## Tarjeta Madre

La **tarjeta madre**, **placa madre** o **_motherboard_** es el componente
encargado de ser el intermediario entre los demás componentes dentro de un
dispositivo de cómputo, permitiendo una correcta comunicación entre ellos. En la
tarjeta madre se conectan componentes tales como la **CPU** (_Central Processing
Unit_), **GPU** (_Graphics Processing Unit_), **RAM** (_Random Access Memory_),
**HDD**/_**SSD**_ (_Hard Disk Drive_/_Solid State Drive_), etc. Dependiendo del
dispositivo de cómputo (e.g., computadora de escritorio, laptop, servidor)
algunos de estos componentes pueden estar integrados en la placa madre
(soldados), mientras que otros componentes pueden estar conectados mediante un
conector, ranura o un cable (modular).

<div align="center">
  <img
    src="./img/Motherboard.webp"
    alt="Tarjeta Madre de una PC de Escritorio"
  >
</div>

> [!NOTE]
>
> - En laptops antiguas las CPU no solían venir soldadas en la placa madre.
> - En computadoras de escritorio y algunas laptops antiguas las CPU son
>   modulares.
> - En computadoras de escritorio, por lo general las RAMs son modulares.
> - En algunas laptops viene la RAM soldada, en otras modular, y en otras ambas,
>   tanto soldada como modular.
> - En la mayoría de dispositivos de cómputo, los dispositivos de almacenamiento
>   (e.g., HDD/SSD) suelen venir modulares, por lo general usando un bus SATA.
>   Es raro encontrar dispositivos con almacenamiento soldado.

## Procesador

Los **procesadores** son aquellos componentes encargados de ejecutar las
instrucciones enviadas a la computadora, con el fin de realizar una tarea. Los
procesadores ejecutan operaciones lógico-aritméticas y se comunican con el resto
de componentes.

> [!NOTE]
>
> Un _procesador_ puede ser mononúcleo (i.e., solo está compuesto por un núcleo)
> o multinúcleo (i.e., está compuesto por varios núcleos). Los núcleos modernos
> también pueden incluir hilos (_threads_), permitiendo ejecución paralela de
> instrucciones mediante multithreading.

### Tipos de Procesadores

Existen varios tipos de procesadores; los más comunes y esenciales dentro de una
computadora son:

- CPU (_Central Processing Unit_)
- GPU (_Graphics Processing Unit_)
- APU (_Accelerated Processing Unit_)

#### CPU (_Central Processing Unit_)

La **CPU**, o **unidad de procesamiento central**, es un **procesador de
propósito general**, es decir, sirve para cualquier tipo de tarea. La mayoría de
programas son ejecutados en este procesador. Las CPUs contienen **registros**
(memoria SRAM muy rápida integrada en el procesador) y **cachés** multinivel
(L1, L2, L3) que almacenan temporalmente datos e instrucciones para acelerar la
ejecución.

<div align="center">
  <img
    src="./img/CPUs.webp"
    alt="CPUs"
  >
</div>

#### GPU (_Graphics Processing Unit_)

La **GPU**, o **unidad de procesamiento gráfica**, es un procesador diseñado
para trabajar con gráficos, es decir, es la encargada de procesar (codificar y
decodificar) las imágenes/vídeo que se muestran a través de un monitor. La GPU
también suele ser utilizada para aceleración por hardware, es decir, para
realizar tareas que involucran un alto grado de paralelismo, debido a que una
GPU cuenta con muchos más núcleos respecto a una CPU. Las GPUs utilizan memoria
especializada como **GDDR** (_Graphics Double Data Rate_), diseñada para alto
ancho de banda en operaciones gráficas.

<div align="center">
  <img
    src="./img/GPU.webp"
    alt="GPU"
  >
</div>

#### APU (_Accelerated Processing Unit_)

Una **APU** es una **CPU con gráficos integrados**. Al igual que la GPU
dedicada, los gráficos integrados permiten procesar imágenes/vídeo, pero
compartiendo los recursos del procesador principal y la memoria RAM del sistema.

### Arquitecturas de una CPU

Una **arquitectura de CPU** es el diseño que define cómo un procesador ejecuta
instrucciones y se comunica con el resto del sistema. Cada arquitectura
establece cómo el procesador entiende y ejecuta las instrucciones de los
programas (mediante el **conjunto de instrucciones** o ISA), cómo organiza su
memoria, y cuántos datos puede procesar simultáneamente (32-bit, 64-bit, etc.).

Existen dos clasificaciones principales de arquitecturas de CPU, cada una con
ventajas y desventajas específicas:

- CISC (_Complex Instruction Set Computing_)
- RISC (_Reduced Instruction Set Computing_)

#### Información Resumida sobre CISC y RISC

Las arquitecturas **CISC (_Complex Instruction Set Computing_)** son utilizadas
principalmente en PCs, laptops, servidores y dispositivos embebidos antiguos,
consolas y, en general, dispositivos de alto rendimiento donde el consumo
energético no es crítico. Se caracterizan por ser más potentes, pero más
complejas y de mayor consumo energético frente a RISC. Las arquitecturas
principales son:

- x86 (32 bits) con fabricantes tales como Intel, AMD y VIA
- x86_64 (64 bits, retrocompatible con x86) con fabricantes tales como Intel y
  AMD

Por otra parte, las arquitecturas **RISC (_Reduced Instruction Set Computing_)**
son utilizadas principalmente en celulares, tablets, algunas PCs y laptops
modernas (e.g., Apple MacBooks con chips M (M1, M2, M3,...)), dispositivos
embebidos y servidores modernos, dispositivos "inteligentes" (relojes,
audífonos, etc.) y, en general, dispositivos de bajo consumo energético. Se
caracterizan por ser más simples y de menor consumo energético frente a CISC.
Entre las arquitecturas principales encontramos:

- ARM con fabricantes tales como Apple, Qualcomm, MediaTek, Samsung, etc.
- RISC-V con fabricantes tales como SiFive, Nuclei, etc.

#### Información Detallada sobre CISC y RISC

> [!NOTE]
>
> Esta sección la agrego solo para aquellas personas que tengan conocimiento en
> arquitecturas de computadoras y aquellas que quieran profundizar un poco más
> sobre CISC y RISC. No es necesario aprender detalladamente sobre estas
> arquitecturas.

##### CISC (_Complex Instruction Set Computing_)

La arquitectura **CISC** utiliza **instrucciones complejas** que pueden realizar
múltiples operaciones en una sola instrucción. Esto permite escribir programas
que requieren menos instrucciones, pero hace el hardware más complejo.

###### Características Principales de CISC

- **Casos de uso**: computadoras de escritorio, laptops, servidores, consolas de
  juegos y otros dispositivos de alto rendimiento donde el consumo energético no
  es crítico.
- **Instrucciones complejas**: una instrucción puede realizar varias operaciones
  (e.g., lectura de memoria, cálculo aritmético, y almacenamiento en memoria en
  una sola instrucción).
- **Código compacto**: los programas ocupan menos espacio en memoria.
- **Mayor consumo energético**: decodificar instrucciones complejas requiere más
  energía.
- **Hardware más complejo**: requiere lógica de control más elaborada.
- **Mejor retrocompatibilidad**: nueva arquitectura suele soportar generaciones
  anteriores.

###### Arquitecturas Principales de CISC

| ISA                   | x86                                                                                           | x86_64                                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Fecha de lanzamiento  | Introducido en 1978                                                                           | Introducido en 2000                                                                                   |
| Creador               | Intel                                                                                         | AMD                                                                                                   |
| Fabricantes           | Intel, AMD y VIA                                                                              | Intel y AMD                                                                                           |
| Origen                | Basado en los procesadores Intel 8086                                                         | Creado como una extensión de la arquitectura x86                                                      |
| Dispositivos          | PCs, laptops y servidores legacy, y dispositivos embebidos antiguos                           | PCs, laptops, consolas y servidores                                                                   |
| Espacio direccionable | 4 GB                                                                                          | 16 EB                                                                                                 |
| Límite de memoria RAM | 4 GB (usable real: ~3.2 GB, debido a direcciones reservadas para hardware)                    | 16 mil millones de GB                                                                                 |
| Velocidad             | Más lento y menos poderoso comparado a x86_64                                                 | Permite un procesamiento de conjuntos grandes de enteros; inherentemente más rápido que x86           |
| Transmisión de datos  | Soporta transmisión paralela de solo 32 bits a través de un bus de 32 bits en una sola pasada | Soporta transmisión paralela de fragmentos de datos más largos a través de un bus de datos de 64 bits |
| Almacenamiento        | Utiliza más registros para separar y almacenar los datos                                      | Almacena grandes cantidades de datos con menos registros                                              |
| Soporte de aplicación | No soporta programas de 64 bits                                                               | Soporta programas de 32 y 64 bits                                                                     |
| Soporte de SO         | Windows XP, Vista, 7, 8, Linux                                                                | Windows XP, Vista, 7, 8, 10, Linux, macOS                                                             |

##### RISC (_Reduced Instruction Set Computing_)

La arquitectura **RISC** utiliza **instrucciones simples** que realizan
operaciones básicas. Aunque requiere más instrucciones para hacer lo mismo que
CISC, el hardware es más simple y consume menos energía.

###### Características Principales de RISC

- **Casos de uso**: smartphones, tablets, algunas laptops modernas (e.g., Apple
  MacBooks con chips M (M1, M2, M3,...)), relojes inteligentes y otros
  dispositivos de bajo consumo energético.
- **Instrucciones simples**: cada instrucción realiza una sola operación
  elemental.
- **Más instrucciones necesarias**: los programas requieren más instrucciones
  para las mismas tareas.
- **Menor consumo energético**: instrucciones simples requieren menos
  decodificación.
- **Hardware más simple**: lógica de control más sencilla y directa.
- **Mayor eficiencia energética**: ideal para dispositivos portátiles.
- **Mejor escalabilidad**: más fácil de mejorar frecuencias de reloj y
  paralelismo.

###### Arquitecturas Principales de RISC

| ISA                   | ARM                                                                         | RISC-V                                                         |
| --------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------- |
| Fecha de lanzamiento  | Introducido en 1985                                                         | Introducido en 2010                                            |
| Creador               | Acorn Computers (ahora ARM Holdings)                                        | UC Berkeley                                                    |
| Fabricantes           | Múltiples bajo licencia (Apple, Qualcomm, MediaTek, Samsung, etc.)          | En crecimiento (SiFive, Nuclei, etc.)                          |
| Dispositivos          | Smartphones, tablets, smartwatches, laptops modernas (M1/M2/M3), servidores | Sistemas embebidos, educación, investigación, dispositivos IoT |
| Espacio direccionable | 32 bits (4 GB) o 64 bits (16 EB), según versión (AArch64 desde ARMv8)       | 32 bits o 64 bits, configurable                                |
| Versiones             | ARMv7, ARMv8, ARMv9 (y posteriores)                                         | RV32I, RV64I, RV128I (base) + extensiones modulares            |
| Velocidad             | Muy optimizado; presente en casi todos los dispositivos móviles             | En desarrollo; rendimiento depende de la implementación        |
| Consumo energético    | Muy bajo; ideal para dispositivos portátiles                                | Muy bajo; arquitectura diseñada para eficiencia                |
| Licencia              | Propietaria; requiere pago a ARM Holdings                                   | Open-source; libre de regalías                                 |
| Compatibilidad        | Versiones posteriores soportan software de versiones anteriores             | Modular; extensiones opcionales según necesidad                |

## Fuentes de Poder

La **fuente de poder**, **fuente de alimentación** o **PSU** (_Power Supply
Unit_) es el componente encargado de convertir la corriente alterna (AC) de la
red eléctrica en corriente continua (DC) a los voltajes requeridos por los
componentes del sistema (e.g., 12 V, 5 V, 3.3 V).

Las fuentes de poder también tienen la función de proteger el equipo ante
sobrevoltajes, fluctuaciones de voltaje y picos eléctricos, garantizando la
estabilidad y seguridad del sistema.

<div align="center">
  <img
    src="./img/PSU.webp"
    alt="Fuentes de Poder"
  >
</div>

## Buses

Un **bus** es una conexión de alta velocidad que permite el intercambio de
información entre computadoras o componentes dentro de una computadora. La
tarjeta madre tiene buses que permiten a los componentes comunicarse entre sí y
a los periféricos (e.g., ratones, teclados, monitores) conectarse al sistema.

### Tipos de Buses

A lo largo de la historia, han existido una infinidad de buses. Dentro del mundo
de las computadoras los más comunes hoy en día son los siguientes:

#### PCI (_Peripheral Component Interconnect_)

El PCI es un bus que permite conectar periféricos en una computadora ―ya sea
internamente o a través de una tarjeta de expansión el cual encaja en un puerto
PCI― tales como tarjetas de sonido, de red (NIC) y de vídeo (GPU).

#### USB (_Universal Serial Bus_)

El USB es el bus actualmente más utilizado por los dispositivos externos tales
como memorias USB, mouse y teclados.

Algo importante a destacar es que USB cuenta con una gran cantidad de puertos
USB. El más común y conocido es el USB-A ―típicamente llamado solo USB―, y el
más moderno USB-C.

<div align="center">
  <img
    src="./img/USB-Ports.webp"
    alt="Conectores USB populares"
    onerror="
      this.onerror = null;
      this.src =
        'https://www.globalwellpcba.com/wp-content/uploads/2025/07/Diagram-showing-types-of-USB-ports-and-connectors-640x389.webp';
    "
  />
</div>

##### Generaciones de USB

| Generación          | También conocido como    | Año  | Ancho de banda máximo                        | Conector típico     | Tamaño de cable | Potencia máxima |
| ------------------- | ------------------------ | ---- | -------------------------------------------- | ------------------- | --------------- | --------------- |
| **USB 1.0**         |                          | 1996 | 1.5 Mbps                                     | USB-A / USB-B       | 3 m             | 2.5 W           |
| **USB 1.1**         |                          | 1998 | 12 Mbps                                      | USB-A / USB-B       | 3 m             | 2.5 W           |
| **USB 2.0**         | High-Speed USB           | 2000 | 480 Mbps                                     | USB-A / Mini-B      | 5 m             | 2.5 W           |
| **USB 3.2 Gen 1**   | USB 3.0<br>USB 3.1 Gen 1 | 2008 | 5 Gbps                                       | USB-A / USB Micro-B | 3 m             | 4.5 W           |
| **USB 3.2 Gen 2**   | USB 3.1<br>USB 3.1 Gen 2 | 2013 | 10 Gbps                                      | USB-A / USB-C       | 3 m             | 100 W           |
| **USB 3.2 Gen 2x2** | USB 3.2                  | 2017 | 20 Gbps                                      | USB-C               | 3 m             | 100 W           |
| **USB4 Gen 2x2**    | USB4 20 Gbps             | 2019 | 20 Gbps                                      | USB-C               | 0.8 m           | 100 W           |
| **USB4 Gen 3x2**    | USB4 40 Gbps             | 2019 | 40 Gbps                                      | USB-C               | 2 m             | 240 W           |
| **USB4 2.0**        |                          | 2022 | 80 Gbps (simétrico)<br>120 Gbps (asimétrico) | USB-C               | 1 m             | 240 W           |

#### SATA (_Serial ATA (Advanced Technology Attachment)_)

**SATA** ―sucesor de PATA (_Parallel ATA_)― es un bus que permite conectar
dispositivos de almacenamiento masivo tales como **HDDs, SSDs y dispositivos
ópticos**.

##### Modos de Operación de SATA

SATA cuenta con varios **modos de operación** los cuales determinan cómo el
controlador de almacenamiento se comunica con los dispositivos de
almacenamiento. Entre ellos se encuentran:

- **Modo IDE (_Integrated Drive Electronics_):** Permite compatibilidad con
  sistemas legacy al emular PATA. Desactiva funciones avanzadas, resultando en
  menor rendimiento.

- **Modo AHCI (_Advanced Host Controller Interface_):** El estándar en sistemas
  modernos. Agrega dos funcionalidades extra: **NCQ (_Native Command Queuing_)**
  y **hot-plugging**.

- **Modo RAID (_Redundant Array of Independent Devices_):** Permite
  configuraciones RAID (e.g., striping o mirroring) mientras típicamente
  mantiene las funciones de AHCI activas.

> [!NOTE]
>
> El modo de operación de los dispositivos de almacenamiento puede ser
> configurado dentro de la configuración del firmware del equipo (i.e.,
> BIOS/UEFI).

##### Generaciones de SATA

| Generación   | Año  | Ancho de banda máximo | Dispositivos típicos                        |
| ------------ | ---- | --------------------- | ------------------------------------------- |
| **SATA I**   | 2003 | 150 MB/s              | HDDs de primera generación                  |
| **SATA II**  | 2004 | 300 MB/s              | HDDs de alto rendimiento, primeros SSDs     |
| **SATA III** | 2008 | 600 MB/s              | SSDs modernos, HDDs, unidades ópticas (ODD) |

> [!NOTE]
>
> Por diseño, el ancho de banda máximo de SATA está limitado a 600 MB/s (SATA
> III). Aunque un SSD sea físicamente capaz de leer o escribir por encima de ese
> límite, la interfaz SATA actúa como cuello de botella. Es por esto que los
> SSDs de alta velocidad utilizan NVMe sobre PCIe en lugar de SATA.

#### PCIe (_PCI Express_)

PCIe ―sucesor de PCI― es un bus serial de alta velocidad que es utilizado para
conectar componentes tales como GPUs, tarjetas de red y unidades NVMe.

##### Generaciones de PCIe

| Generación | Año  | Frecuencia por pista | 1x       | 2x       | 4x      | 8x      | 16x     | Dispositivos típicos                                                                                                 |
| ---------- | ---- | -------------------- | -------- | -------- | ------- | ------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| 1.0/1.1    | 2003 | 2.5 GT/s             | 250 MB/s | 500 MB/s | 1 GB/s  | 2 GB/s  | 4 GB/s  | Tarjetas de red y controladores de almacenamiento legacy                                                             |
| 2.0/2.1    | 2007 | 5 GT/s               | 500 MB/s | 1 GB/s   | 2 GB/s  | 4 GB/s  | 8 GB/s  | Tarjetas de red de gama alta                                                                                         |
| 3.0/3.1    | 2010 | 8 GT/s               | 1 GB/s   | 2 GB/s   | 4 GB/s  | 8 GB/s  | 16 GB/s | SSDs NVMe de primera generación, GPUs de generaciones anteriores (e.g., NVIDIA GTX 10 series, AMD RX 400/500 series) |
| 4.0/4.1    | 2017 | 16 GT/s              | 2 GB/s   | 4 GB/s   | 8 GB/s  | 16 GB/s | 32 GB/s | SSDs NVMe de alta velocidad, GPUs de generación media (e.g., NVIDIA RTX 30/40 series, AMD RX 6000/7000 series)       |
| 5.0        | 2019 | 32 GT/s              | 4 GB/s   | 8 GB/s   | 16 GB/s | 32 GB/s | 64 GB/s | SSDs NVMe Gen 5, aceleradores de IA, GPUs de última generación (e.g., NVIDIA RTX 50 series, AMD RX 9000 series)      |

> [!NOTE]
>
> El número de pistas (_lanes_) varía según el componente: las tarjetas de red
> típicamente utilizan 1 o 4 pistas (x1/x4), las GPUs 16 (x16) y los SSDs NVMe 4
> (x4).

## Memoria RAM

La **memoria RAM**, **memoria principal** o a veces referida simplemente como
**memoria** es una **memoria volátil** (i.e., pierde su información cuando deja
de recibir energía) la cual guarda la información de los programas en ejecución.

En general, existen dos tipos de memorias RAM:

- Memoria DRAM
- Memoria SRAM

<div align="center">
  <img
    src="./img/DRAM-vs-SRAM.webp"
    alt="Memoria DRAM y SRAM"
  >
</div>

### Memoria DRAM

La **memoria DRAM** (_Dynamic Random Access Memory_) es aquella memoria que es
utilizada para guardar los datos de los programas en ejecución. Cuando un
programa se ejecuta, este se carga en la DRAM junto con sus instrucciones, las
variables, los datos de entrada, etc.

> [!NOTE]
>
> Las memorias DRAM requieren un refresco periódico (ciclos de
> lectura/escritura) para mantener sus datos, de ahí el término "dinámico". Este
> mecanismo las hace más densas y baratas comparadas con SRAM.

<div align="center">
  <img
    src="./img/DDR.webp"
    alt="Memoria DRAM"
  >
</div>

#### Generaciones de DRAM

Las generaciones de DRAM son estándares definidos por **JEDEC** (_JEDEC Solid
State Technology Association_) que establecen la arquitectura, voltaje de
operación, velocidad y características eléctricas de los módulos:

| Generación     | Transmisión (MT/s) | Reloj (MHz) | Voltaje   | Cap. máxima | Pines  |
| -------------- | ------------------ | ----------- | --------- | ----------- | ------ |
| DDR1           | 200–400            | 100–200     | 2.5V      | 1GB         | 184    |
| DDR2           | 400–800            | 200–400     | 1.8V      | 4GB         | 240    |
| DDR3           | 800–2133           | 400–1066    | 1.5V      | 16GB        | 240    |
| DDR3L          | 800–2133           | 400–1066    | 1.35V     | 16GB        | 240    |
| DDR4 (DIMM)    | 1600–3200          | 800–1600    | 1.2V      | 64GB        | 288    |
| DDR4 (SO-DIMM) | 1600–3200          | 800–1600    | 1.2V      | 32GB        | 260    |
| DDR4 (LPCAMM)  | 1600–3200          | 800–1600    | 1.2V      | 64GB        | LPCAMM |
| DDR5 (DIMM)    | 3200–8400          | 1600–4200   | 1.05–1.1V | 128GB       | 288    |
| DDR5 (SO-DIMM) | 3200–6400          | 1600–3200   | 1.05–1.1V | 64GB        | 260    |
| DDR5 (LPCAMM)  | 3200–9600          | 1600–4800   | 1.05–1.1V | 128GB       | LPCAMM |

> [!NOTE]
>
> Las generaciones de DDR no son compatibles entre sí, ni en conector ni en
> voltaje. Un módulo DDR4 no puede instalarse en una ranura DDR5 y viceversa.
> DDR5 introduce características como ECC (_Error-Correcting Code_) integrado en
> algunos módulos y mejor eficiencia energética.

<div align="center">
  <img
    src="./img/DDR_Gens.webp"
    alt="Generaciones de DDR"
  >
</div>

#### Formatos de DRAM

- **DIMM** (_Dual In-line Memory Module_): formato estándar para computadoras de
  escritorio. Se caracteriza por tener una longitud de 133.35 mm y dos entallas
  (_notches_) de posicionamiento.

- **SO-DIMM** (_Small Outline Dual In-line Memory Module_): formato estándar
  para laptops, mini PCs, routers, etc. Son más pequeñas que las DIMM, con una
  longitud de 67 mm.

- **MicroDIMM** (_Micro Dual In-line Memory Module_): formato ultra-compacto con
  una longitud de 40-50 mm, usado en dispositivos embebidos, ultra-portátiles y
  sistemas con espacio muy limitado. Menos común en la actualidad, siendo
  gradualmente reemplazado por LPCAMM en dispositivos modernos.

  <div align="center">
    <img
      src="./img/DDR-Formats.webp"
      alt="Formatos de DDR"
    >
  </div>

- **LPCAMM** (_Low-Power Compression Attached Memory Module_): Nuevo formato
  modular para laptops y mini PCs, permitiendo la instalación y actualización de
  memoria RAM sin soldadura. Ofrece mejor densidad que SO-DIMM y se espera que
  sea el estándar futuro para dispositivos móviles.

  <div align="center">
    <img
      src="./img/DRAM_LPCAMM.webp"
      alt="Formatos LPCAMM"
    >
  </div>

### Memoria SRAM

La **memoria SRAM** (_Static Random Access Memory_) es aquel tipo de memoria
utilizada comúnmente en los **registros** de la CPU (memoria ultra-rápida para
la ejecución de instrucciones) y la **memoria caché** (memoria intermedia entre
la DRAM y los registros de la CPU). Es más rápida, más cara y de menor capacidad
frente a las memorias DRAM.

<div align="center">
  <img
    src="./img/SRAM.webp"
    alt="Memoria SRAM"
  >
</div>

La caché de una CPU típicamente se organiza en niveles:

- **L1**: caché más rápida y pequeña (32-128 KB por núcleo), integrada en el
  núcleo del procesador.
- **L2**: caché intermedia (256 KB - 1 MB por núcleo), típicamente privada por
  núcleo.
- **L3**: caché compartida entre múltiples núcleos (4 MB - 64 MB), con latencia
  mayor que L1/L2 pero menor que DRAM.

<div align="center">
  <img
    src="./img/Cache_Levels.webp"
    alt="Arquitectura de la Caché de una CPU"
  >
</div>

## Unidades de Almacenamiento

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

### Dispositivos de Almacenamiento Internos

Los **dispositivos de almacenamiento internos** son todos aquellos que vienen
instalados en la computadora y que para removerlos es necesario apagar la
computadora.

> [!NOTE]
>
> A los dispositivos internos (e.g., CPU, GPU, RAM, HDD, SSD) se les denomina
> **cold-plug** porque requieren apagar el equipo para desconectarse.

#### Unidades de Disco Duro (HDD)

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

##### Formatos de Disco Duro (HDD)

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

##### Velocidad de Rotación

Los discos duros se especifican también por sus RPM (_Revolutions Per Minute_):

- **5400 RPM**: velocidad típica para laptops, genera menos calor y consumo
  energético.
- **7200 RPM**: velocidad estándar para PCs de escritorio, mejor rendimiento.
- **10000 RPM** y **15000 RPM**: velocidades encontradas en servidores y
  almacenamiento empresarial.

##### Buses de los Discos Duros

Los discos duros históricamente han utilizado varios buses (PATA (e.g.,
_Parallel ATA_), IDE). En la actualidad, los más utilizados son SATA I, II y
III, siendo SATA III el más común.

#### Unidades de Estado Sólido (SSD)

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

##### Formato de 2.5"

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

##### Formato M.2

**M.2** es un formato más compacto que el de 2.5". Los módulos M.2 se definen
por su **factor de forma** (dimensiones físicas) y su **tipo de clave**
(interfaz eléctrica).

<div align="center">
  <img
    src="./img/NVMe.webp"
    alt="SSD M.2 NVMe"
  >
</div>

###### Dimensiones (Factor de Forma)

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

###### Interfaz (Tipos de Clave)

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

### Dispositivos de Almacenamiento Externo

Los **dispositivos de almacenamiento externo** son todos aquellos, que no vienen
instalados en la computadora y que para removerlos es importante desmontarlos
(_unmount_) para evitar pérdida de datos o corrupción del sistema de archivos.

#### Memorias USB

Las **memorias USB** también conocidas como **_flash drives_**, **_pendrives_**
o **_thumb drives_** son todas aquellas memorias flash conectadas a través de un
puerto USB y/o un puerto tipo C.

#### Tarjetas SD

Las **tarjetas SD** (_Secure Digital_ ) o sus variaciones, **miniSD** o
**microSD** son una variación de memoria flash que son usadas comúnmente en
dispositivos como cámaras, reproductores de música y vídeo, celulares, entre
otros.

## Recursos Recomendados

- [Geeks for Geeks ― RISC vs CISC](https://www.geeksforgeeks.org/computer-organization-architecture/computer-organization-risc-and-cisc/)
- [Build-Gaming-Computers ― How to Choose a Motherboard for Gaming](http://build-gaming-computers.com/motherboard-faq.html)
- [Nate Gentile ― ¿¿POR QUÉ TANTAS MEMORIAS??](https://www.youtube.com/watch?v=IwUq0RiUank)
- [Puget Systems ― Memory Speed Terminology Guide](https://www.pugetsystems.com/blog/2025/09/05/memory-speed-terminology-guide/)
- [Professional Review ― Qué es un Bus](https://www.profesionalreview.com/2023/05/27/bus-informatica/)
- [P-Shine ― Differences between Thunderbolt Versions](https://www.pshinecable.com/article/what-the-different-of-thunderbolt-1-thunderbolt-2--thunderbolt-3--thunderbolt-4--and-thunderbolt-5.html)
- [PC builds ― RAM Latency Calculator](https://pc-builds.com/ram-latency/)
- [phoenixNap ― x64 vs. x86](https://phoenixnap.com/kb/x64-vs-x86)
- [stomasys ― RISC-V vs ARM](https://www.stromasys.com/resources/risc-v-vs-arm-processors-comparative-analysis/)
- [Wikipedia ― External Storage](https://wikipedia.org/wiki/External_storage)
- [Wikipedia ― SD Card](https://wikipedia.org/wiki/SD_card)

## Referencias

- phoenixNap (25 de abril de 2024). _¿Qué es DRAM (memoria dinámica de acceso
  aleatorio)?_.
  <https://www.phoenixnap.mx/glosario/memoria-din%C3%A1mica-de-acceso-aleatorio-dram>

- phoenixNap (11 de marzo de 2024). _¿Qué es SRAM (memoria estática de acceso
  aleatorio)?_.
  <https://www.phoenixnap.mx/glosario/memoria-est%C3%A1mica-de-acceso-aleatorio-sram>

- Hardzone (03 de septiembre de 2025). _¿Sabes lo que es la memoria RAM de tu
  PC? Por esto es tan importante_.
  <https://hardzone.es/reportajes/que-es/memoria-ram-pc>

- IBM (s.f.). _Hard disk drive (HDD) versus Solid-state drive (SSD): What's the
  difference?_.
  <https://www.ibm.com/think/topics/hard-disk-drive-vs-solid-state-drive>

- Athow, D. (30 de enero de 2025). _Fastest hard drive 2025_.
  <https://www.techradar.com/pro/fastest-hard-drives-of-year>

- Crucial (24 de julio de 2025). _PCIe Speeds And Limitations_.
  <https://www.crucial.com/support/articles-faq-ssd/pcie-speeds-limitations>

- Isaac (27 de mayo de 2023). _¿Sabes qué es un BUS en informática? Te
  explicamos todos los tipos que existen_.
  <https://www.profesionalreview.com/2023/05/27/bus-informatica/>

- Bailejos, L. (02 de Febrero de 2026). _Double Data Rate Memory: A Generational
  Overview of RAM_. <https://www.ninjaone.com/blog/double-data-rate-memory/>

- Editorial Team (19 de diciembre de 2022). _M.2 Slot – What is it?_.
  <https://computermesh.com/m2-slot-on-the-motherboard-explained/>

- Marijan B. (18 de diciembre de 2025). _x64 vs. x86: Key Differences
  Explained_. <https://phoenixnap.com/kb/x64-vs-x86>

- NetDevGroup (s.f.). _Understanding Computer Hardware_. Linux Essentials.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/3r43CbiEak>

- Wikipedia (02 de junio de 2026). _Peripheral Component Interconnect_.
  <https://en.wikipedia.org/wiki/Peripheral_Component_Interconnect>

- Dell (19 de abril de 2019). _Difference Between AHCI Mode vs SATA Mode_.
  <https://www.dell.com/support/kbdoc/en-us/000127508/difference-between-ahci-and-sata>

- Lee A. (02 de julio de 2025). _Tipos de puertos USB: una guía completa_.
  <https://www.globalwellpcba.com/es/tipos-de-puertos-usb/>

- premio (14 de diciembre de 2021). _USB Generations – Different Types of USB
  Generations Fully Explained_.
  <https://premioinc.com/blogs/blog/usb-generations-explained-different-types-of-usb-generations>
