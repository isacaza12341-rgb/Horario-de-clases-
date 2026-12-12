# Horario de Clases 3V

App web de una sola página para consultar el horario semanal del grupo 3V, con materias, profesores, apuntes (texto, fotos, audios y archivos) y tareas por materia. Funciona en computadora y celular, sin servidor ni dependencias externas.

## Uso

Abre `index.html` en cualquier navegador moderno. Todos los datos se guardan en el propio navegador (IndexedDB).

Para publicarla en GitHub Pages, activa **Settings → Pages → Deploy from a branch → main / (root)**. La app quedará en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

## Configuración

Al inicio del script de `index.html` hay un bloque `CONFIG` con el grupo, el grado, el salón, el turno y la clave de migración. Justo debajo están los datos del horario (`DAYS`, `SUBJECTS`, `ROWS`, `CLASSES`). Para cambiar materias, horas o profesores, edita esos arreglos.

## Respaldo de datos

Los apuntes y tareas viven solo en el navegador donde se crearon. Usa **Exportar respaldo** para descargar un archivo JSON y **Importar respaldo** para combinarlo en otro equipo o después de borrar datos del navegador. La importación no borra nada: solo agrega los elementos que no existen.

## Límites

- Archivos de hasta 25 MB por adjunto.
- Los datos no se sincronizan entre dispositivos; para eso hay que usar un respaldo.

## Estructura

```
index.html   # toda la app (HTML, CSS y JavaScript)
README.md
```
