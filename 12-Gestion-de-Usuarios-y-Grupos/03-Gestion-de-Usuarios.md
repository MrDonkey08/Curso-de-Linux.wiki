# Introducción a la Gestión de Usuarios

## Tabla de Contenidos

<!--toc:start-->

- [Archivos de Gestión de Usuarios](#archivos-de-gestión-de-usuarios)
- [Gestión de Usuarios](#gestión-de-usuarios)
  - [Creación de Usuarios (`useradd`)](#creación-de-usuarios-useradd)
    - [Sintaxis de `useradd`](#sintaxis-de-useradd)
    - [Opciones de `useradd`](#opciones-de-useradd)
    - [Ejemplo de Creación de un Usuario](#ejemplo-de-creación-de-un-usuario)
  - [Consulta de Información de Cuentas de Usuario](#consulta-de-información-de-cuentas-de-usuario)
  - [Modificación de Usuarios (`usermod`)](#modificación-de-usuarios-usermod)
    - [Sintaxis de `usermod`](#sintaxis-de-usermod)
    - [Opciones de `usermod`](#opciones-de-usermod)
    - [Ejemplo de Modificación de un Usuario](#ejemplo-de-modificación-de-un-usuario)
  - [Eliminación de Usuarios (`userdel`)](#eliminación-de-usuarios-userdel)
    - [Sintaxis de `userdel`](#sintaxis-de-userdel)
    - [Opciones de `userdel`](#opciones-de-userdel)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Archivos de Gestión de Usuarios

Como vimos en
[Introducción a los Usuarios y Grupos](./Introduccion-a-los-Usuarios-y-Grupos)
existen una serie de archivos que contienen las bases de datos (_colon-separated
values_) de los usuarios del sistema. Entre ellos se encuentran:

| Archivo (base de datos)                          | Nombre                   | Contenido                                                              |
| ------------------------------------------------ | ------------------------ | ---------------------------------------------------------------------- |
| [`/etc/passwd`](https://manned.org/man/passwd.5) | _the password file_      | Información de las cuentas de usuario                                  |
| [`/etc/shadow`](https://manned.org/man/shadow.5) | _shadowed password file_ | Información confidencial de los usuarios (e.g., contraseñas hasheadas) |

> [!CAUTION]
>
> Se recomienda **NO editar estos archivos manualmente**. Existen utilidades que
> nos permiten gestionar los usuarios evitando agregar información inválida en
> estas bases de datos. Véase [\#Gestión de Usuarios](#gestión-de-usuarios).

## Gestión de Usuarios

### Creación de Usuarios (`useradd`)

El comando `useradd` permite crear usuarios y, opcionalmente, configurar sus
atributos en el momento de la creación.

#### Sintaxis de `useradd`

```bash
useradd [options] LOGIN
```

Donde `LOGIN` es el nombre del usuario a crear.

#### Opciones de `useradd`

| Uso                                   | Descripción                                                                                                                                                           | Ejemplo                                                               |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `useradd LOGIN`                       | Crea el usuario `LOGIN` como usuario normal (i.e., UID dentro del rango `UID_MIN`-`UID_MAX`, definido en el archivo `login.defs`)                                     | `useradd karla`                                                       |
| `useradd -u UID LOGIN`                | Crea el usuario `LOGIN` con el `UID` especificado                                                                                                                     | `useradd -u 1500 carlos`                                              |
| `useradd -m LOGIN`                    | Crea el usuario `LOGIN` y su directorio _home_ en la ruta predeterminada (e.g., `/home/LOGIN`)                                                                        | `useradd -m andres`                                                   |
| `useradd -b PATH LOGIN`               | Crea el usuario `LOGIN` y su directorio _home_ en `PATH/LOGIN`                                                                                                        | `useradd -b /home/marketing rodrigo`                                  |
| `useradd -d PATH LOGIN`               | Crea el usuario `LOGIN` y establece `PATH` como su directorio _home_ (ruta completa, no base)                                                                         | `useradd -d /sysadmin sysadmin`                                       |
| `useradd -G GROUP[,GROUP2,...] LOGIN` | Crea el usuario `LOGIN` y lo agrega a los grupos secundarios especificados (separados por comas)                                                                      | `useradd -G sudo miguel`<br>`useradd -G networking,it maria`          |
| `useradd -c COMMENT LOGIN`            | Crea el usuario `LOGIN` con un comentario en el campo GECOS                                                                                                           | `useradd -c 'Valeria Perez,12-3456-7890,valeria@empresa.com' valeria` |
| `useradd -s SHELL LOGIN`              | Crea el usuario `LOGIN` y establece `SHELL` (ruta hacia el shell) como su shell predeterminado                                                                        | `useradd -s /usr/bin/zsh mario`                                       |
| `useradd -r LOGIN`                    | Crea al usuario `LOGIN` como cuenta del sistema (i.e., sin directorio _home_ y UID dentro del rango `SYS_UID_MIN`-`SYS_UID_MAX`, definido en el archivo `login.defs`) | `useradd -r backups`                                                  |
| `useradd -e YYYY-MM-DD LOGIN`         | Crea el usuario `LOGIN` con fecha de expiración de cuenta `YYYY-MM-DD`. Si se especifica un `-1` o una cadena vacía (`""`), la cuenta no tendrá fecha de expiración   | `useradd -e 2026-12-31 contractor`                                    |

> [!TIP]
>
> Para ver las shells disponibles en el sistema puedes ejecutar cualquiera de
> los siguientes comandos:
>
> ```bash
> chsh -l
> cat /etc/shells
> ```

> [!IMPORTANT]
>
> Al usar la opción `-G`, se producirá un error si alguno de los grupos
> especificados no existe previamente en el sistema.

> [!CAUTION]
>
> Después de crear un usuario, es altamente recomendable asignarle una
> contraseña con el comando `passwd` como método de autenticación al momento de
> iniciar sesión. Véase
> [Ejemplo de Creación de un Usuario](#ejemplo-de-creación-de-un-usuario).

#### Ejemplo de Creación de un Usuario

Se requiere crear al usuario `itzel` que pertenezca a los grupos `devops`,
`developers` y `operations`, con el directorio _home_ `/home/devops/itzel`,
shell predeterminado `/usr/bin/zsh` y un comentario con la siguiente sintaxis,
con campos separados por `,`:

```text
Nombre completo,Rol,Piso,Número telefónico de trabajo (formato 2-4-4)
```

```console
# useradd -G devops,developers,operations \
    -b /home/devops \
    -s /usr/bin/zsh \
    -c 'Itzel Torres Espinoza,Ingeniero en DevOps,3,12-3456-7890' \
    itzel
```

Adicionalmente, se requiere asignarle una contraseña segura. Véase
[Lineamientos para la Creación de Contraseñas](https://github.com/MrDonkey08/Fundamentos-de-Ciberseguridad/blob/main/01-Fundamentos-de-Ciberseguridad/02-Ataques/05-Credenciales-y-contrasenias.md#lineamientos-para-la-creaci%C3%B3n-de-contrase%C3%B1as).

```console
# passwd itzel
New password:
Retype new password:
passwd: password updated successfully
```

### Consulta de Información de Cuentas de Usuario

> [!NOTE]
>
> `LOGIN` es el nombre de la cuenta de usuario. En los comandos que lo aceptan,
> también puede especificarse el `UID` numérico directamente (e.g., `id 1000`).
> Si se omite, el comando aplica al usuario actual.

| Comando                     | Descripción                                                                                              | Ejemplo                                  |
| --------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `getent passwd [LOGIN ...]` | Muestra la entrada de `/etc/passwd` de los usuarios `LOGIN ...`; si se omite, muestra todas las entradas | `getent passwd`<br>`getent passwd root`  |
| `getent shadow [LOGIN ...]` | Muestra la entrada de `/etc/shadow` de los usuarios `LOGIN ...`; si se omite, muestra todas las entradas | `getent shadow`<br>`getent shadow $USER` |
| `echo ~[LOGIN]`             | Muestra el directorio _home_ del usuario `LOGIN`                                                         | `echo ~`<br>`echo ~carlos`               |
| `echo $SHELL`               | Muestra la shell de la sesión actual                                                                     | `echo $SHELL`                            |
| `whoami`<br>`echo $USER`    | Muestra el nombre del usuario actual                                                                     | `whoami`<br>`echo $USER`                 |
| `groups [NEWGROUP]`         | Muestra los grupos a los que pertenecen los usuarios `LOGIN ...`                                         | `id`<br>`id miriam`                      |
| `id [LOGIN]`                | Muestra el UID, el GID primario y los grupos secundarios del usuario `LOGIN`                             | `id`<br>`id miriam`                      |
| `id -u [LOGIN]`             | Muestra el UID del usuario `LOGIN`                                                                       | `id -u`<br>`id -u miriam`                |
| `id -g [LOGIN]`             | Muestra el GID del grupo primario del usuario `LOGIN`                                                    | `id -g`<br>`id -g enrique`               |
| `id -G [LOGIN]`             | Muestra los GIDs de todos los grupos del usuario `LOGIN`                                                 | `id -G`<br>`id -G rosa`                  |
| `id -n -u\|-g\|-G [LOGIN]`  | Muestra el nombre en lugar del número; debe combinarse con `-u`, `-g` o `-G`                             | `id -un`<br>`id -Gn juan`                |

> [!TIP]
>
> Para más información acerca del comando `getent` véase
> [Búsqueda de Información de Usuarios y Grupos con `getent`](./Busqueda-de-Informacion-de-Usuarios-y-Grupos-con-getent.md)
> y [getent(1)](https://manned.org/man/getent.1).

### Modificación de Usuarios (`usermod`)

El comando `usermod` permite modificar los atributos de las cuentas de usuario
existentes en el sistema.

#### Sintaxis de `usermod`

```bash
usermod [options] LOGIN
```

Donde `LOGIN` es el nombre de la cuenta de usuario.

#### Opciones de `usermod`

| Uso                                            | Descripción                                                                                                                                                    | Ejemplo                                          |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `usermod -l NEW_LOGIN LOGIN`                   | Renombra la cuenta `LOGIN` a `NEW_LOGIN`                                                                                                                       | `usermod -l bkps backups`                        |
| `usermod -aG GROUP[,GROUP2,[...GROUPN]] LOGIN` | Agrega al usuario `LOGIN` a los grupos especificados, conservando sus grupos actuales                                                                          | `usermod -aG support ramon`                      |
| `usermod -G GROUP[,GROUP2,[...GROUPN]] LOGIN`  | Agrega al usuario `LOGIN` a los grupos especificados, removiendo a sus grupos actuales (exceptuando a su grupo primario)                                       | `usermod -G databases,development paola`         |
| `usermod -s SHELL LOGIN`                       | Cambia la shell predeterminada del usuario `LOGIN` por `SHELL` (ruta hacia el shell)                                                                           | `usermod -s /usr/bin/fish ricardo`               |
| `usermod -c COMMENT LOGIN`                     | Cambia el comentario del usuario `LOGIN` por `COMMENT`                                                                                                         | `usermod -c 'Administrador de Redes' angel`      |
| `usermod -d HOME_DIR LOGIN`                    | Cambia el directorio _home_ del usuario `LOGIN` a `HOME_DIR` sin mover su contenido                                                                            | `usermod -d /home/it/daniela daniela`            |
| `usermod -md HOME_DIR LOGIN`                   | Cambia el directorio _home_ del usuario `LOGIN` a `HOME_DIR` y mueve el contenido del directorio anterior al nuevo                                             | `usermod -md /home/security/soc/eduardo eduardo` |
| `usermod -e YYYY-MM-DD LOGIN`                  | Cambia la fecha de expiración de la cuenta `LOGIN` a `YYYY-MM-DD`. Si se especifica un `-1` o una cadena vacía (`""`), la cuenta no tendrá fecha de expiración | `usermod -e 2027-01-31 contractor`               |
| `usermod -L LOGIN`                             | Bloquea la cuenta del usuario `LOGIN` deshabilitando su contraseña                                                                                             | `usermod -L itzel`                               |
| `usermod -U LOGIN`                             | Desbloquea la cuenta del usuario `LOGIN`                                                                                                                       | `usermod -U itzel`                               |

> [!NOTE]
>
> `usermod -l` solo renombra la cuenta del usuario. Para reubicar el directorio
> _home_ combínalo con `-md NEW_HOME`. Adicionalmente para renombrar el grupo
> primario ejecuta `groupmod -n NEW_GROUP GROUP`.

#### Ejemplo de Modificación de un Usuario

Se desea renombrar al usuario `admin` como `sysadmin`, cambiar su comentario a
`Administrador de Sistemas` y reubicar su directorio _home_ a `/sysadmin`,
moviendo el contenido actual:

```console
# usermod -l sysadmin \
    -c 'Administrador de Sistemas' \
    -md /sysadmin \
    admin
```

Adicionalmente se desea renombrar su grupo primario de `admin` a `sysadmin`:

```console
# groupmod -n sysadmin admin
```

### Eliminación de Usuarios (`userdel`)

El comando `userdel` permite eliminar una cuenta de usuario y, opcionalmente,
sus archivos asociados.

#### Sintaxis de `userdel`

```bash
userdel [options] LOGIN
```

Donde `LOGIN` es el nombre de la cuenta de usuario.

#### Opciones de `userdel`

| Uso                | Descripción                                                                                                                         | Ejemplo             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| `userdel LOGIN`    | Elimina al usuario `LOGIN`                                                                                                          | `userdel ricardo`   |
| `userdel -r LOGIN` | Elimina al usuario `LOGIN` junto a su directorio _home_ y su _mail spool_ (cola de correo)                                          | `userdel -r andres` |
| `userdel -f LOGIN` | Elimina al usuario `LOGIN` forzosamente, ignorando los chequeos de seguridad. **Esta opción es PELIGROSA y puede dañar el sistema** | `userdel -f itzel`  |

## Recursos Recomendados

- [Arch Linux Wiki -- Users and Groups](https://wiki.archlinux.org/title/Users_and_groups)
- [useradd(8)](https://manned.org/man/useradd.8)
- [usermod(8)](https://manned.org/man/usermod.8)
- [userdel(8)](https://manned.org/man/userdel.8)
- [passwd(5)](https://manned.org/man/passwd.5)
- [shadow(5)](https://manned.org/man/shadow.5)

## Referencias

- Arch Wiki. (28 de febrero de 2026). _Users and Groups_.
  <https://wiki.archlinux.org/title/Users_and_groups>

- shadow-utils. (27 de junio de 2025). _USERADD(8)_.
  <https://man.archlinux.org/man/useradd.8>

- shadow-utils. (27 de junio de 2025). _USERMOD(8)_.
  <https://man.archlinux.org/man/usermod.8>

- shadow-utils. (27 de junio de 2025). _USERDEL(8)_.
  <https://man.archlinux.org/man/userdel.8>
