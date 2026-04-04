# Búsqueda de Información de Usuarios y Grupos con `getent`

## El Comando `getent`

El comando `getent` permite obtener entradas de bases de datos soportadas por
las _Name Service Switch_ (NSS) libraries.

## Sintaxis de `getent`

```bash
getent [OPTION...] DATABASE [KEY...]
```

Donde `DATABASE` es el nombre de la base de datos a consultar y `KEY` es el
valor a buscar (e.g., nombre de usuario, UID, nombre de grupo, GID). Si no se
especifica ninguna `KEY`, se muestran todas las entradas de la base de datos.

## Búsqueda de Información de Usuarios y Grupos

### Usuarios

Para buscar información de un usuario en específico se puede consultar las bases
de datos `passwd` y `shadow` con el nombre de usuario o su UID:

```console
$ getent passwd root
$ getent passwd 0
# getent shadow carlos
```

> [!NOTE]
>
> La consulta a `shadow` requiere privilegios de superusuario dado que
> `/etc/shadow` no es legible por usuarios regulares.

### Grupos

De la misma manera, se puede consultar las bases de datos `group` y `gshadow`
con el nombre del grupo o su GID:

```console
$ getent group wheel
$ getent group 998
# getent gshadow wheel
```

> [!NOTE]
>
> La consulta a `gshadow` requiere privilegios de superusuario dado que
> `/etc/gshadow` no es legible por usuarios regulares.

### Mostrar Todas las Entradas de una Base de Datos

Omitiendo la `KEY` se obtienen todas las entradas de la base de datos:

```console
$ getent passwd
$ getent group
# getent shadow
# getent gshadow
```

## Recursos Recomendados

- [Arch Linux Wiki -- Users and Groups](https://wiki.archlinux.org/title/Users_and_groups)
- [getent(1)](https://manned.org/man/getent.1)
- [passwd(5)](https://manned.org/man/passwd.5)
- [shadow(5)](https://manned.org/man/shadow.5)
- [group(5)](https://manned.org/man/group.5)
- [gshadow(5)](https://manned.org/man/gshadow.5)

## Referencias

- Linux man-pages. (27 de junio de 2025). _getent(1)_.
  <https://man.archlinux.org/man/getent.1>
