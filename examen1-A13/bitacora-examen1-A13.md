# Examen 1 Compucenter

Estudiante: Ronald Aldair Mendoza Paucar  
Código: A13 (provisional)  
Entorno: Ubuntu 22.04 LTS / WSL 1  
Ruta del repositorio: `~/repositorios/infra-ti-s03`  
Rama de trabajo: `main`  
Estado: parcial (ejercicios prácticos ejecutados; entrega pendiente)

## 1. Preparar el espacio

### Antes y predicción

Espero crear la carpeta `examen1-A13` dentro del repositorio y las tres subcarpetas solicitadas, sin afectar los trabajos anteriores.

### Comandos y salida real

```bash
cd ~/repositorios/infra-ti-s03
mkdir examen1-A13 && cd examen1-A13 && mkdir entrada salida backup && pwd && ls
```

```text
/home/ronald_mendoza_89/repositorios/infra-ti-s03/examen1-A13
backup  entrada  salida
```

### Después y explicación

Usé `mkdir` para crear las carpetas, `cd` para ingresar al directorio y `pwd` y `ls` para comprobar la ubicación y su contenido. Se crearon las tres carpetas esperadas. El operador `&&` permitió continuar solo cuando el comando anterior terminó correctamente.

## 2. Crear el registro

### Antes y predicción

Espero crear `entrada/ordenes.txt` con las cinco órdenes indicadas y comprobar que el contenido coincida con el enunciado.

### Comandos y salida real

```bash
nano entrada/ordenes.txt
cat entrada/ordenes.txt
```

```text
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

### Después y explicación

Usé `nano` para crear y guardar el registro y `cat` para mostrar su contenido. Se obtuvieron las cinco líneas solicitadas, conservando los separadores y estados de las órdenes.

## 3. Obtener pendientes

### Antes y predicción

Espero obtener únicamente las órdenes OT201 y OT203, cuyo estado es PENDIENTE. El archivo de entrada debe conservar las cinco órdenes.

### Comandos y salida real

```bash
grep "PENDIENTE" entrada/ordenes.txt > salida/pendientes.txt
cat salida/pendientes.txt
```

```text
OT201|PC|RAM|PENDIENTE
OT203|PC|FUENTE|PENDIENTE
```

```bash
cat entrada/ordenes.txt
```

```text
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

```bash
wc -l entrada/ordenes.txt salida/pendientes.txt
```

```text
5 entrada/ordenes.txt
2 salida/pendientes.txt
7 total
```

### Después y explicación

Usé `grep` para seleccionar las líneas con PENDIENTE. La redirección `>` guarda la salida en otro archivo, creándolo o reemplazando su contenido. Con `cat` y `wc -l` comprobé que el original conserva cinco órdenes y el archivo resultante contiene dos.

## 4. Conservar respaldo

### Antes y predicción

Espero copiar el registro y renombrar únicamente la copia. El original y el respaldo deben conservar las mismas cinco órdenes.

### Comandos y salida real

```bash
cp entrada/ordenes.txt backup/ordenes-copia.txt
mv backup/ordenes-copia.txt backup/ordenes-respaldo.txt
ls -l entrada backup
```

```text
backup:
total 0
-rw-r--r-- 1 ronald_mendoza_89 ronald_mendoza_89 132 Dec 23 21:25 ordenes-respaldo.txt

entrada:
total 0
-rw-r--r-- 1 ronald_mendoza_89 ronald_mendoza_89 132 Dec 23 21:23 ordenes.txt
```

```bash
cat backup/ordenes-respaldo.txt
```

```text
OT201|PC|RAM|PENDIENTE
OT202|LAPTOP|SSD|ENTREGADO
OT203|PC|FUENTE|PENDIENTE
OT204|LAPTOP|TECLADO|EN_REVISION
OT205|PC|SSD|ENTREGADO
```

```bash
cmp entrada/ordenes.txt backup/ordenes-respaldo.txt
echo $?
```

```text
0
```

### Después y explicación

Usé `cp` para copiar el registro y `mv` para cambiar el nombre de la copia. `ls` y `cat` permitieron comprobar la existencia y el contenido del respaldo. Ambos archivos tienen 132 bytes. El resultado 0 de `cmp` confirma que los contenidos son iguales.

## 5. Cambiar permisos

### Antes y predicción

Con 600 espero que solo el propietario pueda leer y escribir. Con 640 espero que el grupo también pueda leer, sin modificar el contenido del archivo.

### Comandos y salida real

