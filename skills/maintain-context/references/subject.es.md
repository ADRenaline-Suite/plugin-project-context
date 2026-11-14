<p align="right">Idioma:&emsp;<a href="subject.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Contexto del proyecto](../../../README.es.md) / [Mantener el contexto](../SKILL.es.md)

# Asunto

Fuente: Martraire, *Living Documentation* (2019). Un hecho que ya vive en un archivo se copia de ese archivo, con la ruta y el momento en que se leyó. El corte de carpeta es `adrenaline/software-architect/008-adr-asunto-subcarpeta.md`.

El agente lee `subject.md`, no este archivo.

## Qué arregla

Un proyecto nombrado tiene una carpeta que una tarea posterior puede abrir sin cargar el workspace. La carpeta lleva dos archivos: cómo arranca ese proyecto, y las rutas que un archivo de ese proyecto declara. Un catálogo en la raíz de la salida dice qué carpeta abrir para una ruta de código. `/context-start` no hace esto. No abre una carpeta por cada `package.json`.

## Cómo hacerlo

1. El asunto es un proyecto, una app, un servicio, una librería o un dominio que la persona nombró en este turno. No añadas un nombre que no usó. La carpeta es ese nombre en kebab-case. Si ya lo escribió en kebab-case, consérvalo.
2. Lee solo ese proyecto. La ruta de código es una ruta relativa que se leyó y pertenece a ese nombre. Si esa ruta es un directorio, la celda del catálogo añade `/**` para que un archivo debajo coincida con la fila.
3. Escribe dos archivos en `<subject>/`, cada uno con su `<NNN>`, el siguiente número libre de toda la carpeta de salida. No reinicies el número dentro de `<subject>/`. No escribas un solo archivo corto que junte los dos.
   - `<NNN>-entry-<tema>.md` — ruta de código, puerto, cómo arranca, dependencias, y el rol o una advertencia.
   - `<NNN>-routes-<tema>.md` — la tabla de rutas.
4. Cada viñeta y cada celda cita un archivo que se leyó, o dice «no observado». No pegues el archivo fuente. No inventes un comando de arranque, un puerto, una ruta, una capa, un stack, un rol ni una advertencia. Un rol o una advertencia («shell», «no implementar lógica de dominio aquí») se escribe solo cuando un README u otro archivo de ese proyecto lo dice. Copia esa frase y nombra la ruta.
5. Puerto: el número que dice un README, un manifiesto, `angular.json`, `launchSettings.json` o un archivo de proxy. Cómo arranca: el comando que dice un README, un script de paquete o un archivo de arranque. Una viñeta por hecho, con las palabras de ese archivo. Dependencias: los nombres que lista un manifiesto o un README. No describas una dependencia que el archivo no describe.
6. Rutas. No pegues el TypeScript ni el controlador. Copia una fila por ruta que el archivo declara.
   - Un archivo de rutas de navegación (`*.routes.ts` o el archivo que el proyecto usa para navegar): columnas Path, Component, Notes. Path es la ruta que navega una persona, compuesta con el path padre que ese mismo archivo anida. Component es el nombre del componente, o el destino del redirect que el archivo escribe. Notes es un guard, un comentario u otra palabra que ese mismo archivo pone en esa ruta. Una nota vacía se queda vacía. No añadas «legacy» si el archivo no lo dice.
   - Controladores o un archivo de API: columnas Method, Route, Notes. Method es el atributo HTTP. Route es el prefijo más la ruta de la acción, como esos atributos lo dicen. Notes es `Authorize`, un valor de roles o un comentario de esa acción. No escribas una descripción que el archivo no contiene.
   - Se leyeron los dos: dos tablas en el archivo de rutas, cada una con su ruta de fuente.
   - No se leyó archivo de rutas ni controlador: una tabla, una fila, cada celda «no observado». No etiquetes esa tabla como web o API.
7. El catálogo es `<NNN>-catalog-<tema>.md` en la raíz de la salida. Cubre todos los asuntos, así que no va dentro de `<subject>/`. Columnas: Code path, Folder, Files. Una fila por carpeta de asunto que exista después de este turno. Files nombra el archivo de entrada y el de rutas. Si hay un catálogo aceptado, escribe el siguiente, copia sus filas, sustituye la fila de este asunto y marca el catálogo anterior `superseded`. No lo enmiendes en el mismo archivo. El catálogo no enlaza un manual de arquitectura ni una práctica de pruebas.
8. `STATUS.md` y `ORIGIN.json` se quedan en la raíz de la salida. La celda `archivo` de la entrada y de las rutas es `<subject>/<file>`. La del catálogo es el nombre del archivo solo. `notas`: `sources: <ruta>, <ruta>; read: <yyyy-MM-ddTHH:mm:ssZ>`. Sin `|` dentro de `notas`.
9. Si hay un índice aceptado, escribe el siguiente índice en la raíz de la salida. Copia su propósito, su apuntador y su salida de la suite. «Dónde mirar después» apunta a la entrada nueva, al archivo de rutas nuevo y al catálogo, y quita la fila que este turno sustituyó. Marca el índice anterior `superseded`. No enmiendes ese índice en el mismo archivo. El catálogo es el archivo que una tarea posterior abre para elegir carpeta. El índice conserva `N` y estado. Si no hay índice aceptado, escribe los dos archivos y el catálogo, y di que `/context-index` los registra.
10. Un `<NNN>-subject-<tema>.md` anterior de este mismo asunto queda `superseded` por el archivo de entrada. No lo edites en el mismo archivo. No escribas `.cursor/rules`, un manual de arquitectura, un modelo de dominio ni una práctica de pruebas. No muevas `.cursor/_context/`.

