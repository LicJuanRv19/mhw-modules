# mhw-modules

Módulos de sitio de **MHW**. La app los descarga desde aquí para arreglar o añadir sitios sin
publicar una versión nueva del APK.

- `index.json`: la última versión publicada de cada módulo (URL, tamaño, SHA-256 y firma).
- `dist/*.mhm`: los módulos. Cada uno es un zip con `manifest.json`, `classes.dex` e `icon.png`.
- `icons/`: el favicon de cada sitio, para el gestor de módulos.

## Apps de DevBreak (Inicio de Android)

`apps.json` es la lista de «Más apps de DevBreak». Para agregar, editar, ordenar o quitar una app
basta con cambiar ese archivo y subirlo; la app lo consulta al abrir Inicio, como mucho una vez por
hora, o al deslizar hacia abajo para actualizar.

- `name` y `tagline`: el nombre y el texto corto de la tarjeta.
- `image` y `url`: el logo y la página que se abre. Solo `https`.
- Si cambia un logo sin cambiar su dirección, añade `?v=2` al final de `image`.
- Con `"apps": []` el módulo desaparece de Inicio.

## Seguridad

Cada `.mhm` está firmado con ECDSA P-256 (SHA-256). La app trae la clave pública y **rechaza**
cualquier módulo cuyo tamaño, SHA-256 o firma no coincida con el índice. La clave privada no
está en este repositorio ni en el de la app.

## Publicar una versión

Desde el proyecto de la app (MHW)  `version` y `versionCode` en
`modules/<id>/src/main/module/manifest.json`:

```
./gradlew publishModules
```

