# Distribuciones de Linux

## Tabla de Contenidos

<!--toc:start-->

- [Qué es una Distribución](#qué-es-una-distribución)
- [Distribuciones de Linux Populares](#distribuciones-de-linux-populares)
  - [Debian](#debian)
  - [Ubuntu](#ubuntu)
    - [Variantes de Ubuntu](#variantes-de-ubuntu)
  - [Kali Linux](#kali-linux)
  - [Red Hat](#red-hat)
    - [Variantes de Red Hat](#variantes-de-red-hat)
- [Tipos de Distribuciones](#tipos-de-distribuciones)
  - [Distribuciones Fáciles](#distribuciones-fáciles)
  - [Distribuciones Avanzadas](#distribuciones-avanzadas)
  - [Distribuciones Superligeras (<500 MB RAM)](#distribuciones-superligeras-500-mb-ram)
  - [Distribuciones Ligeras (+1 Gb RAM)](#distribuciones-ligeras-1-gb-ram)
  - [Distribuciones para la Ciberseguridad](#distribuciones-para-la-ciberseguridad)
  - [Distribuciones para la Privacidad](#distribuciones-para-la-privacidad)
  - [Distribuciones para el Gaming](#distribuciones-para-el-gaming)
  - [Distribuciones Enterprise/Servidores](#distribuciones-enterpriseservidores)
  <!--toc:end-->

## Qué es una Distribución

Linux es una **familia de sistemas operativos** personalizables llamados
**distribuciones** (distros), también conocidos como sabores (flavors). Una
**distribución** es un paquete de software compuesto normalmente por:

- Kernel Linux
- Herramientas y librerías GNU
- Herramientas de gestión
- Utilidades
- Software de aplicación
- Documentación
- Package manager (gestor de paquetes)
- Sistemas de ventanas (e.g., X Window System o Wayland)
- Entorno de escritorio

Una distribución se encarga de configurar el almacenamiento, construir el
kernel, instalar drivers, e inclusive de instalar aplicaciones y utilidades para
crear un sistema de cómputo funcional.

## Distribuciones de Linux Populares

Existen una infinidad de distribuciones de Linux. Cada distribución ha sido
desarrollada con ciertos propósitos específicos, por ejemplo, Kali Linux para
ciberseguridad, Debian para estabilidad, RHEL para entornos empresariales y Arch
Linux para ser altamente personalizable.

### Debian

[Debian](https://www.debian.org/index.es.html) es una distro free-source que
utiliza el kernel de Linux. Es conocido por ser estable, seguro y adherirse a
los principios del software libre (_free software_). Utiliza el package manager
**apt** para instalar y actualizar paquetes en línea, y **dpkg** para instalar
paquetes `.deb`.

### Ubuntu

**[Ubuntu](https://ubuntu.com/)** es una distribución open-source basada en
Debian. Es la distribución más popular junto a Debian. Fue creada por
**Canonical**, una compañía que fue creada para hacer crecer a Ubuntu y hacer
dinero al proveer soporte. Utiliza el escritorio Gnome.

#### Variantes de Ubuntu

Ubuntu cuenta con varias variantes:

- **[Lubuntu](https://lubuntu.me/):** versión light de Ubuntu. Enfocado en
  garantizar el mejor rendimiento. Utiliza el escritorio LXQt/LXDE.

- **[Xubuntu](https://xubuntu.org/):** versión de Ubuntu mantenida por la
  comunidad. Enfocado en equilibrar el rendimiento, la usabilidad y la estética.
  Utiliza el escritorio Xfce.

- **[Kubuntu](https://kubuntu.org/):** versión de Ubuntu mantenida por la
  comunidad. Enfocado en proveer software KDE.

### Kali Linux

**[Kali Linux](https://www.kali.org/)** es una distro open-source basada en
Debian. Fue creada principalmente para ser un reemplazo de la distribución
Backtrack. Kali Linux es desarrollada para tareas de seguridad tales como
pruebas de penetración (_penetration testing_ o _pent testing_), investigación
de seguridad, la informática forense, e ingeniería inversa. Kali Linux es la
distribución más popular en el mundo de la ciberseguridad.

### Red Hat

**Red Hat** comenzó como una distribución que introdujo el **Red Hat Package
Manager (RPM)**. Eventualmente fue creada la compañía
**[Red Hat](https://www.redhat.com/es)** con el propósito de comercializar su
distribución a los negocios. Con el pasar del tiempo, Red Hat comenzó a
enfocarse más en aplicaciones de servidores, tal como web y de archivos y lanzó
el **Red Hat Enterprise Linux (RHEL)**.

**[Red Hat Enterprise Linux (RHEL)](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)**
es una distribución open-source comercial enfocada al mundo empresarial. Cuenta
con una versión para servidor y otra para escritorio.

#### Variantes de Red Hat

Además de RHEL, Red Hat cuenta con variantes tales como:

- [Red Hat Enterprise Linux for Workstations](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/workstations)
- [Red Hat Enterprise Linux Server](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/server)
- [Red Hat Enterprise Linux in the cloud](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux/cloud)
- [Red Hat Enterprise Linux AI](https://www.redhat.com/en/products/ai/enterprise-linux-ai)

## Tipos de Distribuciones

A continuación se muestran las distribuciones más populares categorizadas según
sus características o propósito.

> [!IMPORTANT]
>
> Cabe destacar que las distros pueden pertenecer a diferentes categorías, sin
> embargo fueron agregadas solo en la categoría que más destaca.

### Distribuciones Fáciles

| Distro     | Descripción                                                                                  | Basada en |
| ---------- | -------------------------------------------------------------------------------------------- | --------- |
| Debian     | Estable, versátil y comunidad sólida. Se adhiere a los printicipios del free software        | -         |
| Ubuntu     | La distro más popular y con mayor cantidad de software compatible                            | Debian    |
| Fedora     | Innovadora, para hardware, computación en la nube y contenedores.                            | Red Hat   |
| Linux Mint | Estable, elegante y eficiente. Disponible con el escritorio Cinnamon, Mate y Xfce            | Ubuntu    |
| MX Linux   | Estable, elegante y eficiente. Disponible con el escritorio Xfce, KDE y Fluxbox              | Debian    |
| Deepin     | Seguro, estable y elegante. Desarrollado para otorgar un entorno para la mayoría de usuarios | Ubuntu    |
| Zorin OS   | Diseñado para transicionar desde Windows/macOS. La versión Pro otorga licencias de software  | Ubuntu    |

### Distribuciones Avanzadas

| Distro     | Descripción                                    | Basada en |
| ---------- | ---------------------------------------------- | --------- |
| Arch Linux | Rolling-release, altamente personalizable      | -         |
| Gentoo     | Compilada desde código para máximo control     | Enoch     |
| Slackware  | Una de las distros más antiguas y minimalistas | SLS       |

### Distribuciones Superligeras (<500 MB RAM)

| Distro      | Descripción                              | Basada en |
| ----------- | ---------------------------------------- | --------- |
| AntiX       | Minimalista para hardware antiguo        | Debian    |
| Puppy Linux | Ultracompacta, ejecutable desde RAM      | -         |
| Tiny Core   | Mínimo tamaño (~15MB), altamente modular | -         |

### Distribuciones Ligeras (+1 Gb RAM)

| Distro        | Descripción                                                | Basada en |
| ------------- | ---------------------------------------------------------- | --------- |
| Lubuntu       | Ubuntu con LXQt/LXDE para hardware modesto                 | Ubuntu    |
| Xubuntu       | Ubuntu con Xfce, equilibrio entre rendimiento y usabilidad | Ubuntu    |
| Kubuntu       | Ubuntu con software KDE                                    | Ubuntu    |
| Linux Lite    | Diseñada para principiantes de Linux y usuarios de Windows | Ubuntu    |
| Peppermint OS | Provee un entorno familiar para sistemas de bajos recursos | Debian    |

### Distribuciones para la Ciberseguridad

| Distro     | Descripción                                                               | Basada en  |
| ---------- | ------------------------------------------------------------------------- | ---------- |
| Kali Linux | Desarrollado para pentesters e investigadores de seguridad                | Debian     |
| Parrot OS  | Desarrollado para hackers, especialistas en seguridad, desarrolladores... | Debian     |
| BlackArch  | Desarrollado para pentesters e investigadores de seguridad                | Arch Linux |

### Distribuciones para la Privacidad

| Distro   | Descripción                                       | Basada en |
| -------- | ------------------------------------------------- | --------- |
| Tails    | Enfoque en anonimato, ejecutable desde USB        | Debian    |
| Whonix   | Aislamiento de red a través de máquinas virtuales | Debian    |
| Qubes OS | Seguridad por aislamiento (múltiples máquinas)    | Fedora    |

### Distribuciones para el Gaming

| Distro   | Descripción                                                                             | Basada en  |
| -------- | --------------------------------------------------------------------------------------- | ---------- |
| SteamOS  | Optimizada para Steam y SteamDeck. Garantiza eficiencia y compatibilidad de juegos      | Arch Linux |
| Pop!\_OS | No es desarrollada para juegos, pero incluye soporte para drivers NVIDIA/AMD integrados | Ubuntu     |

### Distribuciones Enterprise/Servidores

| Distro                          | Descripción                                            | Basada en |
| ------------------------------- | ------------------------------------------------------ | --------- |
| Red Hat Enterprise Linux (RHEL) | Estándar corporativo basada en suscripciones           | -         |
| CentOS                          | Estabilidad empresarial. Descontinuado en 2021         | RHEL      |
| CentOS Stream                   | Distribución empresarial desarrollada por la comunidad | Fedora    |
| AlmaLinux                       | Reemplazo comunitario estable de CentOS 8              | CentOS    |
| Ubuntu Server                   | Servidores y servicios en la nube                      | Ubuntu    |
| openSUSE                        | Estabilidad para servidores y empresas                 | SUSE      |
