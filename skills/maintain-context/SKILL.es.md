---
name: maintain-context
description: Deja la foto vigente de un proyecto. El primer escaneo escribe el índice, el límite, cada corte que tenga fuente, el mapa y la recomendación cuando se leyó una señal. Un cambio posterior publica una instantánea nueva. Úsalo cuando el agente necesita esa foto, también si la forma del proyecto aún no se conoce o si varios proyectos comparten un workspace.
---

<p align="right">Idioma:&emsp;<a href="SKILL.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Contexto del proyecto](../../README.es.md)

# Mantener el contexto

Deja una foto del proyecto que una tarea posterior pueda abrir sin cargar el repositorio entero. La foto es un índice, un límite y cortes cortos. Cada hecho aceptado cita el archivo del que se leyó.

Fuente: ISO/IEC/IEEE 42010:2022 (entidad de interés y entorno); Rozanski y Woods, *Software Systems Architecture*, 2.ª ed. (2011), vista de contexto; C4 nivel 1 y el paisaje de sistemas (https://c4model.com/diagrams/system-context); Evans, *Domain-Driven Design* (2003), bounded context y context map; Martraire, *Living Documentation* (2019), una sola fuente de verdad y una instantánea nueva. Los nombres de plugins de la suite salen de `adrenaline/software-architect/003-adr-profesiones-areas-catalogo.md` cuando ese archivo está en el workspace. No son una práctica externa.

El agente lee `SKILL.md`, no este archivo.

## Antes de escribir

1. Lee solo la referencia de esta situación: [empezar](references/start.es.md), [índice](references/index.es.md), [límite](references/boundary.es.md), [corte](references/slice.es.md), [mapa](references/map.es.md), [recomendación](references/recommendation.es.md), [asunto](references/subject.es.md) o [refresco](references/refresh.es.md).
2. Un command nombra una referencia. Escribe solo esa situación. `/context-start` es la primera foto: el índice, el límite, cada corte que tenga fuente, el mapa y la recomendación cuando se leyó una señal. No refresca.
3. Un pedido que pide la foto del proyecto y no nombra un command hace lo mismo que `/context-start`. Cada pieza tiene su archivo fijo. Un asunto sin fuente, y una recomendación sin señal, no son archivos.
4. No dibujes un diagrama, ni un ADR, ni un modelo de dominio, ni un documento para un lector, ni copies el skill de otro plugin. Pide ese plugin cuando el pedido es su artefacto.
5. No instales un plugin. No escribas `.cursor/rules`, una carpeta de agents, commands ni skills. El índice lleva una frase de apuntador. `/context-start` escribe esa misma frase una vez en `AGENTS.md` en la raíz del proyecto y no reescribe el resto de ese archivo.
6. Una carpeta es salida de la suite solo cuando se leyó su `ORIGIN.json` y `suite` es `ADRenaline-Suite`. El índice registra la carpeta, el plugin y ese archivo. Los pasos están en [índice](references/index.es.md). No la infieras por el nombre de la carpeta. No copies los archivos de dentro al índice. No instales el plugin porque la carpeta exista. Un archivo de dentro puede citarse cuando se leyó para otro asunto.

## Idioma

Las instrucciones siguen en inglés. Escribe el artefacto en el idioma del pedido. Si el pedido nombra un idioma, usa ese. Si no, usa el idioma en el que está escrito el pedido. Conserva los nombres que la persona ya usó. Traduce los encabezados de la plantilla y mantén los mismos campos. El tipo del nombre sigue en inglés (`index`, `boundary`, `slice`, `map`, `recommendation`, `entry`, `routes`, `catalog`). Las columnas de `STATUS.md` siguen `archivo`, `estado`, `notas`. La respuesta usa ese mismo idioma. Los prompts de la referencia están en inglés: muéstralos en el idioma del pedido y conserva el nombre del command.

## Si falta un prerrequisito

Un dato que falta no detiene el índice, el límite ni el mapa. Lo que no se leyó son las palabras «no observado». Una hipótesis sin fuente se queda en `proposed`.

Un corte cuyo asunto no tiene una fuente leída se escribe igual, y cada dato dice «no observado». Una recomendación sin señal se omite y el resto de la tarea se entrega. Una carpeta de asunto se abre solo cuando la persona nombró ese proyecto. Un refresco sin `STATUS.md` crea ese archivo y sigue. No respondas solo con «Falta:».

## Entrega

La carpeta es `adrenaline/project-context/` en la raíz del proyecto. Si `.cursor/adrenaline.json` tiene `outputDirs["plugin-project-context"]` con una ruta relativa, sin `..` y no absoluta, usa esa ruta. Si falta el archivo, la clave o una ruta válida, usa `adrenaline/project-context/` y, en el último caso, dilo. Si `adrenaline/project-context/` aún no existe y `project-context/` en la raíz ya tiene el `ORIGIN.json` o el `STATUS.md` de este plugin, sigue escribiendo ahí y dilo. Crea la carpeta si no existe. No escribas fuera de ella, salvo la frase de apuntador que `/context-start` deja en `AGENTS.md`. El índice, el catálogo y un archivo de todo el workspace se quedan en la raíz de la salida. Este plugin no numera (`adrenaline/software-architect/001-adr-estado-numeros-inmutabilidad.md`, enmienda del 2026-11-21).

El nombre no lleva `<NNN>`. Una pieza es un archivo, y se corrige en el mismo sitio. En la raíz: `index.md`, `boundary.md`, `map.md`, `catalog.md`, `recommendation.md` y `slice-<asunto>.md`. `<asunto>` del corte es `run`, `conventions`, `modules`, `gaps`, o el nombre que la persona usó. `/context-subject` pone `entry.md` y `routes.md` de un proyecto nombrado en `<asunto>/`. La celda `archivo` es `<asunto>/<archivo>` para esos dos, y el nombre solo para un archivo de la raíz (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Al escribir el archivo vivo, borra cada archivo numerado de esa misma pieza (`<NNN>-index-*.md`, `<NNN>-boundary-*.md`, `<NNN>-map-*.md`, `<NNN>-catalog-*.md`, `<NNN>-recommendation-*.md`, `<NNN>-slice-<asunto>.md`, y `<asunto>/<NNN>-entry-*.md`, `<asunto>/<NNN>-routes-*.md`, `<asunto>/<NNN>-subject-*.md`). Quita esas filas de `STATUS.md`. No las marques `superseded`.

Mantén `<carpeta>/STATUS.md` con columnas `archivo`, `estado` y `notas`. Si el archivo aún tiene `N` y `sustituye`, reescribe la tabla a estas tres columnas y conserva una fila solo para un archivo que siga.

Mantén `<carpeta>/ORIGIN.json` junto a `STATUS.md`. No es un archivo de contexto y no tiene fila en `STATUS.md`. Escríbelo cuando se crea la carpeta. En una entrega posterior, vuelve a escribirlo solo si falta o si un campo difiere. Los campos son `suite` `ADRenaline-Suite`, `plugin` `plugin-project-context`, `repository` `https://github.com/ADRenaline-Suite/plugin-project-context` y `convention` `adr-001`. El marcador nombra la carpeta. No dice que cada archivo de dentro siga sin cambios. No numera los archivos de dentro.

`notas` de un corte, una entrada, un archivo de rutas, un catálogo, un mapa o una recomendación lista `sources: <ruta relativa>, <ruta relativa>; read: <marca UTC>` con `yyyy-MM-ddTHH:mm:ssZ`. No pongas `|` dentro de `notas`: rompe la tabla de `STATUS.md`. Las rutas son relativas a la raíz del proyecto, sin `..`. Una fila de juicio (propósito del índice, límite, recomendación) usa los mismos `sources:` y `read:` cuando se leyó un archivo. El hook de sesión lee esas notas y puede añadir `drift:`. No cambia `estado` y no escribe un archivo nuevo.

Si la pieza ya tiene un archivo, edita ese archivo. Una fuente citada que cambió actualiza el hecho extraído y `read:` en el mismo archivo. Un refresco no reescribe el propósito del índice, el límite ni la recomendación: añade `drift:` y deja `estado`. El command de esa pieza edita el mismo archivo.

`proposed` para una hipótesis y para toda recomendación hasta que la persona diga que esa lista es la que hay que seguir. `accepted` para un hecho que cita una fuente, incluido un «no observado» explícito. `deprecated` si sigue legible y ya no es el preferido. Este plugin no usa `superseded`. Al cerrar, di la carpeta, el archivo y el estado.

## Terminado

Antes de cerrar, evalúa esta lista y la lista `## Done` de la referencia de esta situación. Un command fija la situación: usa la referencia que ese command nombra. Cada ítem es cierto, o corriges la entrega en este turno. No dejes un archivo que falle un ítem. No lo marques `accepted` mientras un ítem falle. Una plantilla que la referencia nombra se aplica y se anota bajo Assumed; la entrega usa el estado que esa referencia nombra. Un prerrequisito que aún detiene la entrega no es una lista fallida: sigue «Si falta un prerrequisito» y escribe la pieza a partir de lo leído y del pedido, y sigue.

- Un command distinto de `/context-start` escribe solo la situación que nombra. `/context-start` escribe la primera foto, cada pieza en su archivo fijo. No refresca y no abre una carpeta de asunto. `/context-subject` escribe, por cada proyecto que la persona nombró, `entry.md` y `routes.md` en esa carpeta, y actualiza `catalog.md` en la raíz de la salida.
- Los archivos están solo en la carpeta de salida, con el nombre que dice Entrega. Una pieza se corrige en el mismo archivo. No se escribió un archivo `<NNN>`. Un archivo numerado de esa misma pieza se borró y su fila salió. `STATUS.md` coincide con los archivos y con el estado que esta situación permite. Un hueco que la referencia deja en `proposed` sigue en `proposed`.
- `ORIGIN.json` está en la carpeta de salida. Sus cuatro campos coinciden con este plugin. No tiene fila en `STATUS.md`.
- El idioma del artefacto coincide con el pedido. Las columnas de `STATUS.md` siguen `archivo`, `estado`, `notas`.
- Cada campo que la plantilla exige está lleno. No queda un hueco (`#…`, `<task>`, `TBD`, lorem ipsum). Un campo que la referencia manda dejar en blanco hasta que llegue el dato está en blanco a propósito, y el estado es el que nombra la referencia.
- No se añadió nada que este skill prohíbe. La referencia nombra qué queda fuera.
- La respuesta nombra la carpeta, los archivos y el estado. Si se aplicó una plantilla, la respuesta cierra con el bloque Assumed, una línea por plantilla, con el command que la cambia y el command que regenera esta pieza. Un blanco dejado a propósito nombra el command que lo llena.

## Ejemplo

Entrada: una carpeta `billing/` cuyo encabezado de `README.md` es «Billing API», sin más archivos fuente. El pedido es «¿qué es este proyecto?», en español, y no nombra un command.

Salida `accepted`: `index.md` (entidad de interés Billing API, fuente `README.md`; dónde mirar después nombra `boundary.md` y `map.md`), `boundary.md` (dentro: este repositorio; fuera y entidades externas: «no observado») y `map.md` (una fila, relación «no observado»). Sin corte: ninguno de los cuatro asuntos tiene fuente. Sin recomendación: no se leyó una señal. La respuesta nombra `adrenaline/project-context/`, los tres archivos y `accepted`.
