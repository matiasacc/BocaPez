# BocaPez — reglas del repo

- `web/bocapez.html` es la **fuente única**: toda la lógica va ahí. La APK lo carga tal cual (assets.srcDirs = ../../web). No duplicar el HTML dentro de `android/`.
- El HTML tiene que seguir funcionando solo en un navegador. Lo específico de Android pasa por `window.Android` (`AND`), con alternativa para navegador. Métodos del puente: `guardarArchivo`, `compartir`, `imprimir` (en `MainActivity.Puente`).
- Geometría entre `//GEO_START` y `//GEO_END` (unidades internas en mm). Cualquier cambio ahí se verifica contra los casos con solución cerrada (ver README, "Verificación").
- Versión: `const VERSION` en el HTML. Para publicar: subir VERSION y push a main; el workflow crea el tag y la release si esa versión no existe. (Desde el entorno de Claude no se pueden pushear tags.)
- No cambiar `android/keystore/bocapez.jks`: con otra llave las actualizaciones no se instalan encima.
- No se puede compilar la APK en el entorno de Claude: verificar por GitHub Actions.
- Estilo: sobrio, ingenieril. Interfaz y mensajes en español.
