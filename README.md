# Destiny-Assets

Paquetes de datos que descarga el Destiny Launcher al pulsar Iniciar (por ahora, el mapa ya horneado de cada mundo).

- `channels/<id>.json`: el canal de cada paquete, con su versión y sus lotes (nombre, tamaño, sha256 y dirección).
- Releases `<id>-<versión>`: los lotes (`lote-<U>-<V>.zip`) de cada versión.

Se publica con `tools/publicar-mapa.ps1` del repositorio del mod.
