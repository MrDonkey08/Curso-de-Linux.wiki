# Package Management (Gestión de Paquetes)

## Tabla de Contenidos

<!-- toc -->

- [Qué es el Package Management](#que-es-el-package-management)
- [Conceptos Básicos](#conceptos-basicos)
  - [Dependencias de Software](#dependencias-de-software)
    - [Tipos de Dependencias](#tipos-de-dependencias)
  - [Paquetes](#paquetes)
  - [Repositorios](#repositorios)
- [Tipos de Package Managers (Gestores de Paquetes)](#tipos-de-package-managers-gestores-de-paquetes)
  - [Package Managers de Bajo Nivel](#package-managers-de-bajo-nivel)
  - [Package Managers de Alto Nivel](#package-managers-de-alto-nivel)
- [Formatos de Paquetes](#formatos-de-paquetes)
- [Operaciones Básicas](#operaciones-basicas)
  - [Operaciones Básicas de Package Managers de Bajo Nivel](#operaciones-basicas-de-package-managers-de-bajo-nivel)
  - [Operaciones Básicas de Package Managers de Alto Nivel](#operaciones-basicas-de-package-managers-de-alto-nivel)
- [Ejemplos Prácticos de Uso de Package Managers](#ejemplos-practicos-de-uso-de-package-managers)
  - [1. Instalar un Editor de Texto](#1-instalar-un-editor-de-texto)
  - [2. Buscar Paquetes Relacionados con Desarrollo Web](#2-buscar-paquetes-relacionados-con-desarrollo-web)
  - [3. Actualizar el Sistema Completo](#3-actualizar-el-sistema-completo)
  - [Ejemplo 4: Instalar un Paquete Local](#ejemplo-4-instalar-un-paquete-local)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)

<!-- tocstop -->

## Qué es el Package Management

El **package management**, o **gestión de paquetes** es la tarea de instalar y
dar mantenimiento al software (desinstalar, actualizar, etc.). Antiguamente, la
_gestión de paquetes_ se hacía manualmente. Uno tenía que descargar, compilar el
código fuente, e integrarlo al sistema manualmente. Hoy en día, contamos con
herramientas que nos facilitan la _gestión de paquetes_.

## Conceptos Básicos

### Dependencias de Software

Las **dependencias** son otros paquetes de software que un programa necesita
para funcionar correctamente. Por ejemplo, un reproductor de video puede
depender de bibliotecas de códecs de audio y video. los gestores de paquetes de
alto nivel resuelven automáticamente estas dependencias, instalando todos los
componentes necesarios cuando instalas un programa.

#### Tipos de Dependencias

- **Dependencias obligatorias:** sin estas, el software no puede funcionar
- **Dependencias opcionales:** proporcionan características adicionales
- **Dependencias de desarrollo:** necesarias solo para compilar el software

### Paquetes

Un **paquete** es una unidad de software empaquetada que contiene:

- el programa ejecutable
- Archivos de configuración
- Documentación
- Scripts de instalación/desinstalación
- Metadatos (versión, dependencias, descripción)

### Repositorios

Los **repositorios** son servidores centralizados que almacenan miles de
paquetes. Cada distribución mantiene sus propios repositorios oficiales, y
también existen repositorios de terceros.

Si bien algunos proyectos de software optan por empaquetar y distribuir su
propio software, la mayoría de los paquetes actuales son creados por los
proveedores de distribución y terceros interesados. Los paquetes se ponen a
disposición de los usuarios de una distribución en repositorios centrales que
pueden contener miles de paquetes, cada uno de ellos creado y mantenido
específicamente para la distribución.

## Tipos de Package Managers (Gestores de Paquetes)

Un **package manager**, **package management system**, o **gestor de paquetes**
es un programa que permite gestionar los paquetes de un sistema, permitiendo
realizar tareas tales como instalar, desinstalar, actualizar un paquete,
instalar dependencias, etc.

En general, los _package managers_ se pueden dividir en dos tipos de
herramientas:

### Package Managers de Bajo Nivel

Manejan tareas tales como la instalación y desinstalación de paquetes
individuales. Operan directamente con archivos de paquetes locales y no
resuelven dependencias automáticamente.

**Ejemplos:**

- `dpkg` (Debian/Ubuntu)
- `rpm` (Red Hat/Fedora)

### Package Managers de Alto Nivel

Manejan tareas tales como la instalación y desinstalación de paquetes, búsqueda
de metadatos, resolución automática de dependencias, y gestión de repositorios.

**Ejemplos:**

- `apt` (Debian/Ubuntu)
- `dnf`/`yum` (Red Hat/Fedora)
- `pacman` (Arch Linux)

Estos paquetes se instalan y se gestionan mediante _package managers_ tales
como:

| Package manager | Distribución                                                  |
| --------------- | ------------------------------------------------------------- |
| `apt`           | Debian/Ubuntu y derivadas                                     |
| `pacman`        | Arch Linux y derivadas                                        |
| `dnf/yum`       | Red Hat/Fedora y derivadas. `dnf` es una reescritura de `yum` |

## Formatos de Paquetes

Existen herramientas adicionales que permiten a los desarrolladores (o
mantenedores de paquetes) empaquetar el software en un _package file_
(equivalente a los instaladores `.exe`, o `.msi` en Windows). Por lo general,
estos programas son empaquetados en un formato específico (e.g., `.deb`) para
una distribución (o familia) en concreto (e.g., Ubuntu/Debian).

Un **package file**, en esencia, es un archivo comprimido el cual contiene una
serie de archivos que conforman el paquete de software. Estos archivos
proporcionan información (e.g., metadatos, scripts de pre-instalación y
post-instalación, el binario o script del programa) a los _package managers_.

Estos paquetes son los archivos que permiten a los usuarios instalar y gestionar
el software mediante package managers tales como:

| Package manager | Archivo empaquetado | Distribución               |
| --------------- | ------------------- | -------------------------- |
| `dpkg`          | `.deb`              | Ubuntu/Debian y derivadas  |
| `rpm`           | `.rpm`              | Red Hat/Fedora y derivadas |

## Operaciones Básicas

Dentro de Linux y Unix, existe una infinidad de _package managers_ disponibles
para cada uno de los diferentes sistemas. A continuación se presenta una tabla
con las operaciones básicas de cada uno de los _package managers_ más comunes:

### Operaciones Básicas de Package Managers de Bajo Nivel

| Acción                                                           | dpkg                       | rpm                                      |
| ---------------------------------------------------------------- | -------------------------- | ---------------------------------------- |
| Instalar un paquete                                              | **dpkg** _-i_ pkg.deb      | **rpm** _-i_ pkg.rpm                     |
| Desinstalar un paquete                                           | **dpkg** _-r_ pkg          | **rpm** _-e_ pkg                         |
| Actualizar un paquete                                            | **dpkg** _-i_ pkg.deb      | **rpm** _-U_ pkg.rpm                     |
| Listar paquetes instalados                                       | **dpkg** _-l_ pattern      | **rpm** _-qa_ pattern                    |
| Listar el contenido de un paquete local                          | **dpkg** _-c_ pkg.deb      | **rpm** _-qpl_ pkg.rpm                   |
| Listar el contenido del paquete instalado                        | **dpkg** _-L_ pkg          | **rpm** _-ql_ pkg                        |
| Verificar integridad de paquetes                                 | **dpkg** _-V_ pkg          | **rpm** _-V_ pkg                         |
| Extraer archivos sin instalar                                    | **dpkg** _-x_ pkg.deb dir/ | **rpm2cpio** pkg.rpm \| **cpio** _-idmv_ |
| Mostrar información de un paquete                                | **dpkg** _-I_ pkg.deb      | **rpm** _-qip_ pkg.rpm                   |
| Purgar un paquete removido o instalado, incluyendo configuración | **dpkg** _-P_ pkg          | N/A                                      |
| Instalar un nuevo paquete y asumir _yes_ a todas las preguntas   | **dpkg** _-i --force-all_  | **rpm** _-i --force_                     |

### Operaciones Básicas de Package Managers de Alto Nivel

> [!IMPORTANT]
>
> El comando `apt` es la evolución del antiguo comando `apt-get` y fue
> introducido en Ubuntu 16.04 y Debian 8. En la mayoría de las instrucciones
> puedes sustituir `apt` por `apt-get`; sin embargo, se recomienda usar `apt` si
> tu sistema lo soporta, ya que ofrece:
>
> - Interfaz más moderna y amigable
> - Salida con colores y barras de progreso
> - Combinación de funcionalidades de `apt-get` y `apt-cache`

| Acción                                                         | APT                                                                    | dnf                                                      | yum                    | Pacman                                                                                             |
| -------------------------------------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------- |
| Buscar un paquete                                              | **apt search** pkg                                                     | **dnf search** pkg                                       | **yum search** pkg     | **pacman** _-Ss_ pkg                                                                               |
| Instalar un paquete                                            | **apt install** pkg                                                    | **dnf install** pkg                                      | **yum install** pkg    | **pacman** _-S_ pkg                                                                                |
| Desinstalar un paquete                                         | **apt remove pkg**                                                     | **dnf remove** pkg                                       | **yum remove** pkg     | **pacman** _-R_ pkg                                                                                |
| Actualizar un paquete                                          | **apt install** _-\-only-upgrade_ pkg                                  | **dnf upgrade** pkg                                      | **yum update** pkg     | **pacman** _-S_ pkg                                                                                |
| Actualizar la base de datos del software                       | **apt update**                                                         | **dnf makecache**                                        | **yum makecache**      | **pacman** _-Sy_                                                                                   |
| Actualizar todos los paquetes                                  | **apt upgrade**                                                        | **dnf upgrade**                                          | **yum update**         | **pacman** _-Syu_                                                                                  |
| Mostrar los paquetes instalados                                | **apt list** _-\-installed_                                            | **dnf list** _-\-installed_                              | **yum list** installed | **pacman** _-Q_                                                                                    |
| Mostrar los paquetes actualizables                             | **apt list** _-\-upgradable_                                           | **dnf check-update**                                     | **yum check**-update   | **pacman** _-Qu_                                                                                   |
| Mostrar detalles sobre un paquete                              | **apt show** pkg                                                       | **dnf info** pkg                                         | **yum info** pkg       | **pacman** _-Si_ pkg (repo)<br>**pacman** _-Qi_ pkg (instalado)                                    |
| Remover paquetes y sus dependencias                            | **apt autoremove** pkg                                                 | **dnf remove** pkg                                       | **yum remove** pkg     | **pacman** _-Rs_ pkg                                                                               |
| Remover paquetes y sus archivos de configuración               | **apt purge** pkg                                                      | N/A                                                      | N/A                    | **pacman**-Rn pkg                                                                                  |
| Remover paquetes, dependencias y sus archivos de configuración | **apt autoremove** _-\-purge_ pkg                                      | N/A                                                      | N/A                    | **pacman**-Rns pkg                                                                                 |
| Remover dependencias que ya no son necesarias (_orphaned_)     | **apt autoremove**                                                     | **dnf autoremove**                                       | **yum autoremove**     | **pacman** _-Qdtq_ \| **pacman** _-Rs_ <br>(`-Qdttq` para remover también dependencias opcionales) |
| Limpiar todos los cachés locales                               | **apt autoclean** (remueve solo información obsoleta)<br>**apt clean** | **dnf clean all**                                        | **yum clean all**      | **pacman**-Sc<br>**pacman** _-Scc_                                                                 |
| Alternar confirmaciones manuales                               | **apt** _-\-yes_                                                       | **dnf** _\[-y \| --assumeyes\]_<br>**dnf** _-\-assumeno_ | **yum** _-y_           | **pacman** _-\-confirm_<br>**pacman** _-\-noconfirm_                                               |

## Ejemplos Prácticos de Uso de Package Managers

### 1. Instalar un Editor de Texto

```bash
# En Ubuntu/Debian
sudo apt update
sudo apt install vim

# En Fedora
sudo dnf install vim

# En Arch Linux
sudo pacman -Sy vim
```

### 2. Buscar Paquetes Relacionados con Desarrollo Web

```bash
# En Ubuntu/Debian
apt search "web server"
apt search nginx

# En Fedora
dnf search httpd
dnf search nginx

# En Arch Linux
pacman -Ss nginx
pacman -Ss apache
```

### 3. Actualizar el Sistema Completo

```bash
# En Ubuntu/Debian
sudo apt update && sudo apt upgrade

# En Fedora
sudo dnf upgrade

# En Arch Linux
sudo pacman -Syu
```

### Ejemplo 4: Instalar un Paquete Local

```bash
# Archivo .deb
sudo dpkg -i package.deb
sudo apt install -f  # Corregir dependencias si es necesario

# Archivo .ppm
sudo rpm -i package.rpm
# O
sudo dnf install package.rpm  # Resuelve dependencias automáticamente
```

## Recursos Recomendados

- [Arch Linux Wiki - Tablas comparativas de comandos de varios package managers](https://wiki.archlinux.org/title/Pacman/Rosetta)
- [Wikipedia - Tabla comparativa de comandos de varios package manager](https://en.wikipedia.org/wiki/Package_manager#Comparison_of_commands)

## Referencias

- Shotts, W. (2019). Package Management. _The Linux Command Line_ (2nd ed., pp.
  155-165). No Starch Press.

- Arch Linux Wiki (julio 17, 2025). _pacman/Rosetta_.
  <https://wiki.archlinux.org/title/Pacman/Rosetta>

- Wikipedia (agosto 16, 2025). _Package manager_.
  <https://en.wikipedia.org/wiki/Package_manager>
