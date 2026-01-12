# Los Diferentes Tipos de Shell

## Tabla de Contenidos

<!-- toc -->

- [Shells en Linux y Macos](#shells-en-linux-y-macos)
  - [Predeterminadas](#predeterminadas)
  - [Alternativas](#alternativas)
- [Shells en Windows](#shells-en-windows)
  - [Versiones de Powershell](#versiones-de-powershell)
  - [Alternativas](#alternativas-1)
- [Referencias](#referencias)

<!-- tocstop -->

## Shells en Linux y Macos

### Predeterminadas

- **Bash (Bourne Again Shell):** desarrollado por el proyecto GNU. Bash es el
  shell predeterminado en la mayoría de sistemas UNIX/UNIX-like, incluyendo
  Linux y macOS. Ofrece una amplia gama de características y es ampliamente
  utilizado. Incorpora funciones de Ksh y Csh.

  <div align="center">
    <img
      src="./img/ubuntu-terminal.webp"
      alt="Bash"
    >
  </div>

- **Sh (Bourne Shell):** el shell original de UNIX desarrollado por Bill Boy en
  la _University of California, Berkeley_. Fue el primer shell dentro de los
  sistemas UNIX.

- **Zsh (Z shell):** zsh es otro shell popular que mejora y amplía las
  características de BASH. Zsh ha sido diseñado para un uso interactivo y
  también para ser un lenguaje poderoso de scripting.

### Alternativas

- **Fish (Friendly Interactive Shell):** es un shell que se centra en la
  facilidad de uso y la interactividad. Fish es capaz de proporcionar
  autocompletado a través de las páginas man de nuestro equipo. Fish no es una
  shell POSIX por lo que puede tener problemas de compatibilidad con scripts.
  Fish está disponible para macOS, Linux, BSD y Windows.

- **Ksh (Korn Shell):** ksh es un shell desarrollado por David Korn en los
  laboratorios BELL. Ksh intenta integrar funciones de otras shells tal como SH
  y Csh. Fue desarrollado antes que BASH.

- **Csh (C Shell):** shell que proporciona una sintaxis similar al lenguaje de
  programación C. Es preferido por algunos usuarios, especialmente los
  administradores de red que se sienten cómodos con los conceptos de
  programación de C. El carácter `%` indica su uso.

- **Tcsh:** shell de UNIX retrocompatible con Csh. Es prácticamente Csh con
  completado de archivos y edición de línea de comandos.

- **PowerShell Core:** es una versión multiplataforma de PowerShell que se
  ejecuta en SO's como Windows, Linux y macOS. A partir de la versión 7.0, se le
  cambió el nombre a simplemente PowerShell.

## Shells en Windows

- **CMD (Command Prompt) o Símbolo del Sistema:** cMD es la terminal
  predeterminada en versiones antiguas de Windows. Aunque ha sido superado en
  funcionalidad por PowerShell, todavía está presente por razones de
  compatibilidad.

  <div align="center">
    <img
      src="./img/cmd.webp"
      alt="cmd"
    >
  </div>

- **PowerShell:** el shell más avanzado y potente en el entorno Windows.
  Proporciona capacidades de scripting y administración del sistema más amplias
  que CMD. Es compatible con todos, sino la mayoría de los comandos de **CMD**.
  Además, **PowerShell** admite ciertos comandos de **Bash**.

  <div align="center">
    <img
      src="./img/pwsh.webp"
      alt="CMD"
    >
  </div>

### Versiones de Powershell

- **_Windows PowerShell_ (Powershell 5.1):** versión que viene instalada por
  defecto en _Windows 10_ y _Windows 11_ debido a su estabilidad.

- **PowerShell Core (PowerShell 6.0):** diseñado para ser compatible con
  Windows, Linux y macOS. Continuó evolucionando, y la última versión estable es
  PowerShell 7.x, que es compatible con múltiples plataformas.

- **PowerShell (PowerShell 7.0 y posteriores):** a partir de la versión 7.0,
  Microsoft cambió el nombre de PowerShell Core a simplemente PowerShell para
  reflejar la compatibilidad y la igualdad de características en todas las
  plataformas.

> [!IMPORTANT]
>
> Debido a las deficiencias de CMD, Microsoft convirtió a **PowerShell** en su
> terminal predeterminado en Windows. A pesar de esto, Microsoft no ha removido
> **CMD** de Windows ya que diversos programas antiguos dependen de él para su
> correcto funcionamiento. No obstante, se recomienda utilizar **PowerShell** en
> lugar de **CMD** siempre que sea posible.

### Alternativas

- **[WSL (Windows Subsystem for Linux)](/Instalacion-de-Linux#wsl-windows-subsystem-for-linux):**
WSL no es una shell sino una funcionalidad de Windows que permite correr un
entorno de Linux en Windows 10/11, sin la necesidad de máquinas virtuales o
dual-boot. Esto te permite usar shells en un entorno de Linux en Windows.

  <div align="center">
    <img
      src="./img/wsl.webp"
      alt="CMD"
    >
  </div>

- **Git Bash:** proporciona una interfaz de línea de comandos para Git, y
  también incluye un entorno Bash que permite ejecutar comandos Bash y utilizar
  herramientas de UNIX en Windows.

  <div align="center">
    <img
      src="./img/git-bash.webp"
      alt="Git Bash"
    >
  </div>

- **Cygwin:** proporciona un entorno similar al de UNIX en Windows, incluyendo
  un shell Bash.

  <div align="center">
    <img
      src="./img/cygwin.webp"
      alt="Cygwin"
    >
  </div>

## Referencias

- Contando Bits (marzo 09, 2021). _Descubre Qué es la SHELL de LINUX y BASH
  (Terminal) en 5 Minutos!!. 🐧_. Recuperado el 04 de diciembre de 2023 de
  <https://www.youtube.com/watch?v=YUCXzp8n93U>

- ThioJoe (julio 25, 2020). _Windows Powershell vs Command Prompt: What's The
  Difference Anyway?_. \[Archivo de video\]. YouTube.
  <https://www.youtube.com/watch?v=H0gwnFV_SFs>

- TioJoe (septiembre 07, 2022). _Windows PowerShell vs PowerShell Core - What Is
  It?_. \[Archivo de video\]. YouTube.
  <https://www.youtube.com/watch?v=PqHfuaF2EiY>

- Microsoft (junio 28, 2023). _What is PowerShell?_. Recuperado el 04 de
  diciembre de 2023 de
  <https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.4>

- Microsoft (noviembre 06, 2023). _What is Windows PowerShell?_. Recuperado el
  04 de diciembre de 2023 de
  <https://learn.microsoft.com/en-us/powershell/scripting/windows-powershell/overview?view=powershell-7.4>

- DavidOchoBits (marzo 25, 2019). _Las 5 mejores shell para GNU/Linux_.
  Recuperado el 04 de diciembre de 2023 de
  <https://www.ochobitshacenunbyte.com/2019/03/25/las-5-mejores-shell-para-gnu-linux/>

- Mcfarlin T. (mayo 01, 2018). _A Quick Guide to Shells in macOS_. Recuperado el
  04 de diciembre de 2023 de <https://tommcfarlin.com/shells-in-macos/>

- GNU (s.f.). _GNU BASH_. <https://www.gnu.org/software/bash/>

- geeksforgeeks (diciembre 22, 2022). _Shell Scripting - Difference between Korn
  Shell and Bash shell_. Recuperado el 4 de julio de 2025 de
  <https://www.geeksforgeeks.org/linux-unix/shell-scripting-difference-between-korn-shell-and-bash-shell/>
