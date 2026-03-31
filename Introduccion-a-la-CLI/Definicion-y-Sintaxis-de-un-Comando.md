# Definición y Sintaxis de un Comando

## Tabla de Contenidos

<!--toc:start-->

- [Qué es un Comando](#qué-es-un-comando)
- [Sintaxis de un Comando](#sintaxis-de-un-comando)
  - [Nombre del Comando](#nombre-del-comando)
  - [Opciones](#opciones)
  - [Argumentos](#argumentos)
- [Ejemplo de Comando con Argumentos y Opciones](#ejemplo-de-comando-con-argumentos-y-opciones)
- [Referencias](#referencias)
<!--toc:end-->

## Qué es un Comando

Un **comando** en una _instrucción_ que enviamos a través de la _terminal_ hacia
la _shell_ para que el ordenador realice cierta acción.

El _comando_ puede estar acompañado de _opciones_, _parámetros_ y otros
elementos.

## Sintaxis de un Comando

La sintaxis de un _comando_ puede variar según el tipo y su función, sin embargo
existe una _sintaxis estándar_ que la mayoría de los comandos comparten:

```bash
Comando [opciones] [argumentos]
```

> [!NOTE]
>
> Existen comandos que permiten escribir los _argumentos_ antes de las
> _opciones_.

### Nombre del Comando

La primera parte de un comando es el **nombre del comando** a ejecutar.

### Opciones

Puedes incluir **opciones** (_flags_) para modificar el comportamiento del
comando. Las opciones pueden clasificarse de la siguiente manera:

- **Cortas:** letra de la _flag_. Le precede un guion medio `-`. Puedes incluir
  varias opciones juntando las letras. Por ejemplo:

  ```bash
  ls -a -l
  ls -al
  ```

- **Largas:** nombre descriptivo de la _flag_. Le precede dos guiones medios
  `--`. Por ejemplo:

  ```bash
  ls --all --long
  ```

> [!NOTE]
>
> No todos los comandos siguen esta notación estándar para las opciones. Por
> ejemplo:
>
> ```bash
> find . -name "*.docx"
> tar xvf archivo.tar
> ```

### Argumentos

Los **argumentos** son los datos de entrada sobre los que actúa el comando. Por
ejemplo:

```bash
cat main.c
```

## Ejemplo de Comando con Argumentos y Opciones

```bash
rm -ri archivos
```

## Referencias

- Trailhead (s.f.). _Explore la estructura de comandos y la navegación_.
  Recuperado el 07 de diciembre de 2023 de
  <https://trailhead.salesforce.com/es-MX/content/learn/modules/cli-basics/cli-2>

- UofABioinformaticsHub (s.f.). _Linux Command Structure_. Recuperado el 07 de
  diciembre de 2023 de
  <https://uofabioinformaticshub.github.io/BASH-Intro/notes/extra_command_syntax.html>
