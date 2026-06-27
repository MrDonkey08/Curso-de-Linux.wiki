# Memoria RAM

## Tabla de Contenidos

<!--toc:start-->

- [Qué es la Memoria RAM](#qué-es-la-memoria-ram)
- [Memoria DRAM](#memoria-dram)
  - [Generaciones de DRAM](#generaciones-de-dram)
  - [Formatos de DRAM](#formatos-de-dram)
- [Memoria SRAM](#memoria-sram)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Qué es la Memoria RAM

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

## Memoria DRAM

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

### Generaciones de DRAM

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

### Formatos de DRAM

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

## Memoria SRAM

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

## Comandos para la Visualización de Memoria del Sistema

### Visualización de Memoria Física y Virtual (swap)

Para visualizar la memoria RAM disponible tanto física como virtual (swap)
podemos ejecutar el comando `free`:

```console
$ free
               total        used        free      shared  buff/cache   available
Mem:          984032      234128      620704        4812      269296      749904
Swap:        1090556           0     1090556
```

Como podemos observar el sistema cuenta con `984032` bytes de memoria RAM
(`Mem`) y `1090556` de memoria virtual (`swap`).

Alternativamente podemos añadir la opción `-b`, `-k`, `-m` o `-g` para
visualizar la memoria en bytes, kibibytes, mebibytes o la opción `-h` para
mostrar cada cantidad en su formato de bytes más apropiado:

```console
$ free -m
               total        used        free      shared  buff/cache   available
Mem:             960         229         605           4         263         731
Swap:           1064           0        1064
$ free -h
               total        used        free      shared  buff/cache   available
Mem:           960Mi       220Mi       613Mi       4.7Mi       263Mi       739Mi
Swap:          1.0Gi          0B       1.0Gi
```

La **memoria swap**, en esencia, es un espacio de una memoria secundaria (e.g.,
HDD, SSD) el cual es configurado para ser usado como memoria principal, es
decir, como si fuese RAM. Esto es útil para cuando la memoria RAM se agota e
inclusive puede permitir a una computadora hibernar.

> [!NOTE]
>
> A diferencia de suspender, hibernar permite al equipo entrar a un modo de
> reposo en el cual no agota energía. Logra esto a través de almacenar la
> información de la memoria principal (e.g., RAM) dentro de una memoria
> secundaria (e.g., un SSD), permitiendo al equipo apagar completamente el
> equipo.

### Visualización de Dispositivos y Archivos swap

La memoria **swap** puede estar definida en archivos swap o particiones swap;
para visualizarlos podemos ejecutar el comando `swapon`:

```console
$ swapon
NAME      TYPE      SIZE USED PRIO
/dev/sda5 partition 1.1G   1M   -2
```

En este caso podemos observar que tenemos la partición `/dev/sda5` (partición 5
del dispositivo `/dev/sda`) configurada como partición swap.

## Recursos Recomendados

- [Nate Gentile ― ¿¿POR QUÉ TANTAS MEMORIAS??](https://www.youtube.com/watch?v=IwUq0RiUank)
- [Puget Systems ― Memory Speed Terminology Guide](https://www.pugetsystems.com/blog/2025/09/05/memory-speed-terminology-guide/)
- [PC builds ― RAM Latency Calculator](https://pc-builds.com/ram-latency/)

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

- Bailejos, L. (02 de Febrero de 2026). _Double Data Rate Memory: A Generational
  Overview of RAM_. <https://www.ninjaone.com/blog/double-data-rate-memory/>
