# Bitácora Semana 04 - Sesión 08

- Estudiante: Ronald Aldair Mendoza Paucar
- Código: A13 (provisional, por confirmar con el docente).
- Entorno: Ubuntu 22.04 LTS / WSL 1.
- Estado: ejecutado; documentación reconstruida a partir de evidencias reales.
- Caso simulado de Tiendas Mass, Perú.
- Ruta del laboratorio compartido: `/srv/ucps-s04`.
- Cuentas de prueba: `ucps_caja_s04`, `ucps_audit_s04`.
- Grupo de prueba: `ucps_s04`.

**Nota de evidencia:** los comandos y resultados corresponden a las páginas 2 a 4 del PDF de la Actividad 03. Las salidas se presentan como extractos de las capturas, omitiendo el prompt y campos secundarios de `ls`. Las predicciones se reconstruyen retrospectivamente a partir de los objetivos de los ejercicios. El 23 de diciembre de 2026 se comprobó nuevamente la existencia de las cuentas y su pertenencia a grupos con `id`. Se utilizó WSL 1 por la limitación de virtualización del equipo.

## Ejercicio 1: Comprobar nombres antes de crear

### Antes
Espero verificar que las dos cuentas, el grupo y el directorio compartido no existan antes de crearlos. Esto evita reutilizar por error usuarios o carpetas de otro laboratorio.

### Comandos y salida real

```bash
getent passwd ucps_caja_s04
getent passwd ucps_audit_s04
getent group ucps_s04
ls -ld /srv/ucps-s04
```

**Justificación:** `getent passwd` consulta cuentas existentes y `getent group` consulta grupos. `ls -ld` comprueba la existencia del directorio sin listar su contenido.

**Salida real (extracto):** las tres consultas `getent` no mostraron entradas. La última consulta mostró:

```text
ls: cannot access '/srv/ucps-s04': No such file or directory
```

### Después
No se encontraron los nombres de prueba ni el directorio. Fue posible continuar sin sustituir elementos preexistentes.

### Comprobación y recuperación
El resultado coincidió con la predicción. No hubo que modificar ni recuperar nada en este paso, que solo realizó consultas.

## Ejercicio 2: Crear usuarios y grupo; comprobar con id

### Antes
Espero crear un grupo de trabajo y dos cuentas de laboratorio con grupos primarios independientes. No espero que ninguna de las dos pertenezca todavía al grupo compartido.

### Comandos y salida real

```bash
sudo groupadd ucps_s04
sudo adduser --disabled-password --gecos "" ucps_caja_s04
sudo adduser --disabled-password --gecos "" ucps_audit_s04
id ucps_caja_s04
id ucps_audit_s04
```

**Justificación:**
- `groupadd` crea el grupo.
- `adduser --disabled-password` crea cuentas sin habilitar el acceso por contraseña.
- `--gecos ""` evita solicitar datos descriptivos adicionales.
- `sudo` se emplea para las operaciones de administración.
- `id` muestra los identificadores de usuario, grupo primario y grupos suplementarios.

**Salida real (extracto):**

```text
uid=1001(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04)
uid=1002(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04)
```

### Después
Se crearon las cuentas y el grupo. Cada cuenta tenía su propio grupo primario. No se les otorgaron privilegios de `sudo` en el laboratorio.

### Comprobación y recuperación
La salida de `id` mostró las dos identidades independientes. Se conservaron las cuentas para las pruebas de acceso siguientes; no se eliminaron ni se cambiaron contraseñas.

## Ejercicio 3: Agregar caja al grupo y comparar con audit

### Antes
Espero añadir únicamente la cuenta de caja al grupo `ucps_s04`, manteniendo a auditoría fuera del grupo. De ese modo podremos comparar acceso autorizado y no autorizado.

### Comandos y salida real

```bash
sudo usermod -aG ucps_s04 ucps_caja_s04
id ucps_caja_s04
id ucps_audit_s04
getent group ucps_s04
```

**Justificación:** `usermod -aG` incorpora un grupo suplementario sin sustituir las membresías anteriores. `id` y `getent group` verifican la pertenencia.

**Salida real (extracto):**

```text
uid=1001(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04),1001(ucps_s04)
uid=1002(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04)
ucps_s04:x:1001:ucps_caja_s04
```

### Después
Caja quedó en el grupo compartido, además de su grupo primario. Auditoría quedó fuera. Esta separación permite conceder acceso al grupo autorizado sin concederlo a todos.

### Comprobación y recuperación
La diferencia de membresía fue la esperada. La comprobación con `id` del 23 de diciembre confirmó nuevamente los mismos grupos. Se conservó esa configuración para las pruebas.

## Ejercicio 4: Preparar carpeta 770 y reporte 660

### Antes
Espero crear un directorio cuyo propietario sea `root` y cuyo grupo sea `ucps_s04`. Con 770, propietario y grupo tendrán lectura, escritura y acceso al directorio. Espero que el reporte en 660 permita lectura y escritura al propietario y al grupo, sin acceso para otros.

### Comandos y salida real

```bash
sudo mkdir /srv/ucps-s04
sudo chown root:ucps_s04 /srv/ucps-s04
sudo chmod 770 /srv/ucps-s04
sudo cp ~/ucps-s04/reporte.txt /srv/ucps-s04/reporte.txt
sudo chown root:ucps_s04 /srv/ucps-s04/reporte.txt
sudo chmod 660 /srv/ucps-s04/reporte.txt
ls -ld /srv/ucps-s04
sudo ls -l /srv/ucps-s04
```

