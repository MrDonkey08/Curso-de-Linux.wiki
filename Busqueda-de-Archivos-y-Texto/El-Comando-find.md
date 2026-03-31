# El Comando `find`

## Acerca del Comando `find`

El comando **find** es un comando que busca recursivamente archivos que
coincidan con cierto criterio de búsqueda (e.g., nombre del archivo, tipo de
archivo, propietario, tamaño, etc.). Al encontrar archivos que cumplan con dicho
criterio, por defecto imprime la ruta de dichos archivos. También puede realizar
acciones sobre los archivos encontrados.

## Sintaxis del Comando `find`

**find** \[opciones\] \[directorio ...\] \{expresión\} \[acciones\]

> [!NOTE]
>
> Donde la `expresión` hace referencia a los criterios de búsqueda.

## Opciones para la Expresión (Criterios de Búsqueda)

A continuación se encuentran algunas de las opciones más comunes para la
expresión (criterios de búsqueda).

| Opción                         | Descripción                                                                                                                                                                                                   | Ejemplo                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| _-name_ patrón                 | El nombre del archivo coincide con el patrón especificado (sensible a mayúsculas).                                                                                                                            | `-name "*.log"`<br>`-name "archivo.txt"`        |
| _-iname_ patrón                | El nombre del archivo coincide con el patrón especificado ignorando mayúsculas (_case insensitive_).                                                                                                          | `-iname "*.LOG"`<br>`-iname "README*"`          |
| _-user_ usuario\|UID           | Coincide con el usuario o UID propietario del archivo.                                                                                                                                                        | `-user root`<br>`-user 1000`                    |
| _-group_ grupo\|GID            | Coincide con el grupo o GID del grupo propietario del archivo.                                                                                                                                                | `-group sudo`<br>`-group 1001`                  |
| _-size_ n\[cwbkMG\]            | Coincide con el tamaño especificado. El sufijo indica la unidad: `c` bytes, `w` palabras de 2 bytes, `b` bloques de 512 B, `k` KiB, `M` MiB, `G` GiB. Usar `+n` para mayor que y `-n` para menor que.         | `-size +10M`<br>`-size -1k`                     |
| _-perm_ modo                   | Coincide con los permisos indicados en notación simbólica u octal.                                                                                                                                            | `-perm 644`<br>`-perm -u+x`                     |
| _-type_ b\|c\|d\|p\|f\|l\|s\|D | Coincide con el tipo de archivo: `f` archivo regular, `d` directorio, `l` enlace simbólico, `b` dispositivo de bloque, `c` dispositivo de caracteres, `p` tubería nombrada, `s` socket, `D` puerta (Solaris). | `-type f`<br>`-type d`                          |
| _-newer_ archivo               | Coincide con archivos modificados más recientemente que el archivo de referencia.                                                                                                                             | `-newer /etc/passwd`<br>`-newer referencia.txt` |
| _-atime_ n                     | Coincide con archivos cuyo último acceso fue hace exactamente `n` días. Usar `+n` para más de `n` días y `-n` para menos.                                                                                     | `-atime -7`<br>`-atime +30`                     |
| _-mtime_ n                     | Coincide con archivos cuya última modificación del contenido fue hace `n` días.                                                                                                                               | `-mtime -1`<br>`-mtime +90`                     |
| _-ctime_ n                     | Coincide con archivos cuyo último cambio de metadatos (permisos, propietario, etc.) fue hace `n` días.                                                                                                        | `-ctime -7`<br>`-ctime +14`                     |

### Operadores para las Expresiones (Criterios de Búsqueda)

Puedes combinar expresiones usando operadores lógicos. Cuando más de una
expresión es especificada, por defecto solo se encuentran los archivos que
coincidan con todas las expresiones. Sin embargo, es posible utilizar operadores
lógicos para personalizar aún más los criterios de búsqueda.

