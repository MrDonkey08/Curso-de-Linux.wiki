# Sistemas Operativos

## Tabla de Contenidos

<!--toc:start-->

- [Qué es un Sistema Operativo](#qué-es-un-sistema-operativo)
- [Tipos de Sistemas Operativos](#tipos-de-sistemas-operativos)
- [Qué es un Kernel](#qué-es-un-kernel)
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

## Tipos de Sistemas Operativos

- **Desktop/Escritorio:** enfocados en interactividad y usabilidad para usuarios
  finales. Algunos ejemplos son Windows, macOS y Linux (distros como Ubuntu,
  Fedora, Debian).

  <div align="center">
    <img
      src="./img/OS_Desktop.webp"
      alt="Sistemas Operativos de Escritorio"
    >
  </div>

- **Mobile:** optimizados para pantallas táctiles y recursos limitados. Algunos
  ejemplos son Android (basado en Linux), iOS (basado en UNIX), HarmonyOS y
  Windows Phone.

  <div align="center">
    <img
      src="./img/OS_Smartphone.webp"
      alt="Sistemas Operativos para Celulares"
    >
  </div>

- **Server/Servidor:** diseñados para alta estabilidad, seguridad y manejo de
  múltiples solicitudes. Algunos ejemplos son Windows server, Linux (distros
  como Ubuntu Server, Debian Server, RedHat Enterprise Linux (RHEL)), macOS
  server y FreeBSD.

  <div align="center">
    <img
      src="./img/OS_Server.webp"
      alt="Sistemas Operativos para Sevidores"
    >
  </div>

- **Embebidos:** altamente especializados para hardware y propósito específico.
  Por ejemplo:
  - Cisco IOS, RouterOS, Zynos para dispositivos de red (routers, switches,
    firewalls, etc.)
  - Tizen, webOS para SmartTVs
  - QNX, Android Automotive y Free-RTOS para Automóviles
  - Ubuntu Core OS, RIOT OS, Tiny OS y IoT (Raspberry Pi OS)

  <div align="center">
    <img
      src="./img/OS_Embedded.webp"
      alt="Sistemas Operativos para Dispositivos Embebidos"
    >
  </div>

## Qué es un Kernel

El **kernel** es el **núcleo central del sistema operativo**. Opera en el nivel
más bajo, interactuando directamente con el hardware y gestionando recursos
críticos.

<div align="center">
<img
  src="./img/OS_Privilege-Rings.webp"
  alt="Capas del Sistema Operativo (Anillos de Privilegios)"
>
</div>

Entre las principales funciones del kernel se encuentran:

- **Gestión de procesos:** crea, detiene y prioriza programas en ejecución
  (multitarea).
- **Gestión de memoria:** asigna RAM a procesos y maneja memoria virtual (swap).
- **Controladores:** comunica el SO con dispositivos físicos (e.g., tarjetas de
  red, discos duros).
- **Llamadas al sistema:** API para que los programas soliciten servicios del SO
  (e.g., abrir un archivo).

## Recursos Recomendados

- [Core Dumped](https://www.youtube.com/@CoreDumpped/videos)

## Referencias

- Imran Afzal (s.f.). _What is Linux?_. Complete Linux Training Course to Get
  Your Dream IT Job 2024. Recuperado el 30 de marzo de 2025 de
  <https://www.udemy.com/course/complete-linux-training-course-to-get-your-dream-it-job/learn/lecture/9176134>

- University of Wollongong (s.f.). _Understanding operating systems_.
  <https://www.uow.edu.au/student/support-services/academic-skills/online-resources/technology-and-software/operating-systems/>

- MaheshShukla1 (septiembre 02, 2025). _Introduction to Linux Operating System_.
  <https://github.com/MaheshShukla1/Linux-Basic-to-Advanced-Notes/wiki/Introduction-to-Linux-Operating-System>

- GeeksforGeeks (23 de julio de 2025). _IoT Operating Systems_.
  <https://www.geeksforgeeks.org/operating-systems/iot-operating-systems/>

- viable.works (s.f.). _Automotive OS Comparison: Comprehensive Guide to Vehicle
  Operating Systems (Q1/2026)_.
  <https://viable.works/sdv/automotive_os_comparison/index.html>
