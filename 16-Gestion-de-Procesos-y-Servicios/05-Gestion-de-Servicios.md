# Gestión de Servicios (systemd)

## Introducción

`systemd` es el sistema de inicio (_init system_) y gestor de servicios usado en
la mayoría de las distribuciones modernas (e.g., Debian, Ubuntu, Fedora, Arch),
es por ello que en esta entrada nos enfocaremos en la gestión de servicios con
_systemd_.

## Unit Files

En sistemas basados en `systemd`, los servicios son definidos mediante un
archivo de configuración llamado _unit file_, específicamente _service unit_
(e.g., `/etc/systemd/system/nginx.service`). Estos servicios pueden
inspeccionarse y controlarse mediante la herramienta `systemctl`.

> [!NOTE]
>
> `systemd` no solo interactúa con servicios sino con una gran variedad de
> entidades llamadas _units_ tales como _service units_, _timer units_, _socket
> units_, entre otros.

### Estados de las Units

| Estado         | Descripción                                                                                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _active_       | La unidad está actualmente en ejecución (o, en el caso de unidades sin proceso persistente, se completó exitosamente).                                                                |
| _inactive_     | La unidad no está corriendo. Es el estado por defecto de una unidad que nunca se ha iniciado o que fue detenida limpiamente.                                                          |
| _failed_       | La unidad se detuvo debido a un error (e.g., el proceso terminó con un código de salida distinto de cero, o falló al iniciar).                                                        |
| _activating_   | La unidad está en proceso de iniciarse, pero aún no ha llegado al estado _active_ (e.g., ejecutando `ExecStartPre`).                                                                  |
| _deactivating_ | La unidad está en proceso de detenerse, pero aún no ha llegado al estado _inactive_.                                                                                                  |
| _maintenance_  | La unidad está fuera de servicio temporalmente para mantenimiento (equivalente informal a _inactive_, usado en algunos contextos de systemd, e.g., unidades tipo `mount` en rescate). |
| _reloading_    | La unidad está recargando su configuración (e.g., tras un `systemctl reload`), sin detener el proceso principal.                                                                      |
| _refreshing_   | Estado transitorio usado por ciertos tipos de unidades (e.g., `automount`) mientras se actualiza su estado interno sin afectar el servicio subyacente.                                |

> [!NOTE]
>
> Los estados que verás más frecuentemente en el día a día son `active`,
> `inactive` y `failed`. Los demás son transitorios (aparecen brevemente durante
> cambios de estado) o específicos de ciertos tipos de unit.

## La Herramienta `systemctl`

`systemctl` es una herramienta que nos permite controlar el sistema `systemd` y
el gestor de servicios. Nos permite visualizar y cambiar el estado de los
servicios y, en general, de cualquier tipo de _unit file_.

> [!NOTE]
>
> Las operaciones que modifican el estado del sistema (e.g., `start`, `stop`,
> `enable`, `disable`, `daemon-reload`) requieren privilegios de root, mientras
> que las operaciones de solo lectura (e.g., `status`, `is-active`,
> `list-units`) no.

### Inspeccionar el Estado de un Servicio

#### `systemctl status`

Muestra el estado actual de un servicio: si está activo, habilitado, su PID, uso
de recursos y las últimas líneas de log.

```console
# systemctl status sshd
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Wed 2026-07-15 10:48:54 CST; 2min 41s ago
 Invocation: e7e734cce40745cb9348315e78cf0b8a
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 703 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 734 (sshd)
      Tasks: 1 (limit: 1032)
     Memory: 2.8M (peak: 3.4M)
        CPU: 62ms
     CGroup: /system.slice/ssh.service
             └─734 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
```

Sin argumentos, `systemctl status` muestra un resumen del árbol completo de
unidades del sistema.

### Controlar el Ciclo de Vida de un Servicio

#### `systemctl start`

Inicia un servicio inmediatamente. No lo deja habilitado para el arranque, solo
lo ejecuta en ese momento.

```console
# systemctl start docker
```

#### `systemctl stop`

Detiene un servicio en ejecución. Envía la señal de terminación configurada en
el unit file (normalmente `SIGTERM`, seguida de `SIGKILL` si no responde).

```console
# systemctl stop docker
Stopping 'docker.service', but its triggering units are still active:
docker.socket
```

