# Sistemas Operativos

## Tabla de Contenidos

<!--toc:start-->

- [Qué es un Sistema Operativo](#qué-es-un-sistema-operativo)
- [Tipos de Sistemas Operativos](#tipos-de-sistemas-operativos)
- [Qué es un Kernel](#qué-es-un-kernel)
- [Tipos de Kernel](#tipos-de-kernel)
  - [Monolítico](#monolítico)
  - [Microkernel](#microkernel)
  - [Kernel Híbrido](#kernel-híbrido)
- [Referencias](#referencias)
<!--toc:end-->

## Qué es un Sistema Operativo

Un **sistema operativo (SO)** es un conjunto de programas que actúan como
intermediario entre el **hardware** (componentes físicos) y el software
(programas). Sus funciones principales incluyen:

- Gestionar recursos del sistema (CPU, memoria RAM, almacenamiento, dispositivos
  de E/S).
- Proporcionar un entorno para ejecutar aplicaciones.
- Ofrecer interfaces de usuario para interactuar con el dispositivo.

El SO provee **interfaces de usuario**, programas que permiten a los usuarios
interactuar con los servicios del sistema:

## Tipos de Sistemas Operativos

- **Desktop/Escritorio:** enfocados en interactividad y usabilidad para usuarios
  finales. Algunos ejemplos son:
  - Windows
  - macOS
  - Ubuntu
  - Fedora

- **Mobile:** optimizados para pantallas táctiles y recursos limitados. Algunos
  ejemplos son:
  - Android (basado en Linux)
  - iOS (basado en UNIX)
  - HarmonyOS

- **Server/Servidor:** diseñados para alta estabilidad, seguridad y manejo de
  múltiples solicitudes. Algunos ejemplos son:
  - Red Hat Enterprise Linux (RHEL)
  - Windows Server
  - Ubuntu Server

- **Embebidos:** altamente especializados para hardware específico. Algunos
  ejemplos son:
  - Sistemas en routers
  - Smart TVs (Tizen, webOS)
  - Automóviles (QNX)
  - IoT (Raspberry Pi OS)

## Qué es un Kernel

El **kernel** es el **núcleo central del sistema operativo**. Opera en el nivel
más bajo, interactuando directamente con el hardware y gestionando recursos
críticos:

- **Gestión de procesos:** crea, detiene y prioriza programas en ejecución
  (multitarea).

- **Gestión de memoria:** asigna RAM a procesos y maneja memoria virtual (swap).

- **Controladores:** comunica el SO con dispositivos físicos (e.g., tarjetas de
  red, discos duros).

- **Llamadas al sistema:** API para que los programas soliciten servicios del SO
  (e.g., abrir un archivo).

## Tipos de Kernel

### Monolítico

- Todo el kernel (gestión de memoria, drivers, sistema de archivos) se ejecuta
  en un único espacio de memoria.

- Alto rendimiento pero mayor riesgo de fallos (un error puede colapsar todo el
  sistema).
  - Linux
  - FreeBSD
  - MS-DOS

### Microkernel

- Funcionalidad mínima en el kernel (solo gestión básica de procesos y memoria).

- Servicios como drivers o protocolos de red se ejecutan en modo usuario,
  mejorando estabilidad.

- Menor rendimiento debido a la comunicación constante entre componentes.
  - QNX (usado en sistemas médicos y automóviles)
  - MINIX

### Kernel Híbrido

- Combina aspectos de núcleos monolíticos y microkernels.

- Parte del código se ejecuta en modo usuario para mayor estabilidad, pero
  conserva componentes críticos en el kernel para eficiencia.

- Windows NT (Windows 10/11, Windows Server)
- macOS (XNU kernel, basado en Mach y BSD)

## Referencias

- Imran Afzal (s.f.). _What is Linux?_. Complete Linux Training Course to Get
  Your Dream IT Job 2024. Recuperado el 30 de marzo de 2025 de
  <https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/learn/lecture/9176134>

- University of Wollongong (s.f.). _Understanding operating systems_.
  <https://www.uow.edu.au/student/support-services/academic-skills/online-resources/technology-and-software/operating-systems/>

- MaheshShukla1 (septiembre 02, 2025). _Introduction to Linux Operating System_.
  <https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/wiki/Introduction-to-Linux-Operating-System>
