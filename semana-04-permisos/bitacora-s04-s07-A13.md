# Bitácora Semana 04 - Sesión 07

- Estudiante: Ronald Aldair Mendoza Paucar
- Código: A13 (provisional, por confirmar con el docente).
- Entorno: Ubuntu 22.04 LTS / WSL 1.
- Estado: ejecutado; documentación reconstruida a partir de evidencias reales.
- Caso simulado de Tiendas Mass, Perú.
- Ruta de trabajo: `~/ucps-s04`.

**Nota de evidencia:** los comandos y resultados de esta sesión proceden del PDF de la Actividad 03, páginas 1 y 2. Las salidas que se muestran son extractos de las capturas, sin el prompt ni los campos de fecha y tamaño que no son necesarios para interpretar los permisos. Las predicciones se reconstruyen retrospectivamente a partir del objetivo de cada ejercicio. La comprobación posterior de los archivos locales también consta en la captura del 23 de diciembre de 2026. Se utilizó WSL 1 por la limitación de virtualización del equipo.

## Ejercicio 1: Preparar e inspeccionar archivos con modo 600

### Antes
Espero crear una carpeta de laboratorio en mi directorio personal y dos archivos con el mismo contenido. Con el modo 600, el propietario podrá leer y escribir; el grupo y otros usuarios no tendrán permisos sobre esos archivos.

### Comandos y salida real

```bash
cd ~
id -un
ls -ld ucps-s04
mkdir ucps-s04
cd ucps-s04
printf "Reporte simulado de Tiendas Mass\n" > reporte.txt
cp -i reporte.txt traspaso.txt
chmod 600 reporte.txt traspaso.txt
ls -l
```

**Justificación:**
- `cd` ubica el espacio de trabajo; `id -un` identifica el usuario actual.
- `ls -ld` comprueba si el directorio existe antes de crearlo.
- `mkdir` crea el directorio; `printf` y `>` generan el archivo de texto.
- `cp -i` crea una copia y solicita confirmación si el destino ya existe.
- `chmod 600` establece lectura y escritura únicamente para el propietario.
- `ls -l` permite verificar el modo y la propiedad de los archivos.

**Salida real (extracto):**

```text
ronald_mendoza_89
ls: cannot access 'ucps-s04': No such file or directory
```

Después de crear los archivos, `ls -l` mostró:

| Permisos | Propietario | Grupo | Archivo |
|---|---|---|---|
| `-rw-------` | ronald_mendoza_89 | ronald_mendoza_89 | reporte.txt |
| `-rw-------` | ronald_mendoza_89 | ronald_mendoza_89 | traspaso.txt |

### Después
La carpeta inicialmente no existía. Los dos archivos quedaron en modo 600, bajo mi usuario y grupo personal. El primer carácter `-` indica un archivo regular; `rw-` indica lectura y escritura para el propietario.

### Comprobación y recuperación
El resultado coincide con la predicción. No fue necesario restaurar nada en este ejercicio. Los dos archivos se conservaron para las pruebas posteriores.

## Ejercicio 2: Agregar y retirar lectura del grupo

### Antes
El archivo `reporte.txt` está en modo 600. Espero que `g+r` añada lectura al grupo, sin cambiar los permisos del propietario ni de otros. Al ejecutar `g-r`, espero volver al modo 600.

### Comandos y salida real

```bash
ls -l reporte.txt
chmod g+r reporte.txt
ls -l reporte.txt
chmod g-r reporte.txt
ls -l reporte.txt
```

**Justificación:** `chmod` con notación simbólica permite modificar permisos concretos. `g` significa grupo, `+r` añade lectura y `-r` la retira. `ls -l` comprueba el resultado de cada cambio.

**Salida real (extracto):**

| Momento | Permisos observados | Modo |
|---|---|---|
| Inicial | `-rw-------` | 600 |
| Después de `g+r` | `-rw-r-----` | 640 |
| Después de `g-r` | `-rw-------` | 600 |

### Después
El grupo obtuvo permiso de lectura durante la segunda comprobación. Al retirarlo, el archivo volvió al estado inicial. El propietario conservó lectura y escritura en todos los pasos.

### Comprobación y recuperación
La secuencia 600 → 640 → 600 coincidió con lo esperado. Se restauró el modo 600 sin modificar el contenido ni el propietario del archivo.

## Ejercicio 3: Aplicar 640 y explicar 600, 640 y 644