#### `systemctl restart`

Detiene y vuelve a iniciar el servicio. Útil cuando cambias configuración que
**no** admite recarga en caliente.

```console
# systemctl restart nginx
```

#### `systemctl reload`

Le pide al servicio que recargue su configuración **sin** reiniciar el proceso
(sin perder el PID ni cortar conexiones activas). Solo funciona si el servicio
soporta esta operación (definido en el unit file mediante `ExecReload`).

```console
# systemctl reload nginx
```

> [!IMPORTANT]
>
> Mientras que `restart` mata y relanza el proceso (downtime breve), `reload`
> mantiene el proceso vivo y solo re-lee la configuración (sin downtime).

### Habilitar/Deshabilitar en el Arranque

#### `systemctl enable`

Crea un symlink para que el servicio se inicie automáticamente en el próximo
arranque del sistema.

```console
# systemctl enable docker
Created symlink '/etc/systemd/system/multi-user.target.wants/docker.service' → '/usr/lib/systemd/system/docker.service'.
```

Para adicionalmente iniciarlo (`enable` + `start`), podemos agregar la opción
`--now`:

```console
# systemctl enable --now docker
Created symlink '/etc/systemd/system/multi-user.target.wants/docker.service' → '/usr/lib/systemd/system/docker.service'.
```

#### `systemctl disable`

Elimina ese symlink, de modo que el servicio ya no arrancará automáticamente.
**No detiene el servicio si ya está corriendo** (seguirá activo hasta que se
detenga manualmente o se reinicie el sistema).

```console
# systemctl disable docker
Disabling 'docker.service', but its triggering units are still active:
docker.socket
```

Para adicionalmente detenerlo (`disable` + `stop`), podemos agregar la opción
`--now`:

```console
# systemctl disable --now docker
Removed '/etc/systemd/system/multi-user.target.wants/docker.service'.
Disabling 'docker.service', but its triggering units are still active:
docker.socket
Stopping 'docker.service', but its triggering units are still active:
docker.socket
```

### Consultas Rápidas de Estado (Útiles para Scripting)

Estos subcomandos son ideales en scripts Bash porque devuelven un código de
salida (`$?`) además de texto, sin el ruido de `status`.

#### `systemctl is-active`

Indica si el servicio está corriendo en este momento.

```console
$ systemctl is-active nginx
active
$ systemctl is-active bluetooth
inactive
```

Ejemplo en un script:

```bash
if systemctl is-active --quiet nginx; then
    echo "nginx está corriendo"
else
    echo "nginx no está activo"
fi
```

#### `systemctl is-failed`

Indica si el servicio terminó en estado de fallo (útil para monitoreo/alertas).

```console
$ systemctl is-failed nginx
active
$ systemctl is-failed mysql
failed
```

#### `systemctl is-enabled`

Indica si el servicio está configurado para arrancar automáticamente en el boot
(independiente de si está corriendo ahora).

```console
$ systemctl is-enabled ssh
enabled
$ systemctl is-enabled bluetooth
disabled
```

### Listar Unidades

#### `systemctl list-units`

Lista todos los tipos de unidades actualmente cargadas en memoria por `systemd`
(_services_, _targets_, _mounts_, _sockets_, etc.).

```console
$ systemctl list-units
  UNIT                                                                                LOAD   ACTIVE SUB       DESCRIPTION
  proc-sys-fs-binfmt_misc.automount                                                   loaded active running   Arbitrary Executable File Formats File System Automount Point
  sys-devices-pci0000:00-0000:00:01.1-ata2-host1-target1:0:0-1:0:0:0-block-sr0.device loaded active plugged   QEMU_DVD-ROM
[output omitido]
  apache2.service                                                                     loaded active running   The Apache HTTP Server
  apparmor.service                                                                    loaded active exited    Load AppArmor profiles
[output omitido]
  apt-daily-upgrade.timer                                                             loaded active waiting   Daily apt upgrade and clean activities
  apt-daily.timer                                                                     loaded active waiting   Daily apt download activities
[output omitido]
Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization of SUB.
        SUB    → The low-level unit activation state, values depend on unit type.

111 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

#### `systemctl list-units -t`

La opción `-t` (o `--type`) filtra por tipo de unidad. Muy útil para no mezclar
servicios con sockets, mounts, timers, etc.

```console
$ systemctl list-units -t service
  UNIT                                     LOAD   ACTIVE SUB     DESCRIPTION
  apache2.service                          loaded active running The Apache HTTP Server
  apparmor.service                         loaded active exited  Load AppArmor profiles
  console-setup.service                    loaded active exited  Set console font and keymap
  cron.service                             loaded active running Regular background program processing daemon
