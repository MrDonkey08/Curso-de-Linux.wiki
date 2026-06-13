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

<div align="center">
  <img
    src="./img/Linux-Distros.webp"
    alt="Distribuciones de Linux Populares"
  >
</div>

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

## Cómo Elegir Correctamente una Distribución

Muchos usuarios principiantes de Linux terminan frustrados, decepcionados,
insatisfechos y/o confundidos debido a que cometen el error de elegir
erróneamente una distribución, dejándose llevar por lo que recomiendan en
Internet o tratando de replicar el _setup_ (configuración) de su _streamer_
favorito. Es por ello que a continuación se mencionan algunos de los puntos que
se deben tomar en cuenta al momento de elegir una distribución.

Primero, algo muy importante es que **NO EXISTE UNA "MEJOR DISTRIBUCIÓN PARA
TODO"**. Cada distribución de Linux tiene su propia filosofía, propósito y caso
de uso específico. Algunas están optimizadas para servidores mientras que otras
para escritorio; unas están diseñadas para ser fáciles de usar (algunas ni
siquiera requieren la terminal), otras priorizan el bajo consumo de recursos,
otras están orientadas al gaming, otras a la ciberseguridad, entre muchas más.
Investiga, elige y experimenta con las distribuciones que te convenzan y que
resuelvan tus necesidades.

> [!TIP]
>
> Si deseas experimentar con varias distribuciones, te recomendamos instalarlas
> en máquinas virtuales (e.g., VirtualBox o VMware) para probarlas sin riesgo
> antes de hacer cualquier cambio en tu sistema principal.

Segundo, si eres principiante, **NO COMIENCES CON DISTRIBUCIONES DIFÍCILES COMO
ARCH LINUX**. Para instalar este tipo de distribución necesitas experiencia
previa con Linux, conocimiento de terminal, habilidad para editar archivos de
configuración, crear usuarios, instalar paquetes manualmente, gestionar
particiones e implementar sistemas de archivos. Muchas de estas tareas no solo
son necesarias durante la instalación, sino también en el uso diario del
sistema. Te sugerimos utilizar Arch Linux cuando ya tengas experiencia con Linux
y desees profundizar en su aprendizaje y práctica.

Por último, si aspiras a especializarte en ciberseguridad y eres principiante,
**NO COMIENCES CON DISTRIBUCIONES COMO KALI LINUX O PARROT OS**. Aunque estos
sistemas están optimizados para seguridad ofensiva y análisis forense, el
problema es que automatizan muchas tareas, lo que puede impedirte aprender
conceptos fundamentales de Linux, habilidades críticas para desarrollarte en
esta área. Si tu objetivo es la ciberseguridad, te recomendamos comenzar con una
distribución de propósito general como Ubuntu o Fedora, construir una base
sólida en Linux y posteriormente migrar a estas distribuciones si así lo deseas;
cabe destacar que cualquier distribución puede ser personalizada y utilizada
para la ciberseguridad.

## Tipos de Distribuciones

A continuación se muestran algunas de las distribuciones más populares
categorizadas según sus características o propósito.

> [!IMPORTANT]
>
> Cabe destacar que las distros pueden pertenecer a diferentes categorías, sin
> embargo fueron agregadas solo en la categoría que más destaca.

> [!TIP]
>
> Se recomienda enormemente no quedarse con lo que se describe en esta lista,
> investiguen más sobre estas y más distros y elijan la que más les guste y les
> sirva.

### Distribuciones Fáciles

