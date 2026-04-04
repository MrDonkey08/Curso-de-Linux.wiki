# Introducción a la Gestión de Grupos

## Tabla de Contenidos

<!--toc:start-->

- [Introducción a la Gestión de Grupos](#introducción-a-la-gestión-de-grupos)
  - [Tabla de Contenidos](#tabla-de-contenidos)
  - [Archivos de Gestión de Grupos](#archivos-de-gestión-de-grupos)
  - [Gestión de Grupos](#gestión-de-grupos)
    - [Creación de Grupos (`groupadd`)](#creación-de-grupos-groupadd)
      - [Sintaxis de `groupadd`](#sintaxis-de-groupadd)
      - [Opciones de `groupadd`](#opciones-de-groupadd)
      - [Ejemplo de Creación de un Grupo](#ejemplo-de-creación-de-un-grupo)
    - [Consulta de Información de Cuentas de Grupo](#consulta-de-información-de-cuentas-de-grupo)
    - [Modificación de Grupos (`groupmod`)](#modificación-de-grupos-groupmod)
      - [Sintaxis de `groupmod`](#sintaxis-de-groupmod)
      - [Opciones de `groupmod`](#opciones-de-groupmod)
      - [Ejemplo de Modificación de un Grupo](#ejemplo-de-modificación-de-un-grupo)
    - [Eliminación de Grupos (`groupdel`)](#eliminación-de-grupos-groupdel)
      - [Sintaxis de `groupdel`](#sintaxis-de-groupdel)
      - [Opciones de `groupdel`](#opciones-de-groupdel)
  - [Recursos Recomendados](#recursos-recomendados)
  - [Referencias](#referencias)
  <!--toc:end-->

## Archivos de Gestión de Grupos

Como vimos en
[Introducción a los Usuarios y Grupos](./Introduccion-a-los-Usuarios-y-Grupos)
existen una serie de archivos que contienen las bases de datos (_colon-separated
values_) de los grupos del sistema. Entre ellos se encuentran:

| Archivo (base de datos)                            | Nombre                | Contenido                                                            |
| -------------------------------------------------- | --------------------- | -------------------------------------------------------------------- |
| [`/etc/group`](https://manned.org/man/group.5)     | _the group file_      | Define los grupos y sus miembros                                     |
| [`/etc/gshadow`](https://manned.org/man/gshadow.5) | _shadowed group file_ | Información confidencial de los grupos (e.g., contraseñas hasheadas) |

> [!CAUTION]
>
> Se recomienda **NO editar estos archivos manualmente**. Existen utilidades que
> nos permiten gestionar los grupos evitando agregar información inválida en
> estas bases de datos. Véase [\#Gestión de Grupos](#gestión-de-grupos).

## Gestión de Grupos

### Creación de Grupos (`groupadd`)

El comando `groupadd` permite crear grupos usando los valores especificados en
el comando más los valores predeterminados del sistema.

#### Sintaxis de `groupadd`

```bash
groupadd [OPTIONS] NEWGROUP
```

Donde `NEWGROUP` es el nombre del grupo a crear.

#### Opciones de `groupadd`

| Uso                                             | Descripción                                                                                                                             | Ejemplo                                  |
| ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `groupadd NEWGROUP`                             | Crea el grupo `NEWGROUP` como grupo normal (i.e., GID dentro del rango `GID_MIN`-`GID_MAX`, definido en `/etc/login.defs`)              | `groupadd devops`                        |
| `groupadd -g GID NEWGROUP`                      | Crea el grupo `NEWGROUP` con el `GID` especificado                                                                                      | `groupadd -g 1500 rh`                    |
| `groupadd -r NEWGROUP`                          | Crea el grupo `NEWGROUP` como grupo del sistema (i.e., GID dentro del rango `SYS_GID_MIN`-`SYS_GID_MAX`, definido en `/etc/login.defs`) | `groupadd -r backups`                    |
| `groupadd -K KEY=VALUE [-K KEY=VALUE ...]`      | Sobreescribe los valores por defecto de `/etc/login.defs` (e.g., `GID_MIN`, `GID_MAX`, `SYS_GID_MIN`, `SYS_GID_MAX`)                    | `groupadd -K GID_MIN=100 -K GID_MAX=499` |
| `groupadd -U USER1[,USER2[...,USERN]] NEWGROUP` | Crea el grupo `NEWGROUP` y agrega a los usuarios especificados como miembros                                                            | `groupadd -U daniela,pablo,cesar soc1`   |

> [!IMPORTANT]
>
> Al usar la opción `-U`, se producirá un error si alguno de los usuarios
> especificados no existe previamente en el sistema.

#### Ejemplo de Creación de un Grupo

Se requiere crear un grupo del sistema llamado `sysbkps` con el `GID` 340 en el
que pertenezcan los usuarios `admin`, `sysadmin` y `dbadmin`:

```console
# groupadd -r -g 340 \
    -U admin,sysadmin,dbadmin \
    sysbkps
```

### Consulta de Información de Grupos

> [!NOTE]
>
> `GROUP` es el nombre del grupo. En los comandos que lo aceptan, también puede
> especificarse el `GID` numérico directamente (e.g., `getent group 1000`). Si
> se omite, el comando muestra todas las entradas.

| Comando                  | Descripción                                                                                     | Ejemplo                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `getent group [GROUP]`   | Muestra la entrada de `/etc/group` del grupo `GROUP`; si se omite, muestra todas las entradas   | `getent group`<br>`getent group wheel`     |
| `getent gshadow [GROUP]` | Muestra la entrada de `/etc/gshadow` del grupo `GROUP`; si se omite, muestra todas las entradas | `getent gshadow`<br>`getent gshadow wheel` |
| `id -g [LOGIN]`          | Muestra el GID del grupo primario del usuario `LOGIN`                                           | `id -g`<br>`id -g carlos`                  |
| `id -G [LOGIN]`          | Muestra los GIDs de todos los grupos del usuario `LOGIN`                                        | `id -G`<br>`id -G carlos`                  |
| `id -Gn [LOGIN]`         | Muestra los nombres de todos los grupos del usuario `LOGIN`                                     | `id -Gn`<br>`id -Gn carlos`                |
| `groups [LOGIN]`         | Muestra los nombres de todos los grupos del usuario `LOGIN`                                     | `groups`<br>`groups carlos`                |

> [!TIP]
>
> Para más información acerca del comando `getent` véase
> [Búsqueda de Información de Usuarios y Grupos con `getent`](./Busqueda-de-Informacion-de-Usuarios-y-Grupos-con-getent.md)
> y [getent(1)](https://manned.org/man/getent.1).

### Modificación de Grupos (`groupmod`)

El comando `groupmod` permite modificar los atributos de los grupos existentes
en el sistema.

#### Sintaxis de `groupmod`

```bash
groupmod [OPTIONS] GROUP
```

Donde `GROUP` es el nombre del grupo a modificar.

#### Opciones de `groupmod`

| Uso                                           | Descripción                                                                                                                   | Ejemplo                                    |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| `groupmod -n NEW_GROUP GROUP`                 | Renombra el grupo `GROUP` a `NEW_GROUP`                                                                                       | `groupmod -n bkps backups`                 |
| `groupmod -g GID GROUP`                       | Cambia el GID del grupo `GROUP` a `GID`. Debe ser un entero positivo único, a menos que se especifique `-o`                   | `groupmod -g 1200 it`                      |
| `groupmod -aU USER1[,USER2[...,USERN]] GROUP` | Agrega a los usuarios especificados al grupo `GROUP`, conservando a sus miembros actuales                                     | `groupmod -aU fernanda,gerardo,elisa soc1` |
| `groupmod -U USER1[,USER2[...,USERN]] GROUP`  | Establece los miembros del grupo `GROUP` a los usuarios especificados, removiendo a cualquier miembro no incluido en la lista | `groupmod -U oscar,fatima support`         |

> [!WARNING]
>
> `-aU` siempre debe usarse junto con `-U`. Usar `-U` sin `-a` reemplaza
> completamente la lista de miembros del grupo.

#### Ejemplo de Modificación de un Grupo

Se desea modificar el grupo `backups`, cambiando su nombre a `sysbackups`, su
GID a 423 y agregando a los usuarios `fabian`, `jorge` y `jessica` sin remover
sus miembros actuales:

```console
# groupmod -n sysbackups \
    -g 423 \
    -aU fabian,jorge,jessica \
    backups
```

### Eliminación de Grupos (`groupdel`)

El comando `groupdel` permite eliminar un grupo, removiendo todas las
referencias a dicho grupo en los archivos de cuentas del sistema.

#### Sintaxis de `groupdel`

```bash
groupdel [OPTIONS] GROUP
```

Donde `GROUP` es el nombre del grupo a eliminar.

#### Opciones de `groupdel`

| Uso                 | Descripción                                                                             | Ejemplo               |
| ------------------- | --------------------------------------------------------------------------------------- | --------------------- |
| `groupdel GROUP`    | Elimina el grupo `GROUP`                                                                | `groupdel warehouse`  |
| `groupdel -f GROUP` | Elimina el grupo `GROUP` forzosamente, incluso si es el grupo primario de algún usuario | `groupdel -f brandon` |

> [!CAUTION]
>
> No es posible eliminar un grupo que sea el grupo primario de un usuario
> activo, a menos que se use `-f`. Antes de eliminar un grupo, se recomienda
> verificar con `getent group GROUP` que ningún usuario lo tenga como grupo
> primario.

## Recursos Recomendados

- [Arch Linux Wiki -- Users and Groups](https://wiki.archlinux.org/title/Users_and_groups)
- [groupadd(8)](https://manned.org/man/groupadd.8)
- [groupmod(8)](https://manned.org/man/groupmod.8)
- [groupdel(8)](https://manned.org/man/groupdel.8)
- [group(5)](https://manned.org/man/group.5)
- [gshadow(5)](https://manned.org/man/gshadow.5)

## Referencias

- Arch Wiki. (28 de febrero de 2026). _Users and Groups_.
  <https://wiki.archlinux.org/title/Users_and_groups>

- shadow-utils. (27 de junio de 2025). _GROUPADD(8)_.
  <https://man.archlinux.org/man/groupadd.8>

- shadow-utils. (27 de junio de 2025). _GROUPMOD(8)_.
  <https://man.archlinux.org/man/groupmod.8>

- shadow-utils. (27 de junio de 2025). _GROUPDEL(8)_.
  <https://man.archlinux.org/man/groupdel.8>
