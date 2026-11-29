<p align="right">Idioma:&emsp;<a href="refresh.md" style="vertical-align:middle"><img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-off.svg" align="middle" style="vertical-align:middle"></a> <img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-on.svg" align="middle" style="vertical-align:middle"></p>

[🏠 Contexto del proyecto](../../../README.es.md) / [Mantener el contexto](../SKILL.es.md)

# Refresco del contexto

Fuente: Martraire, *Living Documentation* (2019). Un hecho se copia del archivo que lo dice. La enmienda del 2026-11-21 de `adrenaline/software-architect/001-adr-estado-numeros-inmutabilidad.md` corrige ese extracto en el mismo archivo.

El agente lee `refresh.md`, no este archivo.

## Qué fija

Los cortes cuyas fuentes citadas cambiaron, y una nota de deriva en un juicio que el hook o este command encontró viejo. No acepta por su cuenta un propósito, un límite o una recomendación nuevos.

## Cómo hacerlo

1. Lee `STATUS.md`. Si falta, créalo y sigue.
2. Para cada corte `accepted` y cada entrada, archivo de rutas y catálogo `accepted`, lee las rutas de `notas` (`sources:`). Un archivo de asunto `accepted` anterior se lee igual.
3. Si esos archivos no cambiaron, deja la fila.
4. Si cambió un hecho extraído de un corte, de una entrada, de un archivo de rutas, del catálogo o del mapa, edita ese mismo archivo. Actualiza el hecho y `read:`. Déjalo `accepted`. Borra un archivo numerado de esa misma pieza y quita su fila. No lo marques `superseded`.
5. Si «Dónde mirar después» en `index.md` nombra un archivo que este turno reemplazó, edita esa sección para que nombre el archivo vivo. Ese apuntador es un hecho. No reescribas el propósito.
6. Lee `ORIGIN.json` en cada hijo directo de la raíz del proyecto, en cada hijo directo de `adrenaline/` en esa raíz, y en cada ruta de `outputDirs` de `.cursor/adrenaline.json`. Una ruta encontrada dos veces es una fila. No recorras ningún otro directorio. `adrenaline/` mismo no es una fila. Si `index.md` no tiene la sección de salida de la suite, o sus filas no coinciden con esos archivos, edita `index.md`. Conserva el propósito y el apuntador. Actualiza la salida de la suite y, si este turno reemplazó un archivo, dónde mirar después. Un marcador que falta o no es válido no es una fila. No infieras una carpeta por su nombre.
7. Si cambió una fuente citada por el propósito del índice, el límite o la recomendación, no reescribas ese juicio. Añade `drift: <ruta>` en `notas` cuando aún no esté. Deja `estado` como está. La respuesta nombra el command que lo republica: `/context-index`, `/context-boundary` o `/context-recommend`.
8. No abras un archivo nuevo para una pieza que ya tiene su archivo vivo.
9. El hook de sesión puede haber escrito ya `drift:`. Este command vuelve a leer la fuente antes de editar un corte. La nota del hook no es un archivo nuevo.

## Plantilla

Un corte republicado usa la plantilla de [slice.es.md](slice.es.md). Una entrada, un archivo de rutas o un catálogo republicados usan la plantilla de [subject.es.md](subject.es.md). La entrada y el archivo de rutas se quedan en la misma carpeta `<subject>/`. El catálogo se queda en la raíz de la salida. Un índice republicado usa la plantilla de [index.es.md](index.es.md). Una nota de deriva no tiene archivo propio.

## Ejemplo

`slice-run.md` está `accepted` con `sources: package.json; read: 2026-10-30T22:30:00Z`. `package.json` ahora dice `vitest run`. El refresco edita `slice-run.md`, actualiza el hecho y `read:`, y lo deja `accepted`. El archivo del límite no se toca. Si las `notas` del límite citan `package.json` y ese archivo cambió, añade `drift:` y deja `estado`.

## Prerrequisitos

- **STATUS.md.** Una carpeta de salida. Si falta `STATUS.md`, créalo y sigue.

## Prompts

En un mensaje:

```text
/context-refresh
Republish a slice whose source changed. Leave a judgment as it is and name the drift.
```

O, en este orden:

```text
/context-index
```

## Terminado

- Una fuente sin cambios dejó su archivo en su sitio. Un hecho de corte que cambió se editó en ese mismo archivo. No se abrió un archivo nuevo para él. Un archivo numerado de esa pieza se borró y su fila salió.
- Un propósito, un límite o una recomendación que cambiaron no se reescribieron. `drift:` nombra la ruta, y la respuesta nombra el command que republica ese juicio.
- La nota del hook no se trató como un archivo nuevo. Sin `STATUS.md`, no se escribió archivo.
- Un conjunto de salida de la suite distinto de `index.md` se escribió en ese mismo archivo. El propósito no cambió. No se añadió una carpeta sin `ORIGIN.json`.
