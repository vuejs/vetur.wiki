## Vetur Crash

Known solution:

1. manually install npm dependency in vetur directory.

    https://github.com/vuejs/vetur/issues/352#issuecomment-318168811

2. add a `jsonfig.json` or `tsconfig.json` and list `include` file

    https://vuejs.github.io/vetur/setup.html

## Vetur can't recognize components imported via absolute path.

Please see https://github.com/vuejs/vetur/issues/423

You need to setup path mapping in `jsonfig.json` or `tsconfig.json`.

Also, Vetur requires `.vue` extension when you import a SFC.

## .vue file cannot be imported in TS file.

You need to add `declare module '*.vue';` in typing.d.ts.