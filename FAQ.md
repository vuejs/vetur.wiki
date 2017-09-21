## Vetur Crash

Known solution:

1. manually install npm dependency in vetur directory.

https://github.com/vuejs/vetur/issues/352#issuecomment-318168811

2. add a jsonfig.json and list `include` file

https://github.com/vuejs/vetur/issues/343

3. other 

You can open output panel by Ctrl-Shift-P, toggle output and choose Vue Language Server in the output dropdown. 
Please do include the error log when reporting issues.

## Vetur doesn't recognize components imported via absolute path.

Please see https://github.com/vuejs/vetur/issues/423

You need to setup path mapping in jsonfig.json / tsconfig.json.

Also, Vetur requires `.vue` extension when you import an SFC.


## .vue file cannot be imported in TS file.

You need to add `declare module '*.vue';` in typing.d.ts.