```bash
chmod 600 salida/pendientes.txt
ls -l salida/pendientes.txt
sha256sum salida/pendientes.txt
```

```text
-rw------- 1 ronald_mendoza_89 ronald_mendoza_89 49 Dec 23 21:24 salida/pendientes.txt
7c5df5eaace639ef56dc15b56345986bce73a5a3b0f1ebd4036e21e47c001c13  salida/pendientes.txt
```

```bash
chmod 640 salida/pendientes.txt
ls -l salida/pendientes.txt
sha256sum salida/pendientes.txt
```

```text
-rw-r----- 1 ronald_mendoza_89 ronald_mendoza_89 49 Dec 23 21:24 salida/pendientes.txt
7c5df5eaace639ef56dc15b56345986bce73a5a3b0f1ebd4036e21e47c001c13  salida/pendientes.txt
```

### Después y explicación

Usé `chmod` para modificar los permisos y `ls -l` para comprobarlos. Con 600, el propietario tiene lectura y escritura; el grupo y otros no tienen permisos. Con 640, el grupo obtiene lectura y los demás permisos se mantienen. El propietario y el grupo reales son `ronald_mendoza_89`. Con `sha256sum` comprobé que el contenido no cambió. El modo final es 640.

## 6. Resolver preguntas de roles

### Antes y predicción

Espero identificar los permisos correspondientes a cada usuario según sea propietario, miembro del grupo u otro usuario.

### Comandos y salida real

No se ejecutaron comandos porque el ejercicio es de interpretación. El enunciado presenta el siguiente caso:

```text
-rw-rw----  tecnico  cc_taller  orden.txt
```

### Después y explicación

**a)** Con 660, `tecnico` puede leer y escribir por ser propietario. `tecnico02` puede leer y escribir por pertenecer al grupo `cc_taller`. `ventas01` no puede leer ni escribir porque pertenece a otros.

**b)** Con 640, `tecnico02` conserva la lectura, pero pierde la escritura. El propietario y otros mantienen sus permisos anteriores.

**c)** `sudo chown supervisor:cc_taller orden.txt` cambiaría el propietario a `supervisor` y mantendría el grupo `cc_taller`. `chown` modifica el propietario o grupo; `chmod` modifica los permisos. No se ejecutó la orden ficticia ni se crearon usuarios.

## 7. Registrar y entregar

### Antes y predicción

Espero registrar únicamente la bitácora y `salida/pendientes.txt` en Git, conservando el registro original y el respaldo en Ubuntu. La publicación remota requiere una comprobación adicional.

### Comandos y salida real

```bash
git status --short
git add bitacora-examen1-A13.md salida/pendientes.txt
git diff --cached --name-only
git commit -m "Examen parcial Compucenter A13"
git log -1 --oneline
git status
```

Archivos preparados (salida real):

```text
examen1-A13/bitacora-examen1-A13.md
examen1-A13/salida/pendientes.txt
```

Commit y estado (fragmentos de la salida real):

```text
[main 6b4d278] Examen parcial Compucenter A13
 2 files changed, 244 insertions(+)
 create mode 100644 examen1-A13/bitacora-examen1-A13.md
 create mode 100644 examen1-A13/salida/pendientes.txt
6b4d278 (HEAD -> main) Examen parcial Compucenter A13
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
```

### Después y explicación

Con `git add` preparé los dos archivos solicitados. Con `git diff --cached --name-only` comprobé sus nombres y con `git commit` registré el cambio local. `git log` mostró el commit `6b4d278`. Git indicó que la rama local estaba un commit por delante de `origin/main`; las carpetas `backup/` y `entrada/` permanecieron sin seguimiento. El modo 100644 mostrado por Git no equivale al permiso 640 verificado en Ubuntu: Git no conserva todos los permisos POSIX.

No ejecuté `git push` para el examen. El registro local está comprobado, pero la publicación remota y la entrega todavía están pendientes.

## Cierre

Qué conservé y qué cambió: conservé las cinco órdenes del registro original y su respaldo. Generé el archivo de dos órdenes pendientes y cambié sus permisos a 640 sin modificar su contenido. Registré la bitácora y el archivo de pendientes en Git.

Qué quedó pendiente: confirmar el código A13 con el docente, revisar las respuestas del ejercicio 6 y confirmar el medio de publicación y entrega del examen.

Incidencia técnica (sin credenciales): ninguna en los ejercicios prácticos del 1 al 5.

Enlace de entrega: pendiente de confirmar y verificar. Commit local de registro del examen: `6b4d278`.
