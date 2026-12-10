# Drills

Juegos para practicar y reforzar inglés. Cada parte tiene su carpeta con el material de estudio y su juego:

| Parte | Material | Contenido |
| :---- | :---- | :---- |
| [Part 2](part-2/index.html) | `part-2/Part-2.md` | Unit 9: technology y reported speech. Unit 1: who am I?, belonging, describing change y perfect aspect. |
| [Part 3](part-3/index.html) | `part-3/Part-3.md` | Unit 2: behaviour, reactions, narrative tenses, uses of would, crime and justice. Unit 5: compound adjectives, heart and head, uses of if, language of war, qualities, feelings y relationships. |

En línea: https://jrodrigopuca.github.io/drills/ abre la parte vigente, hoy Part 3. Las partes anteriores se mantienen en el repo, sin enlace desde el sitio.

## Modos

- **Aprender**: flashcards por tema.
- **Practicar**: sesiones de 10 preguntas (multiple choice, escribir, elegir entre pares, matching) con explicación.
- **Desafío**: key word transformations al estilo Cambridge (palabra clave, hueco en el medio, entre 2 y 5 palabras).
- **Repasar errores**: lo que fallaste queda guardado hasta que lo acertás.

El progreso (XP, racha y errores) se guarda en el navegador, por separado para cada parte.

## Correr en local

```
npm start        # http://localhost:4173
npm run open     # abre la parte vigente directo (macOS)
```

Sin dependencias: un `index.html` por parte, un `index.html` en la raíz que redirige a la parte vigente y un servidor estático mínimo en `serve.js`. Para abrir otra parte en local, entrá a su ruta, por ejemplo http://localhost:4173/part-2/index.html.

## Deploy

GitHub Pages sirve la rama `main` desde la raíz como project site. Hacer push a `main` publica.

## Contenido

El contenido de cada parte vive en el array `TOPICS` dentro de su `index.html`. Para agregar vocabulario o gramática, agregá ítems ahí o un tema nuevo con `items`, `cards` y `gens`.

Para sumar una parte nueva: copiá la carpeta de una parte existente, reemplazá `TOPICS` y `UNITS`, cambiá la constante `KEY` (así el progreso no se mezcla) y apuntá el `index.html` de la raíz a la carpeta nueva.