## Plantilla

Entrada, `<subject>/<NNN>-entry-<tema>.md`:

```markdown
# <NNN> — <asunto>

- Estado: accepted | proposed
- Asunto: <nombre que usó la persona>
- Ruta de código: <ruta relativa, o no observado>
- Puerto: <número que dice un archivo, o no observado>
- Lectura: <yyyy-MM-ddTHH:mm:ssZ>

## Cómo arranca

- <un hecho de un archivo que se leyó, con esa ruta, o no observado>

## Dependencias

- <nombres que lista un manifiesto o un README, o no observado>

## Rol

- <un rol o una advertencia que un archivo de este proyecto dice, con esa ruta, o no observado>

## No observado

- <qué se buscó y no se encontró>
```

Rutas, `<subject>/<NNN>-routes-<tema>.md`. Usa la tabla que corresponde al archivo. La otra forma no se escribe.

```markdown
# <NNN> — Rutas de <asunto>

- Estado: accepted
- Asunto: <nombre que usó la persona>
- Ruta de código: <ruta relativa, o no observado>
- Fuente: <archivo de rutas o de API, o no observado>
- Lectura: <yyyy-MM-ddTHH:mm:ssZ>

| Path | Component | Notes |
| --- | --- | --- |
| <ruta, o no observado> | <componente o redirect, o no observado> | <guard o comentario, o vacío> |
```

```markdown
| Method | Route | Notes |
| --- | --- | --- |
| <método, o no observado> | <ruta, o no observado> | <Authorize, roles o un comentario, o vacío> |
```

Catálogo, `<NNN>-catalog-<tema>.md` en la raíz de la salida:

```markdown
# <NNN> — Catálogo

- Estado: accepted
- Lectura: <yyyy-MM-ddTHH:mm:ssZ>

Abre la carpeta de la ruta de código en la que estás.

| Code path | Folder | Files |
| --- | --- | --- |
| <ruta relativa>/** | <subject>/ | <NNN>-entry-<tema>.md, <NNN>-routes-<tema>.md |
```

## Ejemplo

La persona nombra `admin-web`. `apps/frontend/admin-webapp/README.md` dice que la app arranca con `ng serve` y abre `http://localhost:4200/`. `package.json` lista `@jupiter/core` y `@jupiter/iam-shared`. Ningún archivo dice un rol. `src/app/app.routes.ts` declara `''` con redirect a `login`, `login` hacia `LoginPageComponent`, y `app` con `canActivate: authGuard`.

La entrada es `adrenaline/project-context/admin-web/004-entry-admin-web.md`. El puerto es 4200, de ese README. Las dependencias son esos dos nombres. Rol: no observado.

El archivo de rutas es `admin-web/005-routes-admin-web.md`. Tres filas, copiadas de `app.routes.ts`. La nota de `app` es `authGuard`. La fuente no se pega.

El catálogo es `006-catalog-workspace.md` en la raíz de la salida. Su fila es `apps/frontend/admin-webapp/**`, carpeta `admin-web/`, archivos `004-entry-admin-web.md` y `005-routes-admin-web.md`. El índice, si había uno aceptado, es el siguiente `<NNN>` y el índice anterior queda `superseded`.

Un proyecto sin archivo de rutas igual recibe el archivo de rutas. Su tabla es una fila de «no observado».

## Prerrequisitos

- **Nombre.** La persona nombra el proyecto en este turno. Si no lo nombra, no escribas nada de esta pieza.

## Prompts

En un mensaje:

```text
/context-subject <proyecto>
Lee solo ese proyecto. Escribe la entrada y la tabla de rutas a partir de archivos que lo digan. Deja un puerto, un rol o una ruta que falte como no observado.
```

No hay command anterior.

## Done

- La persona nombró el asunto. No se añadió otro proyecto. No se creó una carpeta a partir de un `package.json` que la persona no nombró.
- `<subject>/` tiene un archivo de entrada y un archivo de rutas. Cada uno tiene su `<NNN>`, el siguiente número libre de toda la carpeta de salida. La celda `archivo` es `<subject>/<file>`.
- La entrada cita un archivo para el puerto, el comando de arranque, cada dependencia y cualquier rol o advertencia, o ese campo dice «no observado». No se escribió un rol a partir de una suposición.
- La tabla de rutas tiene una fila por ruta que un archivo declara, o una fila de «no observado». No se escribió una ruta a partir de un archivo que no se leyó. El archivo fuente no se pegó.
- El catálogo en la raíz de la salida tiene una fila de este asunto: ruta de código, carpeta y los dos archivos. Un catálogo aceptado no se editó en el mismo archivo.
- No se escribió `.cursor/rules`, un manual de arquitectura, un modelo de dominio ni una práctica de pruebas. `.cursor/_context/` se quedó donde está.
- Un índice aceptado, cuando existía, tiene un archivo siguiente que nombra la entrada, el archivo de rutas y el catálogo, y el índice anterior queda `superseded`. Ese índice anterior no se editó en el mismo archivo.
