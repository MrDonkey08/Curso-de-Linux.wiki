# Documentación, Búsqueda y Consulta de Comandos

## Tabla de Contenidos

<!-- toc -->

- [Documentación de Comandos](#documentacion-de-comandos)
- [Búsqueda de Comandos](#busqueda-de-comandos)
- [Consulta de Comandos](#consulta-de-comandos)
- [Referencias](#referencias)

<!-- tocstop -->

## Documentación de Comandos

Los comandos desarrollados para sistemas Unix y Unix-like, como Linux, por lo
general proporcionan documentación que puede incluir información sobre su
propósito, sintaxis, opciones, ejemplos y más. A continuación, se listan algunos
comandos utilizados para consultar dicha documentación:

| Comando                 | Descripción                                                                                                                                                  | Ejemplo                  |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------ |
| `-h`<br>`--help`        | Muchos comandos proporcionan la opción `-h` o `--help`. Estas opciones muestran información básica de uso, incluyendo la sintaxis y las opciones disponibles | `cal -h`<br>`cal --help` |
| `man comando`           | Muestra _man page_ del comando. Se busca en orden por sección: 1, 8, 6, 2, 3, 5, 7, 4, 9, 3p (este orden puede variar según el sistema)                      | `man ls`                 |
| `man [sección] comando` | Muestra el _man page_ correspondiente a una sección específica. Útil cuando el mismo nombre existe en varias secciones                                       | `man 3 printf`           |
| `info comando`          | Muestra la documentación en formato `info`. Suele ser más extensa y estructurada que las _man pages_                                                         | `info mkdir`             |
| `help comando`          | Muestra ayuda sobre los comandos internos (_built-in_) de Bash. Es una utilidad propia del shell, no un ejecutable independiente                             | `help cd`                |

## Búsqueda de Comandos

A veces no recordamos el nombre exacto de un comando. En esos casos, podemos
buscar por palabras clave en las _man pages_ utilizando las siguientes
herramientas:

| Comando              | Descripción                                                                                           | Ejemplo           |
| -------------------- | ----------------------------------------------------------------------------------------------------- | ----------------- |
| `apropos palabra`    | Busca la palabra clave en los encabezados (_headers_) de las _man pages_ (nombre y descripción breve) | `apropos network` |
| `apropos -f palabra` | Muestra únicamente las entradas cuyo **nombre** coincide exactamente con la palabra dada              | `apropos -f grep` |
| `man -k palabra`     | Sinónimo de `apropos`                                                                                 | `man -k passwd`   |
| `whatis palabra`     | Sinónimo de `apropos -f`                                                                              | `whatis grep`     |
| `man -f palabra`     | Sinónimo de `whatis`                                                                                  | `man -f ls`       |

> [!NOTE]
>
> En sistemas modernos, `apropos`, `whatis`, `man -k` y `man -f` hacen uso de
> una base de datos de los manuales, que puede actualizarse con `mandb`.

## Consulta de Comandos

Además de ver documentación, también es útil identificar qué tipo de comando se
está usando, o dónde se encuentra su ejecutable. Para eso existen:

| Comando           | Descripción                                                                                 | Ejemplo        |
| ----------------- | ------------------------------------------------------------------------------------------- | -------------- |
| `type comando`    | Indica el tipo del comando: si es interno (_built-in_), función, alias o ejecutable externo | `type ls`      |
| `which comando`   | Muestra la ruta completa del ejecutable que se ejecutaría (según el `$PATH`)                | `which python` |
| `whereis comando` | Muestra las ubicaciones del binario, el código fuente y las _man pages_ (si existen)        | `whereis ls`   |

## Referencias

- GoalKicker (s.f.). Section 1.4: Basic Linux Utilities. _Linux Notes for
  Professionals_ (pp. 4-5). <https://goalkicker.com/LinuxBook>

- Shotts, W. (2019). Working With Commands. _The Linux Command Line_ (2nd ed.,
  pp. 38-48). No Starch Press.

- NetDevGroup (s.f.). _6.2.4 Man Pages Categorized by Sections_.
  <https://portal.netdevgroup.com/learn/fb477d77-7adb-4d85-8db3-72f500f60315/eng5GheM93/?xid=eyJpZCI6Imx0aTFwMy1sYXVuY2gtZjhiZDFmNTgtNzM4NS00ZmJjLTk2YTgtODc0NmEwMDY3YmVlIiwiY29udGV4dF9pZCI6ImZiNDc3ZDc3LTdhZGItNGQ4NS04ZGIzLTcyZjUwMGY2MDMxNSIsInJvbGUiOiJTIiwidXNlcl9pZCI6IjZiYzBiM2NkYmY1MDRhMTViZDU1NTUyODcwNGFkMjgyIn0:1udtAB:pzr7aYnkXVrQFxh5MvDGcR_NUXal2ev8SHzx_WkO3H8>