| Operador | Opción     | Descripción                                                                                                      | Sintaxis                                                                                                                                   |
| -------- | ---------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| AND      | _-a\|-and_ | Evalúa que todas las expresiones se cumplan                                                                      | `expresión1 expresión2 ... expresiónN`<br>`expresión1 -a expresión2 ... -a expresiónN`<br>`expresión1 -and expresión2 ... -and expresiónN` |
| OR       | _-o\|-or_  | Evalúa secuencialmente (izquierda a derecha) cada expresión hasta que una se cumpla; las restantes no se evalúan | `expresión1 -o expresión2 -o expresiónN`<br>`expresión1 -or expresión2 ... -or expresiónN`                                                 |
| NOT      | _!\|-not_  | Evalúa que la expresión sea falsa (negación)                                                                     | `! expresión`<br>`-not expresión`                                                                                                          |
| UNION    | `,`        | Evalúa cada una de las expresiones especificadas de forma independiente                                          | `expresión1, expresión2, ..., expresiónN`                                                                                                  |

> [!NOTE]
>
> El operador `,`, puede tener espacios cero o más espacios antes y después.

## Opciones para las Acciones

A continuación se encuentran algunas de las opciones más comunes para las
acciones que se pueden realizar sobre los archivos encontrados.

| Opción            | Descripción                                                                                                                                | Ejemplo                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| _-print_          | Muestra la ruta de los archivos encontrados (acción por defecto).                                                                          | `-print`                                   |
| _-exec_ cmd {} \; | Ejecuta el comando especificado por cada archivo encontrado. `{}` se sustituye por la ruta del archivo. El comando termina con `\;` o `+`. | `-exec rm {} \;`<br>`-exec chmod 644 {} +` |
| _-ok_ cmd {} \;   | Igual que `-exec`, pero solicita confirmación interactiva antes de ejecutar el comando en cada archivo.                                    | `-ok rm {} \;`<br>`-ok mv {} /tmp \;`      |
| _-delete_         | Elimina los archivos encontrados. Usar con precaución.                                                                                     | `-delete`                                  |
| _-fprint_ archivo | Almacena las rutas de los archivos encontrados en el archivo destino indicado.                                                             | `-fprint resultados.txt`                   |

## Ejemplos de Comandos de `find`

El comando `find` tiene muchísimas opciones útiles y poderosas para encontrar
archivos específicos y realizar operaciones sobre ellos.

### Ejemplos Sencillos del Comando `find`

```bash
# Buscar todos los archivos con extensión .txt en el directorio actual
find . -name "*.txt"

# Buscar todos los directorios dentro de /home
find /home -type d

# Buscar archivos mayores a 100 MiB en /var
find /var -size +100M

# Buscar archivos pertenecientes al usuario "juan"
find / -user juan

# Buscar archivos modificados en los últimos 7 días en /etc
find /etc -mtime -7
```

### Ejemplos Avanzados del Comando `find`

```bash
# Buscar archivos .log mayores a 50 MiB y eliminarlos
find /var/log -name "*.log" -size +50M -delete

# Buscar archivos .conf y copiarlos a /backup (con confirmación)
find /etc -name "*.conf" -ok cp {} /backup/ \;

# Buscar archivos con permisos 777 y corregirlos a 644
find / -type f -perm 777 -exec chmod 644 {} +

# Buscar archivos que NO pertenezcan al usuario root en /etc
find /etc -not -user root

# Buscar archivos .sh o .py en el directorio actual
find . -name "*.sh" -o -name "*.py"

# Buscar archivos vacíos en /tmp y listarlos
find /tmp -type f -empty -print

# Buscar archivos modificados más recientemente que /etc/passwd
find /home -newer /etc/passwd
```

## Alternativas al Comando `find`

Es importante aprender el comando `find`, especialmente porque suele venir
preinstalado en sistemas operativos Unix y Unix-like (e.g., Linux). Sin embargo,
existen varias alternativas interesantes:

| Comando                                 | Descripción                                                                                                                                 | Preinstalado                                       |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **locate**                              | Busca archivos rápidamente a partir de una base de datos indexada que puede actualizarse con `updatedb`. No refleja cambios en tiempo real. | Depende de la distribución (`mlocate` / `plocate`) |
| **[fd](https://github.com/sharkdp/fd)** | Alternativa rápida, simple y amigable a `find`, escrita en Rust. Sintaxis intuitiva y salida con color por defecto.                         | No                                                 |

## Referencias

- Akamai (s.f.). _find Command_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/lecture/nulrm/find-command>

- Akamai (s.f.). _find Command Reference_. Operating Systems Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/QgFY8/find-command-reference>
