# Procesadores

## Tabla de Contenidos

<!--toc:start-->

- [Qué son los Procesadores](#qué-son-los-procesadores)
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
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Qué son los Procesadores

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

## Tipos de Procesadores

Existen varios tipos de procesadores; los más comunes y esenciales dentro de una
computadora son:

- CPU (_Central Processing Unit_)
- GPU (_Graphics Processing Unit_)
- APU (_Accelerated Processing Unit_)

### CPU (_Central Processing Unit_)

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

### GPU (_Graphics Processing Unit_)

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

### APU (_Accelerated Processing Unit_)

Una **APU** es una **CPU con gráficos integrados**. Al igual que la GPU
dedicada, los gráficos integrados permiten procesar imágenes/vídeo, pero
compartiendo los recursos del procesador principal y la memoria RAM del sistema.

## Arquitecturas de una CPU

Una **arquitectura de CPU** es el diseño que define cómo un procesador ejecuta
instrucciones y se comunica con el resto del sistema. Cada arquitectura
establece cómo el procesador entiende y ejecuta las instrucciones de los
programas (mediante el **conjunto de instrucciones** o ISA), cómo organiza su
memoria, y cuántos datos puede procesar simultáneamente (32-bit, 64-bit, etc.).

Existen dos clasificaciones principales de arquitecturas de CPU, cada una con
ventajas y desventajas específicas:

- CISC (_Complex Instruction Set Computing_)
- RISC (_Reduced Instruction Set Computing_)

### Información Resumida sobre CISC y RISC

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

### Información Detallada sobre CISC y RISC

> [!NOTE]
>
> Esta sección la agrego solo para aquellas personas que tengan conocimiento en
> arquitecturas de computadoras y aquellas que quieran profundizar un poco más
> sobre CISC y RISC. No es necesario aprender detalladamente sobre estas
> arquitecturas.

#### CISC (_Complex Instruction Set Computing_)

La arquitectura **CISC** utiliza **instrucciones complejas** que pueden realizar
múltiples operaciones en una sola instrucción. Esto permite escribir programas
que requieren menos instrucciones, pero hace el hardware más complejo.

##### Características Principales de CISC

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

##### Arquitecturas Principales de CISC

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

#### RISC (_Reduced Instruction Set Computing_)

La arquitectura **RISC** utiliza **instrucciones simples** que realizan
operaciones básicas. Aunque requiere más instrucciones para hacer lo mismo que
CISC, el hardware es más simple y consume menos energía.

##### Características Principales de RISC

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

##### Arquitecturas Principales de RISC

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

## Comandos para Consultar Información de la CPU

### Arquitecturas de la CPU

Para visualizar la **arquitectura de la CPU** podemos ejecutar el comando
`arch`, `uname -m` o `uname --machine`:

```console
$ arch
x86_64
$ uname -m
x86_64
$ uname --machine
x86_64
```

### Información Detallada de la CPU

Para visualizar información detallada de la arquitectura de la CPU, podemos
ejecutar el comando `lscpu` o `cat /proc/cpuinfo`:

```console
$ lscpu
Architecture:                            x86_64
CPU op-mode(s):                          32-bit, 64-bit
Address sizes:                           40 bits physical, 48 bits virtual
Byte Order:                              Little Endian
CPU(s):                                  2
On-line CPU(s) list:                     0,1
Vendor ID:                               GenuineIntel
Model name:                              QEMU Virtual CPU version 2.5+
CPU family:                              15
Model:                                   107
Thread(s) per core:                      1
Core(s) per socket:                      2
Socket(s):                               1
[output omitido]
$ cat /proc/cpuinfo
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 15
model           : 107
model name      : QEMU Virtual CPU version 2.5+
stepping        : 1
microcode       : 0x1
cpu MHz         : 1991.998
cache size      : 16384 KB
physical id     : 0
siblings        : 2
core id         : 0
cpu cores       : 2
[output omitido]
```

### Temperatura de la CPU

Para visualizar la temperatura de los núcleos del procesador, podemos hacer uso
del comando `sensors` y `grep` de la siguiente manera:

```console
sensors | grep "^Core"
```

> [!NOTE]
>
> En caso de no tener la herramienta `sensors` pueden instalarla mediante el
> paquete `lm-sensors` (o `lm_sensors`).

## Recursos Recomendados

- [Geeks for Geeks ― RISC vs CISC](https://www.geeksforgeeks.org/computer-organization-architecture/computer-organization-risc-and-cisc/)

- [stomasys ― RISC-V vs ARM](https://www.stromasys.com/resources/risc-v-vs-arm-processors-comparative-analysis/)

## Referencias

- Marijan B. (18 de diciembre de 2025). _x64 vs. x86: Key Differences
  Explained_. <https://phoenixnap.com/kb/x64-vs-x86>

- NetDevGroup (s.f.). _Understanding Computer Hardware_. Linux Essentials.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/3r43CbiEak>