**Justificación:** `mkdir` crea el directorio, `cp` conserva el archivo original y crea la copia de trabajo, `chown` asigna propietario y grupo y `chmod` aplica los permisos previstos. Las consultas `ls` verifican ambas configuraciones.

**Salida real (extracto):**

| Objeto | Permisos observados | Propietario | Grupo |
|---|---|---|---|
| `/srv/ucps-s04` | `drwxrwx---` (770) | root | ucps_s04 |
| `/srv/ucps-s04/reporte.txt` | `-rw-rw----` (660) | root | ucps_s04 |

### Después
El directorio permite acceso al propietario y al grupo. En un directorio, `x` permite atravesarlo, `r` listar nombres y `w` junto con `x` permite modificar entradas. El reporte permite lectura y escritura al propietario y grupo, pero no ejecución. Los demás usuarios no tienen acceso por estos permisos.

### Comprobación y recuperación
Los modos y la propiedad coincidieron con la predicción. El reporte original permaneció en el directorio personal. Se mantuvo el laboratorio compartido para las pruebas de las dos cuentas.

## Ejercicio 5: Contrastar lectura y escritura con ambas cuentas

### Antes
Con el directorio en 770 y el reporte en 660, espero que caja pueda leer y escribir por pertenecer al grupo. Auditoría no debería poder leer ni escribir, porque no pertenece al grupo y tampoco puede atravesar el directorio por los permisos de otros.

### Comandos y salida real

```bash
sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
sudo -u ucps_audit_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
```

**Justificación:** `sudo -u` ejecuta la prueba con la identidad de la cuenta indicada, en lugar de ejecutarla como `root`. `cat` comprueba la lectura efectiva. `test -w` comprueba la posibilidad de escritura sin alterar el archivo; `echo $?` muestra el estado de salida del comando anterior (0 si la condición se cumple, 1 si no se cumple en estas pruebas).

**Salida real (extracto):**

Lectura con caja:

```text
Reporte simulado de Tiendas Mass
```

Lectura con auditoría:

```text
cat: /srv/ucps-s04/reporte.txt: Permission denied
```

| Prueba | Caja | Auditoría |
|---|---|---|
| Lectura (`cat`) | Permitida | Denegada |
| Escritura (`test -w`) | `0` | `1` |

### Después
La pertenencia al grupo de caja permitió el acceso previsto. Auditoría no pudo leer el reporte y la comprobación de escritura fue negativa. No se modificó el contenido del reporte.

### Comprobación y recuperación
Las pruebas confirmaron el principio de mínimo privilegio. Se mantuvieron los permisos y la propiedad originales del laboratorio compartido para el reto individual.

## Ejercicio 6: Cambiar a 640, comprobar y restaurar 660

### Antes
Espero retirar la escritura al grupo cambiando el reporte de 660 a 640. Caja debería conservar lectura y perder escritura. Al recuperar 660, caja debería volver a tener escritura. Auditoría debe permanecer sin acceso.

### Comandos y salida real

```bash
sudo chmod 640 /srv/ucps-s04/reporte.txt
sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
sudo chmod 660 /srv/ucps-s04/reporte.txt
sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
echo $?
sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
```

**Justificación:** `chmod 640` retira la escritura del grupo sin retirar su lectura. Las pruebas con `test -w` y `cat` verifican los efectos. `chmod 660` restaura la escritura al grupo; la última prueba confirma que auditoría sigue sin acceso.

**Salida real (extracto):**

| Estado | Comprobación | Resultado |
|---|---|---|
| 640 | Caja: `test -w` | `1` |
| 640 | Caja: `cat` | Reporte simulado de Tiendas Mass |
| 660 restaurado | Caja: `test -w` | `0` |
| 660 restaurado | Auditoría: `cat` | Permission denied |

### Después
Se retiró y recuperó la escritura de caja sin conceder permisos a auditoría. El modo del directorio continuó en 770. La pertenencia al grupo y los permisos de ambos objetos determinaron el resultado.

### Comprobación y recuperación
Se obtuvo el comportamiento previsto y se restauró el modo 660 del reporte compartido. Las cuentas se conservaron para revisión. No se amplió el acceso a otros usuarios.

## Cierre

- **Qué aprendí:** la pertenencia a grupos y los permisos de los archivos y directorios permiten aplicar el principio de mínimo privilegio. `sudo -u`, `cat`, `test -w` y los códigos de salida permiten comprobar el acceso efectivo.
- **Estado final documentado:** directorio 770 y reporte 660, de `root:ucps_s04`; caja pertenece al grupo y auditoría no. Este estado se comprobó al finalizar el laboratorio original. La verificación posterior de las cuentas está documentada, pero todavía falta comprobar nuevamente el modo actual del directorio y reporte compartidos.
- **Qué quedó pendiente y por qué:** publicar esta bitácora, verificar su commit y confirmar el código A13 con el docente.
- **Repositorio de destino:** https://github.com/RONALD73002035/infra-ti-s03
- **Ruta de entrega:** `semana-04-permisos/bitacora-s04-s08-A13.md`.
- **Enlace al commit en GitHub:** pendiente hasta realizar el commit y push.
- **Hash del commit:** pendiente de obtener mediante `git log`.
- **Alcance de la publicación:** Git registra la bitácora, no reproduce íntegramente los propietarios, grupos ni permisos de Linux. No se publica el directorio `/srv` ni información del sistema.

No registrar contraseñas, tokens ni datos personales de otros usuarios.
