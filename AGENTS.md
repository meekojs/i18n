# @meekojs/i18n

Catálogos tipados, runtime y módulo de traducción de Meeko. Repositorio de un solo paquete, sin workspace; antes vivía en el [monorepo de Meeko](https://github.com/meekojs/meeko), que sigue teniendo su documentación pública y la web [i18n.meekojs.com](https://i18n.meekojs.com).

## Estructura

- `src/module.ts`: módulo de Meeko; genera los tipos de los catálogos y vigila sus archivos.
- `src/messages.ts`, `routing.ts`: mensajes y rutas por idioma, sin depender del navegador.
- `src/runtime.ts`, `use-i18n.ts`, `context.ts`, `plugin.ts`, `server.ts`: lo que se ejecuta en la aplicación.
- `src/app/components/`: componentes `.meeko`.
- `scripts/`: construcción de `dist/`. `meeko-package.mjs` es el único sitio que sabe dónde están los archivos del `@meekojs/meeko` instalado.
- `tests/`: pruebas `node:test`; `tests/types/` comprueba los tipos públicos.

## Comandos

Requiere Node.js 24+ y pnpm 12.14.0.

- `pnpm install`, `pnpm build`, `pnpm check`, `pnpm lint`, `pnpm format:check`.
- `pnpm test` construye y ejecuta `tests/*.test.mjs`.
- Las pruebas leen `dist/`: para una sola, `pnpm build` y después `node --test tests/<archivo>.test.mjs`.

## Reglas

- El servidor y el navegador deben resolver el mismo idioma y el mismo texto: un desajuste rompe la hidratación.
- `@meekojs/meeko/i18n` conserva la implementación anterior por compatibilidad. Las funciones nuevas van aquí, no en el núcleo.
- Las claves y los parámetros son parte de los tipos públicos: un cambio ahí se prueba también en `tests/types/`.
- TypeScript, identificadores en inglés y JSDoc público en español. Los imports relativos en `src/` no llevan `.js`. No edites `dist/`.
- `@meekojs/meeko` es peer y devDependency: si usas algo nuevo del núcleo, sube el mínimo del peer. `core-main.yml` prueba cada día contra su `main`.

## Git

Conventional Commits en español e imperativo. Cada tarea termina con su PR en verde hacia `main`; no crees etiquetas de publicación ni apruebes la publicación en npm sin autorización de Diego. Las incidencias viven en [meekojs/meeko](https://github.com/meekojs/meeko/issues).

`main` exige el check `test`, y sólo un administrador crea etiquetas `v*`. Una etiqueta ejecuta `publish.yml`, que pasa toda la CI sobre ese commit antes de pedir la aprobación. Para ensayarlo sin publicar: `gh workflow run publish.yml --ref <rama>`; si la versión de `package.json` ya está en npm, el último paso lo avisa y termina en verde.
