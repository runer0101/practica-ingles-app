# Práctica de inglés

Aplicación web interactiva para practicar inglés: tiempos verbales, comparativos y superlativos, tabla de verbos y preguntas de práctica con su respuesta explicada.

**Demo en vivo:** [runer0101.github.io/practica-ingles-app](https://runer0101.github.io/practica-ingles-app/)

## Qué incluye

- **Simple Past** — ejercicios y explicación.
- **Present Perfect** — ejercicios y explicación.
- **Comparatives & Superlatives** — ejercicios y explicación.
- **Verbos** — tabla de verbos con sus conjugaciones.
- Práctica de preguntas y respuestas con los datos separados de la interfaz.

## Stack

- **Vue 3** con `<script setup>`
- **Vue Router** para las rutas de cada tema
- **Vite** como servidor de desarrollo y empaquetador
- **gh-pages** para publicar en GitHub Pages

## Cómo ejecutarlo

Requisitos: Node.js 18 o superior y npm.

```bash
git clone https://github.com/runer0101/practica-ingles-app.git
cd practica-ingles-app
npm install
npm run dev
```

La aplicación queda en `http://localhost:5173`.

## Compilar y publicar

```bash
npm run build     # genera dist/
npm run preview   # sirve la compilación localmente
```

El despliegue en GitHub Pages lo hace el workflow `.github/workflows/deploy.yml`: en cada push
a `main` instala dependencias, ejecuta `npm run build` y publica `dist/` en
`https://runer0101.github.io/practica-ingles-app/`.

## Estructura

```text
index.html
package.json
vite.config.js
public/
src/
  main.js
  App.vue
  router/index.js        # rutas de cada tema
  views/                 # Home, Simple Past, Present Perfect, Comparatives, Verbs
  components/            # cabecera, navegación, tarjetas, ejercicios
  data/                  # datos de ejercicios, preguntas y verbos
  assets/
```

## Licencia

MIT © Cesar Camacho Duran. Ver [LICENSE](LICENSE).