### Antes
Espero que la notación numérica permita establecer directamente los permisos de propietario, grupo y otros. El modo 644 permitirá lectura a otros; 640 no lo permitirá. Al finalizar, dejaré el archivo en 640.

### Comandos y salida real

```bash
chmod 640 reporte.txt
ls -l reporte.txt
chmod 600 reporte.txt
ls -l reporte.txt
chmod 644 reporte.txt
ls -l reporte.txt
chmod 640 reporte.txt
ls -l reporte.txt
```

**Justificación:** en la notación octal, lectura vale 4, escritura 2 y ejecución 1. Cada dígito representa los permisos del propietario, del grupo y de otros, respectivamente.

**Salida real (extracto):**

| Modo | Permisos observados | Propietario | Grupo | Otros |
|---|---|---|---|---|
| 640 | `-rw-r-----` | Lectura y escritura | Lectura | Ninguno |
| 600 | `-rw-------` | Lectura y escritura | Ninguno | Ninguno |
| 644 | `-rw-r--r--` | Lectura y escritura | Lectura | Lectura |
| 640 (final) | `-rw-r-----` | Lectura y escritura | Lectura | Ninguno |

### Después
Cada cambio produjo la combinación prevista. Ninguno de estos modos concede ejecución. El 640 resulta apropiado cuando se desea permitir la lectura al grupo sin conceder acceso a otros usuarios.

### Comprobación y recuperación
Se verificaron los cuatro estados con `ls -l`. El archivo quedó en 640. La comprobación posterior del 23 de diciembre confirmó que `reporte.txt` conservaba `-rw-r-----`.

## Ejercicio 4: Cambiar propietario y recuperar traspaso.txt

### Antes
`traspaso.txt` está en 600 y pertenece a mi usuario. Espero perder el acceso ordinario de lectura si el archivo pasa a ser de `root:root`. Espero recuperarlo al restaurar el propietario y grupo originales.

### Comandos y salida real

```bash
ls -l traspaso.txt
sudo chown root:root traspaso.txt
ls -l traspaso.txt
cat traspaso.txt
sudo chown "$(id -un):$(id -gn)" traspaso.txt
ls -l traspaso.txt
cat traspaso.txt
```

**Justificación:**
- `chown` cambia propietario y grupo; se utiliza `sudo` porque la operación requiere privilegios administrativos.
- `cat` sin `sudo` permite comprobar los permisos del usuario ordinario.
- `id -un` e `id -gn` recuperan el nombre de mi usuario y de su grupo primario para restaurar la propiedad original.

**Salida real (extracto):**

| Momento | Permisos | Propietario y grupo |
|---|---|---|
| Inicial | `-rw-------` | ronald_mendoza_89:ronald_mendoza_89 |
| Transferencia | `-rw-------` | root:root |
| Recuperación | `-rw-------` | ronald_mendoza_89:ronald_mendoza_89 |

Durante la transferencia:

```text
cat: traspaso.txt: Permission denied
```

Después de recuperar la propiedad:

```text
Reporte simulado de Tiendas Mass
```

### Después
El modo 600 no cambió. Lo que cambió fue la identidad del propietario. Cuando `root` pasó a ser propietario, mi usuario ordinario no tenía lectura por grupo ni por otros. La recuperación de la propiedad devolvió el acceso sin ampliar los permisos.

### Comprobación y recuperación
Se obtuvo la denegación esperada y se recuperó la lectura. Se restauraron propietario y grupo originales, conservando el modo 600. La verificación del 23 de diciembre mostró que `traspaso.txt` seguía en `-rw-------` y pertenecía a mi usuario y grupo.

## Cierre

- **Qué aprendí:** los permisos y la propiedad son mecanismos distintos. `chmod` modifica los permisos; `chown` modifica propietario y grupo. `ls -l` permite comprobar ambos.
- **Estado final del laboratorio:** `reporte.txt` en 640 y `traspaso.txt` en 600, ambos bajo mi usuario y grupo personal.
- **Qué quedó pendiente y por qué:** únicamente publicar esta bitácora y registrar su commit real de publicación. El código A13 es provisional. No se requiere repetir el laboratorio para documentar los resultados ya demostrados.
- **Repositorio de destino:** https://github.com/RONALD73002035/infra-ti-s03
- **Ruta de entrega:** `semana-04-permisos/bitacora-s04-s07-A13.md`.
- **Enlace al commit en GitHub:** pendiente hasta realizar el commit y push.
- **Hash del commit:** pendiente de obtener mediante `git log`.

No registrar contraseñas, tokens ni datos personales de otros usuarios.