[output omitido]

Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization of SUB.
        SUB    → The low-level unit activation state, values depend on unit type.

34 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

```console
$ systemctl list-units -t timer
  UNIT                         LOAD   ACTIVE SUB     DESCRIPTION
  apt-daily-upgrade.timer      loaded active waiting Daily apt upgrade and clean activities
  apt-daily.timer              loaded active waiting Daily apt download activities
  dpkg-db-backup.timer         loaded active waiting Daily dpkg database backup timer
  e2scrub_all.timer            loaded active waiting Periodic ext4 Online Metadata Check for All Filesystems

Legend: LOAD   → Reflects whether the unit definition was properly loaded.
        ACTIVE → The high-level unit activation state, i.e. generalization of SUB.
        SUB    → The low-level unit activation state, values depend on unit type.

8 loaded units listed. Pass --all to see loaded but inactive units, too.
To show all installed unit files use 'systemctl list-unit-files'.
```

#### `systemctl list-unit-files -t`

Mientras `list-units` muestra lo **cargado en memoria** (el estado runtime),
`list-unit-files` muestra **todas las unidades instaladas** en el sistema, estén
activas o no, junto a su estado de habilitación.

```console
$ systemctl list-unit-files -t service
UNIT FILE                                    STATE           PRESET
apache-htcacheclean.service                  disabled        enabled
apache-htcacheclean@.service                 disabled        enabled
apache2.service                              enabled         enabled
apache2@.service                             disabled        enabled
apparmor.service                             enabled         enabled
apt-daily-upgrade.service                    static          -
apt-daily.service                            static          -
apt-listchanges.service                      static          -
[output omitido]
```

> [!NOTE]
>
> Además de `enabled`/`disabled`, el campo `STATE` puede mostrar `static` (la
> unidad no puede habilitarse/deshabilitarse manualmente, generalmente porque es
> una dependencia de otra unidad) o `masked` (la unidad fue bloqueada
> explícitamente y no puede iniciarse, ni siquiera manualmente, hasta que se
> desenmascare).

### Recargar la Configuración de `systemd`

#### `systemctl daemon-reload`

Le indica a `systemd` que vuelva a leer todos los unit files desde disco.
Necesario después de crear, editar o eliminar manualmente un archivo `.service`
(o cualquier unit file) en `/etc/systemd/system/` o `/usr/lib/systemd/system/`,
ya que `systemd` cachea esta información en memoria.

```console
# vim /etc/systemd/system/mi-app.service
# systemctl daemon-reload
# systemctl start mi-app
```

> [!WARNING]
>
> Si olvidas ejecutar `daemon-reload` tras editar un unit file,
> `systemctl start`/`restart` seguirá usando la versión antigua en memoria.

## Recursos Recomendados

- [SYSTEMD(1)](https://manned.org/man/systemd.1)
- [SYSTEMD.UNIT(5)](https://manned.org/man/systemd.unit.5)
- [SYSTEMD.SERVICE(5)](https://manned.org/man/systemd.service.5)
- [SYSTEMCTL(1)](https://manned.org/man/systemctl.1)
- [Linux Roadmap ― Service Managment (systemd)](https://roadmap.sh/linux)
- [Arch Linux Wiki ― systemd](https://wiki.archlinux.org/title/Systemd)

## Referencias

- Arch Linux man-pages. (s.f.). _SYSTEMD(1)_.
  <https://man.archlinux.org/man/systemd.1>

- Network Chuck (06 de agosto de 2021). _Iniciar, detener y reiniciar servicios
  de Linux (¡¡CAZA DE DEMONIOS!!) // Linux para hackers // EP 6_.
  <https://www.youtube.com/watch?v=wOWhfNB_r-0&list=PLIhvC56v63IJIujb5cyE13oLuyORZpdkL&index=7>
