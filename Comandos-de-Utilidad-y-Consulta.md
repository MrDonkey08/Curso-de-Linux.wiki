# Comandos de Utilidad y Consulta

## Tabla de Contenidos

<!--toc:start-->

- [Comandos de Utilidad](#comandos-de-utilidad)
  - [Caracteres de Formato del Comando `date`](#caracteres-de-formato-del-comando-date)
- [Comandos de Consulta de Información del Usuario](#comandos-de-consulta-de-información-del-usuario)
- [Comandos de Consulta de Información del Sistema](#comandos-de-consulta-de-información-del-sistema)
- [Referencias](#referencias)
<!--toc:end-->

## Comandos de Utilidad

| Comando                              | Descripción                                                                                                                                                     | Ejemplos                                                                   |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **clear**                            | Limpia la pantalla de la terminal                                                                                                                               | `clear`                                                                    |
| **clear** _-x_                       | Limpia la pantalla de la terminal, pero manteniendo el buffer del scroll (equivalente a presionar `<Ctrl + l>`)                                                 | `clear -x`                                                                 |
| **exit**                             | Al ejecutarlo en la terminal, termina la sesión del shell. En esencia, el comando `exit` finaliza un programa con el _exit status_ del último comando ejecutado | `exit`                                                                     |
| **echo** \[string\] ...              | Muestra texto en la terminal. Permite variables o salida de comandos con `$(comando)`                                                                           | `echo "Mensaje"`<br>`echo $(date)`                                         |
| **echo** _-e_ \[string\] ...         | `-e` habilita la interpretación de los caracteres de escape con diagonal invertida (backslash) `\`                                                              | `echo -e "Mensaje\nSalto de línea\tTab"`                                   |
| **echo** _-n_ \[string\] ...         | `-n` omite el salto de línea final                                                                                                                              | `echo -n "Sin salto de línea"`                                             |
| **printf** formato \[argumento\] ... | Muestra texto formateado similar a `printf` de C/C++                                                                                                            | `printf "Hola %s, tu número es: %i\n\n" Alberto 123`                       |
| **date**                             | Muestra la fecha y hora del sistema                                                                                                                             | `date`                                                                     |
| **date** +formato                    | Muestra la fecha y/o hora del sistema en base al `+formato`                                                                                                     | `date "+%m/%d/%y"`                                                         |
| **date** _-s\|--set=_ string         | Establece la fecha y hora del sistema descrito por el `string` (requiere privilegios de superusuario)                                                           | `date -s "2026-01-17 13:30:00"`<br>`date --set="Sun Jan 17 13:30:30 2026"` |
| **cal**                              | Muestra el calendario del mes actual                                                                                                                            | `cal`                                                                      |
| **cal** \[mes\] año                  | Muestra el calendario del año (4 dígitos) o del mes del año especificado                                                                                        | `cal 2020`<br>`cal 8 2022`                                                 |
| **cal** _-3\|--three_                | Muestra los tres meses que abarquen la fecha                                                                                                                    | `cal -3`<br>`cal --three`                                                  |
| **cal** _-y\|--year_                 | Muestra el calendario del año actual                                                                                                                            | `cal -y`<br>`cal --year`                                                   |
| **cal** _-Y\|--twelve_               | Muestra los siguientes doce meses                                                                                                                               | `cal -Y`<br>`cal --twelve`                                                 |
| **bc**                               | Abre una sesión interactiva de una calculadora aritmética                                                                                                       | `bc`                                                                       |
| **bc** _-l_                          | Inicia `bc` con la librería matemática estándar cargada (permite funciones como `s()`, `c()`, `sqrt()`)                                                         | `bc -l`                                                                    |
| **bc** archivo ...                   | Ejecuta un script bc                                                                                                                                            | `bc archivo.bc`                                                            |
| **expr** expresión                   | Evalúa expresiones lógicas, de comparación y aritméticas                                                                                                        | `expr 3 + 7 / 2`                                                           |
| **sleep** número\[sufijo\]           | Pausa la ejecución por el tiempo especificado. Sufijos: `s` (segundos, predeterminado), `m` (minutos), `h` (horas), `d` (días)                                  | `sleep 5`<br>`sleep 2m`<br>`sleep 0.5`                                     |

### Caracteres de Formato del Comando `date`

| Caracteres de Formato | Descripción                                                                           |
| --------------------- | ------------------------------------------------------------------------------------- |
| **%d**                | Muestra el día del mes (01..31)                                                       |
| **%D**                | Muestra la fecha en formato `mm/dd/yy`; igual que `%m/%d/%y`                          |
| **%H**                | Muestra la hora en formato de 24 horas (00..23)                                       |
| **%l**                | Muestra la hora en formato de 12 horas con espacio inicial (1..12)                    |
| **%m**                | Muestra el mes del año (01..12)                                                       |
| **%M**                | Muestra el minuto de la hora (00..59)                                                 |
| **%r**                | Muestra la hora en formato de 12 horas con AM/PM; igual que `%I:%M:%S %p`             |
| **%R**                | Muestra la hora en formato de 24 horas, excluyendo los segundos; igual que `%H:%M`    |
| **%S**                | Muestra los segundos del minuto (00..60)                                              |
| **%T**                | Muestra la hora en formato de 24 horas, incluyendo los segundos; igual que `%H:%M:%S` |
| **%u**                | Muestra el número de día de la semana (1..7); donde 1 es Lunes                        |
| **%w**                | Muestra el número de día de la semana (0..6); donde 0 es Domingo                      |
| **%y**                | Muestra los dos últimos dígitos del año actual                                        |
| **%Y**                | Muestra el año completo (4 dígitos)                                                   |

## Comandos de Consulta de Información del Usuario

| Comando                        | Descripción                                                                                                                    | Ejemplos               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------ | ---------------------- |
| **whoami**                     | Muestra el nombre del usuario actual                                                                                           | `whoami`               |
| **who**                        | Muestra el nombre de usuario, línea (tty), y la hora de todos los usuarios actualmente logueados en el sistema                 | `who`                  |
| **who** _-a\|--all_            | Muestra toda la información disponible del comando `who`                                                                       | `who -a`               |
| **who** _-aH\|--all --heading_ | Muestra toda la información con encabezados de tabla                                                                           | `who -aH`              |
| **who** _-b\|--boot_           | Muestra la hora del último arranque del sistema                                                                                | `who -b`               |
| **who** _-q\|--count_          | Muestra todos los nombres de usuario logueados y el conteo total                                                               | `who -q`               |
| **w**                          | Igual que `who`, pero incluye más información, como procesos y actividad                                                       | `w`                    |
| **w** username                 | Muestra la información de un usuario en específico                                                                             | `w alice`              |
| **w** _-s\|--short_            | Muestra información sin incluir las columnas de login, JCPU, y PCPU                                                            | `w -s`                 |
| **w** _-i\|--ip-addr_          | Muestra la dirección IP en lugar del nombre del host                                                                           | `w -i`                 |
| **users**                      | Muestra todos los usuarios que están logueados en el sistema                                                                   | `users`                |
| **last**                       | Muestra el historial de inicio y cierre de sesión de los usuarios. Este comando extrae información del archivo `/var/log/wtmp` | `last`                 |
| **last** username              | Muestra información de inicio de sesión de un usuario específico                                                               | `last alice`           |
| **last** _-n_ número           | Muestra las últimas _n_ entradas                                                                                               | `last -n 10`           |
| **last** _-s\|--since_ fecha   | Lista la información desde una hora y fecha específica                                                                         | `last -s "2026-01-01"` |
| **last** _-t\|--until_ fecha   | Lista la información hasta una hora y fecha específica                                                                         | `last -t "2026-01-15"` |
| **lastlog**                    | Muestra la información del último inicio de sesión de todos los usuarios                                                       | `lastlog`              |
| **lastlog** _-u_ username      | Muestra la información del último inicio de sesión de un usuario específico                                                    | `lastlog -u alice`     |

## Comandos de Consulta de Información del Sistema

| Comando                               | Descripción                                                                                                                                                             | Ejemplos      |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| **hostname**                          | Muestra el nombre del host                                                                                                                                              | `hostname`    |
| **hostname** _-i\|--ip-address_       | Muestra la dirección IP del host                                                                                                                                        | `hostname -i` |
| **hostname** _-I\|--all-ip-addresses_ | Muestra todas las direcciones IP del host                                                                                                                               | `hostname -I` |
| **uptime**                            | Muestra información acerca de cuánto tiempo ha estado corriendo el sistema (_uptime_), los usuarios logueados, y la carga (_load_) media de hace 1 min, 5 min, y 15 min | `uptime`      |
| **uptime** _-p\|--pretty_             | Muestra el tiempo que ha pasado desde que el sistema arrancó (boot)                                                                                                     | `uptime -p`   |
| **uptime** _-s\|--since_              | Muestra la fecha y hora en que el sistema arrancó                                                                                                                       | `uptime -s`   |
| **uname**                             | Muestra información básica del sistema operativo (nombre del kernel)                                                                                                    | `uname`       |
| **uname** _-a\|--all_                 | Muestra toda la información disponible del sistema                                                                                                                      | `uname -a`    |
| **uname** _-s\|--kernel-name_         | Muestra el nombre del kernel                                                                                                                                            | `uname -s`    |
| **uname** _-r\|--kernel-release_      | Muestra la versión del kernel                                                                                                                                           | `uname -r`    |
| **uname** _-m\|--machine_             | Muestra la arquitectura del hardware                                                                                                                                    | `uname -m`    |
| **uname** _-o\|--operating-system_    | Muestra el nombre del sistema operativo                                                                                                                                 | `uname -o`    |

## Referencias

- Akamai (s.f.). _Getting Basic Information Reference_. Operating Systems
  Fundamentals.
  <https://www.coursera.org/learn/akamai-operating-systems/supplement/rGPLl/getting-basic-information-reference>
