# Teji.health — canal de actualizaciones

Este repositorio es el canal de actualizaciones de **Teji.health**, el hub
instalador de las apps de Teji para cuidarse (FORJA, Dietas y, cuando
salga su v0.1, fent foc).

- `manifest.json` lista la última versión de Teji.health y de cada app,
  con su huella sha256 y tamaño. La app lo comprueba al abrir y avisa en
  la campanita si hay algo nuevo. fent foc figura en `pending` hasta que
  se publique su v0.1; al pasar a `apps`, su ficha deja de ser
  «Próximamente» sin actualizar el hub.
- La v0.1.0 del hub lleva FORJA v0.2.2 y Dietas v0.1.7 embebidas, así
  que se instalan sin red. Las APK de actualizaciones futuras se
  publicarán como `.apk.b64` en `apk/` (Teji.health las decodifica y
  verifica el sha256 antes de ofrecer instalarlas) o como assets de
  una release, según el tamaño.

Para publicar una versión nueva: subir la APK nueva y actualizar su
entrada en `manifest.json` (versionName, versionCode, sha256 y size).