| Distro                               | Descripción                                                                                  | Basada en |
| ------------------------------------ | -------------------------------------------------------------------------------------------- | --------- |
| [Debian](https://www.debian.org/)    | Estable, versátil y comunidad sólida. Se adhiere a los principios del free software          | -         |
| [Ubuntu](https://ubuntu.com/)        | La distro más popular y con mayor cantidad de software compatible                            | Debian    |
| [Fedora](https://fedoraproject.org/) | Innovadora, para hardware, computación en la nube y contenedores.                            | Red Hat   |
| [Linux Mint](https://linuxmint.com/) | Estable, elegante y eficiente. Disponible con el escritorio Cinnamon, Mate y Xfce            | Ubuntu    |
| [MX Linux](https://mxlinux.org/)     | Estable, elegante y eficiente. Disponible con el escritorio Xfce, KDE y Fluxbox              | Debian    |
| [Deepin](https://www.deepin.org/)    | Seguro, estable y elegante. Desarrollado para otorgar un entorno para la mayoría de usuarios | Ubuntu    |
| [Zorin OS](https://zorin.com/os/)    | Diseñado para transicionar desde Windows/macOS. La versión Pro otorga licencias de software  | Ubuntu    |

### Distribuciones Avanzadas

| Distro                                  | Descripción                                                      | Basada en |
| --------------------------------------- | ---------------------------------------------------------------- | --------- |
| [Arch Linux](https://archlinux.org/)    | Rolling-release, altamente personalizable                        | -         |
| [Gentoo](https://www.gentoo.org/)       | Compilada desde código para máximo control                       | -         |
| [Slackware](https://www.slackware.com/) | Una de las distros más antiguas y minimalistas                   | -         |
| [NixOS](https://nixos.org/)             | Configuración declarativa y reproducible, con rollbacks atómicos | -         |

### Distribuciones Superligeras (<500 MB RAM)

| Distro                                      | Descripción                              | Basada en |
| ------------------------------------------- | ---------------------------------------- | --------- |
| [AntiX](https://antixlinux.com/)            | Minimalista para hardware antiguo        | Debian    |
| [Puppy Linux](https://puppylinux.com/)      | Ultracompacta, ejecutable desde RAM      | -         |
| [Tiny Core](https://www.tinycorelinux.net/) | Mínimo tamaño (~15MB), altamente modular | -         |

### Distribuciones Ligeras (+1 GB RAM)

| Distro                                     | Descripción                                                | Basada en |
| ------------------------------------------ | ---------------------------------------------------------- | --------- |
| [Lubuntu](https://lubuntu.me/)             | Ubuntu con LXQt/LXDE para hardware modesto                 | Ubuntu    |
| [Xubuntu](https://xubuntu.org/)            | Ubuntu con Xfce, equilibrio entre rendimiento y usabilidad | Ubuntu    |
| [Kubuntu](https://kubuntu.org/)            | Ubuntu con software KDE                                    | Ubuntu    |
| [Linux Lite](https://www.linuxliteos.com/) | Diseñada para principiantes de Linux y usuarios de Windows | Ubuntu    |
| [Peppermint OS](https://peppermintos.com/) | Provee un entorno familiar para sistemas de bajos recursos | Debian    |

### Distribuciones para la Ciberseguridad

| Distro                              | Descripción                                                             | Basada en  |
| ----------------------------------- | ----------------------------------------------------------------------- | ---------- |
| [Kali Linux](https://www.kali.org/) | Desarrollado para pentesters e investigadores de seguridad              | Debian     |
| [Parrot OS](https://parrotsec.org/) | Desarrollado para hackers, especialistas en seguridad y desarrolladores | Debian     |
| [BlackArch](https://blackarch.org/) | Desarrollado para pentesters e investigadores de seguridad              | Arch Linux |

### Distribuciones para la Privacidad

| Distro                                | Descripción                                                      | Basada en |
| ------------------------------------- | ---------------------------------------------------------------- | --------- |
| [Tails](https://tails.net/)           | Enfoque en anonimato, ejecutable desde USB                       | Debian    |
| [Whonix](https://www.whonix.org/)     | Aislamiento de red a través de máquinas virtuales                | Debian    |
| [Qubes OS](https://www.qubes-os.org/) | Aísla cada aplicación en su propia VM mediante el hipervisor Xen | Fedora    |

### Distribuciones para el Gaming

| Distro                                            | Descripción                                                                                            | Basada en  |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------- |
| [SteamOS](https://store.steampowered.com/steamos) | Optimizada para Steam y SteamDeck. Garantiza eficiencia y compatibilidad de juegos                     | Arch Linux |
| [Pop!\_OS](https://pop.system76.com/)             | No es desarrollada exclusivamente para juegos, pero incluye soporte para drivers NVIDIA/AMD integrados | Ubuntu     |
| [Garuda Linux](https://garudalinux.org/)          | Optimizada para gaming, con kernels de baja latencia y herramientas como Steam y Lutris preinstaladas  | Arch Linux |

### Distribuciones Enterprise/Servidores

| Distro                                                                                                     | Descripción                                                                       | Basada en |
| ---------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------- |
| [Red Hat Enterprise Linux (RHEL)](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux) | Estándar corporativo basada en suscripciones                                      | -         |
| [CentOS](https://www.centos.org/)                                                                          | Estabilidad empresarial. Descontinuado (CentOS 8 en 2021, CentOS Linux 7 en 2024) | RHEL      |
| [CentOS Stream](https://www.centos.org/centos-stream/)                                                     | Distribución empresarial desarrollada por la comunidad                            | Fedora    |
| [AlmaLinux](https://almalinux.org/)                                                                        | Reemplazo comunitario estable de CentOS 8                                         | CentOS    |
| [Ubuntu Server](https://ubuntu.com/server)                                                                 | Servidores y servicios en la nube                                                 | Ubuntu    |
| [openSUSE](https://www.opensuse.org/)                                                                      | Estabilidad para servidores y empresas                                            | SUSE      |
| [Debian](https://www.debian.org/)                                                                          | Instalación de Debian sin entorno gráfico. Ligera y estable para servidores       | -         |
