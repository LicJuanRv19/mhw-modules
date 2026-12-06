# mhw-modules

Módulos de sitio de **MHW**. La app los descarga desde aquí para arreglar o añadir sitios sin
publicar una versión nueva del APK.

- `index.json`: la última versión publicada de cada módulo (URL, tamaño, SHA-256 y firma).
- `dist/*.mhm`: los módulos. Cada uno es un zip con `manifest.json`, `classes.dex` e `icon.png`.
- `icons/`: el favicon de cada sitio, para el gestor de módulos.

## Seguridad

Cada `.mhm` está firmado con ECDSA P-256 (SHA-256). La app trae la clave pública y **rechaza**
cualquier módulo cuyo tamaño, SHA-256 o firma no coincida con el índice. La clave privada no
está en este repositorio ni en el de la app.

## Publicar una versión

Desde el proyecto de la app (MHW), tras subir `version` y `versionCode` en
`modules/<id>/src/main/module/manifest.json`:

```
./gradlew publishModules
```

Después, commit y push de este repositorio.
