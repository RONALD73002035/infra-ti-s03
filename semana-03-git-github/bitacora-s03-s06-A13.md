# Bitácora — Semana 03 | Sesión 06

- **Estudiante:** Ronald Aldair Mendoza Paucar
- **Código:** A13 (provisional, por confirmar con el docente)
- **Curso:** Infraestructura de TI — UCPS
- **Entorno:** Ubuntu 22.04 LTS / WSL 1; Git 2.34.1; Visual Studio Code con extensión WSL de Microsoft
- **Carpeta real:** `~/repositorios/infra-ti-s03`
- **Rama activa:** `main`
- **Estado:** ejercicios principales ejecutados; comprobaciones finales indicadas al cierre.

## Ejercicio 4. Publicar el commit

### Antes
La incidencia tenía un commit local (`93e0e7d`) y la rama estaba un commit por delante de `origin/main`. Esperaba que el push enviara ese commit a GitHub y sincronizara ambas referencias.

### Comandos y por qué

```bash
git status
git push origin main
git status
git log -1 --oneline
```

`status` muestra el estado local; `push` transmite los commits al remoto; `log` permite comprobar el identificador y las referencias de las ramas.

### Después
La salida confirmó que el remoto avanzó desde `ce3109d` hasta `93e0e7d`:

```text
ce3109d..93e0e7d  main -> main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

El historial mostró `93e0e7d (HEAD -> main, origin/main, origin/HEAD)`. La incidencia quedó publicada y la copia local se conservó. Se había autenticado previamente GitHub CLI; no se incluyen códigos ni credenciales de autenticación.

## Ejercicio 5. Recibir un cambio de la web

### Antes
Esperaba que una modificación del README realizada desde GitHub se incorporara al repositorio local al ejecutar `pull`, sin crear conflictos ni modificar la incidencia.

### Comandos y acciones; por qué
Se añadió la línea `Revision web de practica.` al README en GitHub y se confirmó el cambio en la rama `main`. Desde Ubuntu se ejecutó:

```bash
git status
git pull --ff-only
cat README.md
git log --oneline -5
```

`pull --ff-only` descarga e integra únicamente un avance directo del historial; si hay divergencia, se detiene. `cat` permite leer el README y `log` permite identificar el nuevo commit.

### Después
En los primeros intentos apareció `Already up to date` porque todavía no se había confirmado la modificación en GitHub. Después de guardar el cambio desde la web y repetir el comando, la salida mostró:

```text
Updating 93e0e7d..9816753
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

La lectura del README local mostró la nueva línea `Revision web de practica.`. El commit recuperado fue `9816753` (`Update README.md`). No hubo conflictos. El pull recuperó el cambio remoto; no publicó cambios locales.

## Ejercicio 6. Abrir la misma carpeta con VS Code

### Antes
Esperaba abrir el repositorio de Ubuntu en Visual Studio Code y utilizar el mismo espacio de trabajo, sin modificar todavía los archivos.

### Comandos y acciones; por qué

```bash
code --version
code .
```

Se utilizó la extensión WSL de Microsoft y la opción `Reopen Folder in WSL` para trabajar dentro de `Ubuntu-22.04`. Se habilitó la confianza de la carpeta propia y se abrió el explorador de archivos.

### Después
El editor mostró el espacio `infra-ti-s03 [WSL: Ubuntu-22.04]`, el indicador `WSL: Ubuntu-22.04` y las carpetas `semana-03-git-github` y `semana-04-permisos`. Se accedió a la incidencia sin cambiar la copia del repositorio. La advertencia que recomienda WSL 2 no impidió trabajar con WSL 1.

Queda por registrar una comprobación adicional de `pwd` y `git status` desde la terminal integrada de VS Code; las verificaciones de Git mostradas en los demás ejercicios corresponden a Ubuntu.

## Ejercicio 7. Comparar el panel y la terminal

### Antes
Esperaba cambiar el estado de la incidencia desde VS Code, guardar, preparar el archivo mediante el panel Source Control y crear un commit local antes de publicarlo.

### Comandos y acciones; por qué
Se abrió `semana-03-git-github/incidencia-A13.md`, se sustituyó el estado anterior por `Estado: revisado en practica` y se guardó con Ctrl + S. Source Control mostró el archivo modificado; el símbolo `+` permite prepararlo y el botón Commit registra el contenido preparado. Se utilizó el mensaje `Actualizar estado de incidencia A13`.

Desde Ubuntu se verificó y publicó con:

```bash
git push origin main
git status
git log --oneline -5
cat semana-03-git-github/incidencia-A13.md
```

### Después
El panel de VS Code mostró la letra `M`, que indica un archivo modificado. Inicialmente se añadió la nueva línea sin retirar la anterior; se corrigió para mantener un solo estado. Se registró el commit `3d15e0d` y se publicó con éxito:

```text
9816753..3d15e0d  main -> main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

El historial mostró `3d15e0d (HEAD -> main, origin/main, origin/HEAD) Actualizar estado de incidencia A13`. La lectura final del archivo confirmó una sola línea de estado:

```text
Estado: revisado en practica
```

La revisión corresponde al ejercicio simulado; no implica que se haya reparado una incidencia real de Tiendas Mass.

## Evidencia

- Creación de incidencia: [`93e0e7d`](https://github.com/RONALD73002035/infra-ti-s03/commit/93e0e7d) — Crear incidencia simulada de Tiendas Mass A13.
- Cambio del README recuperado: [`9816753`](https://github.com/RONALD73002035/infra-ti-s03/commit/9816753) — Update README.md.
- Actualización de incidencia: [`3d15e0d`](https://github.com/RONALD73002035/infra-ti-s03/commit/3d15e0d) — Actualizar estado de incidencia A13.
- Repositorio: https://github.com/RONALD73002035/infra-ti-s03
- [Incidencia de práctica](incidencia-A13.md).
- Comprobación de publicación: salida satisfactoria de push y referencias `main` y `origin/main` coincidentes. Falta registrar una comprobación final del historial y del archivo desde el navegador tras publicar las bitácoras.

## Diferencia entre guardar, add, commit y push

| Acción | Efecto |
| --- | --- |
| Guardar | Modifica el archivo de trabajo local. |
| Add o símbolo + | Prepara la versión que entrará al próximo commit. |
| Commit | Registra la versión preparada en el historial local. |
| Push | Envía los commits al repositorio remoto. |
| Pull | Descarga e integra los cambios remotos. |

## Dificultades, dudas y partes pendientes

Se corrigieron los primeros intentos de pull confirmando el cambio web. También se abrió el repositorio nuevamente en contexto WSL para trabajar dentro de Ubuntu. Queda comprobar la terminal integrada y la publicación final desde el navegador. El código A13 todavía es provisional. La guía propone un repositorio privado; se mantuvo público por decisión del estudiante para facilitar la revisión del docente.

## Conclusión

Se comprobó el flujo de control de versiones desde Ubuntu, GitHub y Visual Studio Code mediante commits reales y operaciones de sincronización sin conflictos. Guardar un archivo, preparar su contenido, confirmar una versión y publicarla son acciones distintas.
