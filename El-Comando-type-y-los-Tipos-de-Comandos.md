# El Comando `type` y los Tipos de Comandos

## Tabla de Contenidos

<!--toc:start-->

- [El Comando `type`](#el-comando-type)
- [Tipos de Comandos](#tipos-de-comandos)
  - [Ejecutables](#ejecutables)
  - [Funciones de Shell](#funciones-de-shell)
  - [Alias](#alias)
  - [Shell Builtin](#shell-builtin)
- [Referencias](#referencias)
<!--toc:end-->

## El Comando `type`

El comando `type` es un comando que, dado el nombre de un comando, devuelve
información sobre el comando para determinar qué tipo de comando es. Existen
cuatro tipos de comandos:

- Ejecutables
- Funciones de shell
- Alias
- _Shell builtins_ (comandos integrados en la shell)

## Tipos de Comandos

### Ejecutables

Los **ejecutables** son programas compilados o interpretados. Se encuentran
típicamente en el directorio `/bin` o `/usr/bin/`. Por ejemplo:

- **Programa compilado:** archivo binario generado al compilar un código, capaz
  de ser ejecutado.

- **Programa interpretado:** scripts de programas escritos en lenguajes
  interpretados (e.g., Bash, Perl, Python, Ruby).

```console
admin@server:~$ mkdir folder1
```

Cuando se utiliza el comando `type` en un ejecutable, muestra la ruta en dónde
se encuentra el ejecutable. Por ejemplo:

```console
admin@server:~$ type mkdir
mkdir is /usr/bin/mkdir
```

> [!TIP]
>
> Para determinar si un comando es programa compilado o interpretado (script)
> puedes revisar el contenido del archivo (ejecutable) del comando. Si contiene
> código, es un script, pero si contiene un texto ilegible ("montón de símbolos
> raros") entonces es un ejecutable.

### Funciones de Shell

Una **función de shell** es una función establecida por el usuario durante la
sesión de shell (temporalmente) o a través de los archivos de configuración de
la _shell_ (permanentemente). Por ejemplo, al crear la siguiente función:

```console
admin@server:~$ myfunc() {
    echo "Hola, soy una función de shell."
}
```

La salida del comando `type` indicaría que es una función:

```console
admin@server:~$ type myfunc
myfunc is a function
myfunc ()
{
    echo "Hola, soy una función de shell."
}
```

### Alias

Un **alias** es un comando que hace referencia a otro comando. Al crear un
alias, se establece el nombre del alias (nombre alternativo) y se le asigna un
comando existente. Por ejemplo, creando el siguiente alias:

```console
admin@server:~$ alias la="ls -A"
```

Al usar `type`, indica que `la` es un alias del comando `ls -A`.

```console
admin@server:~$ type la
la is aliased to 'ls -A'
```

> [!TIP]
>
> Los alias son útiles para aquellos comandos que son largos o difíciles de
> recordar.

### Shell Builtin

Los **shell builtin** son todos aquellos comandos que vienen integrados en la
shell. Por ejemplo:

```console
admin@server:~$ cd /home/admin/Documents
```

Al usar el comando `type` indica que es un _shell builtin_:

```console
admin@server:~$ type cd
cd is a shell builtin
```

## Referencias

- Shotts, W. (2019). Working with Commands. _The Linux Command Line_ (2nd ed.,
  pp. 39-48). No Starch Press.
