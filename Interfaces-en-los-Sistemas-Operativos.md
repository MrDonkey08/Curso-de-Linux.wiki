# Interfaces de Usuario en los Sistemas Operativos

## Tabla de Contenidos

<!--toc:start-->

- [Qué es una Interfaz de Usuario](#qué-es-una-interfaz-de-usuario)
- [Tipos de Interfaces](#tipos-de-interfaces)
  - [Interfaz Gráfica de Usuario (GUI)](#interfaz-gráfica-de-usuario-gui)
  - [Interfaz de Línea de Comandos (CLI)](#interfaz-de-línea-de-comandos-cli)
    - [Terminales](#terminales)
      - [Terminales Físicas (Históricas)](#terminales-físicas-históricas)
        - [Teletipo (TTY)](#teletipo-tty)
        - [Terminal de Vídeo (VT)](#terminal-de-vídeo-vt)
      - [Terminales Modernas](#terminales-modernas)
- [Referencias](#referencias)
<!--toc:end-->

## Qué es una Interfaz de Usuario

En los sistemas operativos (SO), una **interfaz de usuario** es simplemente un
conjunto de programas que permiten a un usuario interactuar y comunicarse con
una computadora.

## Tipos de Interfaces

### Interfaz Gráfica de Usuario (GUI)

La **GUI (Graphic User Interface)** o **interfaz gráfica** es una interfaz
basada en elementos visuales tales como _ventanas, iconos, botones, menús, y
cursores_ con las que el usuario interactúa a través de un _mouse_ o una
_pantalla táctil_ para realizar tareas de manera visual e intuitiva.

<div align="center">
  <img
    src="./img/ubuntu-desktop.webp"
    alt="Escritorio de Ubuntu"
  >
</div>

> [!NOTE]
>
> Existen algunos programas con interfaz gráfica que internamente funcionan con
> comandos que se le envían a una _shell_ en segundo plano. Por ejemplo, el
> programa **GitHub Desktop** utiliza el programa CLI **Git**.

### Interfaz de Línea de Comandos (CLI)

La **CLI (Command Line Interface)**, o **interfaz de línea de comandos** es una
interfaz basada en texto en la que se escriben _comandos_ o _instrucciones_. La
_shell_ interpreta los comandos y _devuelve una respuesta_ o _ejecuta tareas en
el sistema_.

Aunque puede parecer menos amigable e intuitiva para usuarios nuevos, la CLI es
muy _poderosa y flexible_. Los usuarios avanzados la prefieren porque permite:

- Ejecutar tareas rápidamente sin necesidad de navegar por menús
- Automatizar procesos mediante scripts (_shell scripting_)
- Administrar sistemas de forma remota (e.g., telnet, o SSH) o en entornos donde
  no hay GUI disponible

#### Terminales

Históricamente, el término **terminal** se refería a los dispositivos físicos
conectados a un mainframe (computadora gigante). Estos dispositivos mandaban
_comandos o instrucciones_ al mainframe, y este devolvía un resultado.

<div align="center">
  <img
    src="./img/mainframe.webp"
    alt="Mainframe"
  >
</div>

En la actualidad, el término **terminal** se refiere a los programas que proveen
una interfaz para ejecutar comandos llamada **CLI**. Estas terminales envían
comandos a una shell (e.g., bash). La shell interpreta los comandos y devuelve
un resultado a través de la terminal o ejecuta tareas en el sistema.

##### Terminales Físicas (Históricas)

###### Teletipo (TTY)

- **Teletipo (TTY):** dispositivo electromecánico similar a una máquina de
  escribir. Los comandos se escribían en papel, se enviaban al mainframe, y el
  resultado se imprimía. Eran lentos, pero representaban la primera forma de
  interacción remota con una computadora.

  <div align="center">
    <img
      src="./img/tty.webp"
      alt="Teletipo"
    >
  </div>

###### Terminal de Vídeo (VT)

- **Terminal de vídeo (VT):** terminal que sustituye la impresión en papel por
  una **pantalla** (monitor). Los comandos y las respuestas se visualizan
  directamente, y se ingresa texto mediante un teclado. Modelos famosos fueron
  las **VT100** de DEC.

  <div align="center">
    <img
      src="./img/vt.webp"
      alt="Terminal de vídeo VT100"
    >
  </div>

##### Terminales Modernas

- **Terminal virtual:** interfaz integrada en el SO que permite emular múltiples
  sesiones de terminal. Por ejemplo, en sistemas Linux sin entorno gráfico,
  puedes cambiar entre TTYs presionando `Ctrl` + `Alt` + `F1` hasta `F6`.

  <div align="center">
    <img
      src="./img/os-terminal.webp"
      alt="Terminal virtual (tty1)"
    >
  </div>

- **Emulador de terminal o terminal GUI:** aplicación que, a través de una
  interfaz gráfica, provee una CLI. Algunas terminales populares son **GNOME
  Terminal, Konsole, Alacritty, Kitty, y WezTerm**.

  <div align="center">
    <img
      src="./img/ubuntu-terminal.webp"
      alt="GNOME Terminal"
    >
  </div>

## Referencias

- Manz (s.f.). _¿Qué es una terminal?_. Recuperado el 04 de diciembre de 2023 de
  <https://terminaldelinux.com/terminal/introduccion/que-es-terminal/>

- Commit That Line (octubre 11, 2021). _LA TERMINAL: ¿Qué es y para qué sirve?
  \| Introducción a la terminal Ep. 1_. \[Archivo de vídeo\]. YouTube.
  <https://www.youtube.com/watch?v=3xQRR3iNqDQ>

- IONOS (enero 28, 2021). _¿Qué es una interfaz gráfica de usuario (GUI)?_.
  Recuperado el 04 de diciembre de 2023 de
  <https://www.ionos.mx/digitalguide/paginas-web/desarrollo-web/que-es-una-gui/>

- eminwux (abril 29, 2025). _La Transmutación de la Terminal: De la Teletipo al
  Kernel Linux_. \[Archivo de vídeo\]. YouTube.
  <https://www.youtube.com/watch?v=xD8p3PNhChE>
