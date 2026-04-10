# Cambio de Propiedad y Permisos

## Tabla de Contenidos

<!--toc:start-->

- [Cambio de Propiedad (`chown`)](#cambio-de-propiedad-chown)
  - [Sintaxis de `chown`](#sintaxis-de-chown)
  - [Opciones de `chown`](#opciones-de-chown)
- [Cambio de Permisos (`chmod`)](#cambio-de-permisos-chmod)
  - [Sintaxis de `chmod`](#sintaxis-de-chmod)
  - [Acerca de `chmod`](#acerca-de-chmod)
    - [Representación Octal](#representación-octal)
    - [Representación Simbólica](#representación-simbólica)
  - [Opciones de `chmod`](#opciones-de-chmod)
- [Conclusión](#conclusión)
- [Recursos Recomendados](#recursos-recomendados)
- [Referencias](#referencias)
<!--toc:end-->

## Cambio de Propiedad (`chown`)

El comando `chown` (_change owner_) nos permite cambiar el usuario y/o el grupo
propietario de un archivo o un directorio.

### Sintaxis de `chown`

```bash
chown [OPCIONES]... [PROPIETARIO][:[GRUPO]] ARCHIVO...
chown [OPCIONES]... --reference=ARCHIVO_REF ARCHIVO...
```

### Opciones de `chown`

| Uso                                                                                | Descripción                                                                                                                                                                                           | Ejemplo                                                                                                                |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `chown [PROPIETARIO][:[GRUPO]] ARCHIVO ...`                                        | Cambia el usuario propietario por `PROPIETARIO` y/o el grupo propietario por `GRUPO` de los archivos especificados                                                                                    | `chown root:root /etc/sudoers`<br>`chown gaby tarea.docx`<br>`chown saul: notas.md`<br>`chown :networking escaneo.csv` |
| `chown -R [PROPIETARIO][:[GRUPO]] DIR ...`                                         | Cambia el usuario propietario por `PROPIETARIO` y/o el grupo propietario por `GRUPO` de forma recursiva para el directorio `DIR`                                                                      | `chown -R $USER ~/Documents`<br>`chown -R root:root /root`                                                             |
| `chown -h [PROPIETARIO][:[GRUPO]] ARCHIVO ...`                                     | Cambia el usuario propietario por `PROPIETARIO` y/o el grupo propietario por `GRUPO` de los archivos especificados, afectando a los links simbólicos en sí mismos en lugar del archivo al que apuntan | `chown -h $USER ~/Desktop/*`<br>`chown -Rh :support /home/support/`                                                    |
| `chown --reference=ARCHIVO_REF ARCHIVO ...`                                        | Copia el usuario propietario y el grupo propietario desde `ARCHIVO_REF` y los aplica a los archivos especificados                                                                                     | `chown --reference=/etc/passwd /etc/shadow`                                                                            |
| `chown --from=PROPIETARIO_ACTUAL:GRUPO_ACTUAL [PROPIETARIO][:[GRUPO]] ARCHIVO ...` | Cambia el usuario propietario por `PROPIETARIO` y/o el grupo propietario por `GRUPO` solo en los archivos especificados que coincidan con `PROPIETARIO_ACTUAL` y/o `GRUPO_ACTUAL`                     | `chown -R --from=www-data:www-data nginx:nginx /var/www/html/`                                                         |

## Cambio de Permisos (`chmod`)

### Sintaxis de `chmod`

```bash
chmod [OPTION]... MODE[,MODE]... FILE...
chmod [OPTION]... OCTAL-MODE FILE...
chmod [OPTION]... --reference=RFILE FILE...
```

### Acerca de `chmod`

El comando `chmod` (_change file mode_) nos permite modificar el modo (permisos)
de un archivo. Este comando soporta dos maneras distintas de especificar cambios
del modo.

- Representación octal
- Representación simbólica

#### Representación Octal

> [!NOTE]
>
> Para más información sobre los números octales, binarios y, en general, los
> sistemas numéricos, véase [Sistemas Numéricos](./Sistemas-Numericos)

A continuación se muestra una tabla de las representaciones del _file mode_ en
binario y octal:

| Octal | Binario | File mode |
| :---: | :-----: | :-------: |
|   0   |   000   |   `---`   |
|   1   |   001   |   `--x`   |
|   2   |   010   |   `-w-`   |
|   3   |   011   |   `-wx`   |
|   4   |   100   |   `r--`   |
|   5   |   101   |   `r-x`   |
|   6   |   110   |   `rw-`   |
|   7   |   111   |   `rwx`   |

Como podemos observar en la tabla, los unos del número binario representan la
posición activa del _file mode_, mientras que los ceros la posición inactiva.
Con el comando `chmod` podemos utilizar un número octal de tres dígitos para
establecer el _file mode_, donde:

- El primer dígito octal es el **_owner mode_ (permisos del usuario
  propietario)**.

- El segundo dígito octal es el **_group mode_ (permisos del grupo
  propietario)**.

- El tercer dígito octal es el **_other mode_ (permisos de otros)**.

Por ejemplo, para establecer el _file mode_ `rwxr-xr-x` a un archivo podemos
utilizar el número `755`, por ejemplo:

```console
$ echo -e "#!/usr/bin/python3\n" > /tmp/hello.py
$ echo 'print("¡Hola, mundo!")' >> /tmp/hello.py
$ ls -l
-rw-r--r-- 1 sysadmin sysadmin 43 Apr  6 23:24 /tmp/hello.py
$ chmod 755 /tmp/hello.py
$ ls -l
-rwxr-xr-x 1 sysadmin sysadmin 43 Apr  6 23:24 /tmp/hello.py
$ /tmp/hello.py
¡Hola, mundo!
```

#### Representación Simbólica

La notación simbólica nos permite, a través del `chmod`, modificar el _file
mode_ al especificar qué permisos establecer, agregar o remover del _owner_,
_group_ o _others_. Los símbolos que utiliza para estas tres entidades se
muestran en la siguiente tabla:

| Símbolo | Entidad                               |
| :-----: | ------------------------------------- |
|   `u`   | _owner_ (usuario)                     |
|   `g`   | _group_                               |
|   `o`   | _others_                              |
|   `a`   | _all_ (combinación de `u`, `g` y `o`) |

El formato de la notación simbólica es `[ugoa ...][[-+=][perms ...]...]`, donde
`perms` es cero o más letras del conjunto `rwxXst`, o una letra del conjunto
`ugo`. Si se omite la entidad, se asume `a`. Múltiples _symbolic modes_ pueden
ser proporcionados al separarlos con comas.

En la siguiente tabla se muestran algunos ejemplos de uso de esta notación:

| Notación        | Significado                                                                                                                                                                                         |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `u+x`           | Agrega permisos de ejecución al _owner_                                                                                                                                                             |
| `g=rx`          | Asigna al _group_ los permisos de lectura y ejecución                                                                                                                                               |
| `o-rw`          | Remueve permisos de lectura y escritura a _others_                                                                                                                                                  |
| `a+x`<br>`+x`   | Agrega a todas las entidades el permiso de ejecución                                                                                                                                                |
| `ug=rw`         | Asigna al _owner_ y al _group_ permisos de lectura y escritura                                                                                                                                      |
| `go=u`          | Asigna al _group_ y a _others_ los mismos permisos que el _owner_                                                                                                                                   |
| `o=`            | Remueve todos los permisos a _others_                                                                                                                                                               |
| `+x,u+rw,go-rw` | Agrega a todas las entidades el permiso de ejecución; después agrega al _owner_ el permiso de lectura y escritura; y por último remueve los permisos de lectura y escritura al _group_ y a _others_ |
| `u=rw,og=r`     | Asigna permisos de lectura y escritura al _owner_ y permisos de lectura al _group_ y a _others_. Equivalente a `644`                                                                                |

### Opciones de `chmod`

| Uso                                         | Descripción                                                                                            | Ejemplo                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------- |
| `chmod MODE ARCHIVO ...`                    | Modifica el _file mode_ (permisos) de los archivos especificados                                       | `chmod 644 notas.md`<br>`chmod u=rw,og=r notas.md`                                 |
| `chmod -R MODE DIR`                         | Modifica el _file mode_ (permisos) de forma recursiva para el directorio `DIR`                         | `chmod -R 755 ~/proyectos/`<br>`chmod -R u=rwx,og=rx ~/proyectos/`                 |
| `chmod -v MODE ARCHIVO ...`                 | Muestra un mensaje por cada archivo procesado indicando el cambio realizado                            | `chmod -v 600 id_rsa`<br>`chmod -v u=rw,og= id_rsa`                                |
| `chmod --reference=ARCHIVO_REF ARCHIVO ...` | Copia el _file mode_ desde `ARCHIVO_REF` y lo aplica a los archivos especificados                      | `chmod --reference=/etc/passwd /etc/shadow`                                        |
| `chmod --from=MODE_ACTUAL MODE ARCHIVO ...` | Modifica el _file mode_ solo en los archivos especificados cuyo modo actual coincida con `MODE_ACTUAL` | `chmod --from=644 755 script.sh`<br>`chmod --from=u=rw,og=r u=rwx,og=rx script.sh` |

> [!NOTE]
>
> Solo el usuario propietario del archivo y `root` pueden cambiar los permisos
> con `chmod`. Otros usuarios con privilegios de superusuario (e.g., miembros de
> los grupos `sudo` y/o `wheel`) también pueden hacerlo ejecutando `sudo chmod`.

## Conclusión

`chown` y `chmod` son comandos fundamentales para la administración de acceso en
sistemas Linux. El primero nos permite definir quién es el propietario de un
archivo; el segundo, qué puede hacer con él. Usados en conjunto, nos dan el
control necesario para cumplir con el **principio de menor privilegio (PoLP)**,
garantizando que cada usuario y proceso cuente únicamente con los permisos
estrictamente necesarios para desempeñar su función.

> [!CAUTION]
>
> Evita otorgar permisos de forma indiscriminada, especialmente modos permisivos
> como `777`, y ten especial cuidado con archivos sensibles como archivos de
> configuración, claves privadas y binarios del sistema, ya que una mala
> configuración puede comprometer la integridad y seguridad del sistema
> completo.

Una gestión correcta de propiedad y permisos reduce directamente la superficie
de ataque: si un atacante compromete una cuenta con privilegios mínimos, el daño
que puede causar es considerablemente limitado. En cambio, permisos mal
configurados pueden ser el vector que le permita escalar privilegios o acceder a
información confidencial.

## Recursos Recomendados

- [Sistemas Numéricos](./Sistemas-Numericos)
- [LinuxCommand.org -- Permissions](https://linuxcommand.org/lc3_lts0090.php)
- [chown(1)](https://manned.org/man/chown.1)
- [chmod(1)](https://manned.org/man/chmod.1)

## Referencias

- MacKenzie, D. & Meyering J. (febrero de 2026). _CHOWN(1)_.
  <https://man.archlinux.org/man/chown.1>

- MacKenzie, D. & Meyering J. (febrero de 2026). _CHMOD(1)_.
  <https://man.archlinux.org/man/chmod.1>

- Shotts, W. (2019). Permissions. _The Linux Command Line_ (2nd ed., pp. 84–88).
  No Starch Press.
