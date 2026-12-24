# Bitácora — Semana 03 | Sesión 05

- **Estudiante:** Ronald Aldair Mendoza Paucar
- **Código:** A13 (provisional, por confirmar con el docente)
- **Curso:** Infraestructura de TI — UCPS
- **Entorno:** Ubuntu 22.04 LTS / WSL 1; Git 2.34.1
- **Carpeta real:** `~/repositorios/infra-ti-s03`
- **Rama activa:** `main`
- **Caso:** incidencia simulada de Tiendas Mass; no representa infraestructura real.
- **Estado:** ejercicios ejecutados.

## Ejercicio 1. Clonar desde GitHub

### Antes
Esperaba obtener una copia local del repositorio `infra-ti-s03`, con el README inicial y el historial de Git. El cambio sería local; no modificaría el repositorio de GitHub.

### Comandos y por qué

```bash
cd ~/repositorios
git clone https://github.com/RONALD73002035/infra-ti-s03.git
cd infra-ti-s03
pwd
git status
git branch --show-current
git remote -v
```

`clone` descarga el repositorio y su historial; `cd` y `pwd` permiten ubicar la carpeta real. `status`, `branch` y `remote` permiten comprobar el estado, la rama y la dirección del repositorio remoto.

### Después
La clonación terminó correctamente. La ruta real fue `/home/ronald_mendoza_89/repositorios/infra-ti-s03`. La rama activa fue `main`; `origin` apuntó a la URL del repositorio en GitHub. La salida de `git status` confirmó:

```text
On branch main
Your branch is up to date with 'origin/main'.
nothing to commit, working tree clean
```

La carpeta local quedó sincronizada con el remoto y sin modificaciones pendientes.

## Ejercicio 2. Configurar la autoría

### Antes
Esperaba configurar el nombre y el correo de autor de los commits de este repositorio, sin modificar el contenido de GitHub.

### Comandos y por qué

```bash
git config --local user.name "Ronald Aldair Mendoza Paucar"
git config --local user.email "$(git config --global user.email)"
git config --local --get user.name
git config --local --get user.email
```

`--local` limita la configuración al repositorio actual. La opción `--get` permite consultar lo configurado. Se reutilizó el correo noreply previamente configurado en Git para no exponer el correo personal.

### Después
Se configuró el nombre del estudiante y su correo noreply. Durante el primer intento se concatenaron dos comandos (`statusgit`), por lo que fue necesario ejecutar nuevamente la configuración del nombre. El commit posterior se realizó sin errores de identidad. El nombre y correo identifican la autoría; no constituyen una autenticación de acceso a GitHub.

## Ejercicio 3. Guardar, preparar y confirmar la incidencia

### Antes
Esperaba crear una incidencia local sin seguimiento, preparar su contenido para un commit y registrar una versión en el historial local. Antes del push, GitHub no recibiría esa versión.

### Comandos y por qué

```bash
nano semana-03-git-github/incidencia-A13.md
git status
git add semana-03-git-github/incidencia-A13.md
git status
git --no-pager diff --cached
git commit -m "Crear incidencia simulada de Tiendas Mass A13"
git status
git log -1 --oneline
```

`nano` permite crear el archivo. `status` identifica su estado; `add` prepara el contenido y `diff --cached` muestra exactamente lo preparado. `commit` registra esa versión local y `log` permite comprobar el identificador real.

### Después
Tras guardar el archivo, Git mostró `Untracked files`. Después de `git add`, mostró `Changes to be committed` y el nuevo archivo `semana-03-git-github/incidencia-A13.md`. La diferencia preparada contenía seis líneas, entre ellas `Estado: pendiente de validacion`.

El commit se creó correctamente:

```text
[main 93e0e7d] Crear incidencia simulada de Tiendas Mass A13
 1 file changed, 6 insertions(+)
```

A continuación, `git status` indicó:

```text
Your branch is ahead of 'origin/main' by 1 commit.
nothing to commit, working tree clean
```

La salida demuestra que el cambio estaba registrado localmente pero aún no se había publicado. Un árbol limpio, por sí solo, no significa que se haya realizado un push.

## Reto de comprensión y salida individual

- **Guardar:** modifica el archivo de trabajo en la PC; puede permanecer sin seguimiento.
- **Add:** prepara la versión del archivo para el siguiente commit.
- **Commit:** registra el cambio preparado en el historial local.
- **Clone:** copia un repositorio y su historial.
- **Autoría frente a acceso:** `user.name` y `user.email` identifican al autor. Una operación autenticada de escritura, como un push correcto, demuestra acceso al remoto.
- Ninguno de los pasos guardar, add y commit envía por sí solo el cambio a GitHub.

## Evidencia y conclusión

- Commit real de la incidencia: [`93e0e7d`](https://github.com/RONALD73002035/infra-ti-s03/commit/93e0e7d).
- Repositorio: https://github.com/RONALD73002035/infra-ti-s03
- [Archivo de incidencia](incidencia-A13.md).
- Estado de publicación: el commit inicialmente fue local; se publicó posteriormente en la práctica de la sesión 06.
- Se empleó la organización por semanas en lugar de la carpeta de ejemplo de la guía. El repositorio se mantuvo público por decisión del estudiante para facilitar la revisión; la guía propone visibilidad privada.

La práctica permitió distinguir el archivo de trabajo, el área de preparación y el historial local mediante resultados reales. El código A13 es provisional.
