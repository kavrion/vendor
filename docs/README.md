# vendor — documentación

Portal de documentación de las dependencias externas vendorizadas del
workspace de Kavrion/X Linux. El [README raíz](../README.md) resume el
contenido; estas páginas cubren estructura, actualización y licencias.

Estado de referencia (2026-12-13): `uefi 0.42.0` y 13 dependencias más, 14
crates, sin modificaciones. El workspace los consume desde `vendor/` y su
`Cargo.lock` fija las versiones.

## Necesitas / empieza por

| Necesitas | Empieza por | Después |
|---|---|---|
| Entender qué hay y por qué | [`../README.md`](../README.md) | [`estructura.md`](estructura.md) |
| Ver cómo se relaciona con el workspace | [`estructura.md`](estructura.md) | [`../README.md`](../README.md) |
| Actualizar `uefi` o sus dependencias | [`actualizacion.md`](actualizacion.md) | [`procedencia-y-licencias.md`](procedencia-y-licencias.md) |
| Revisar licencias o procedencia | [`procedencia-y-licencias.md`](procedencia-y-licencias.md) | [`../README.md`](../README.md) |

## Inventario

| Documento | Contenido | Cuándo usarlo |
|---|---|---|
| [`../README.md`](../README.md) | Propósito, contenido, versiones, enlaces upstream y reglas. | Primera lectura. |
| [`estructura.md`](estructura.md) | Árbol, responsabilidad de cada ruta, qué se versiona y relación con el workspace. | Antes de añadir o mover algo. |
| [`actualizacion.md`](actualizacion.md) | Disparadores, pasos, validación, coordinación con `Cargo.lock` y qué no tocar. | Al actualizar dependencias. |
| [`procedencia-y-licencias.md`](procedencia-y-licencias.md) | Origen en crates.io, checksums, licencias y redistribución. | Antes de distribuir o auditar. |

## Reglas rápidas

- No hay cadencia fija de actualización: solo cuando cambie `uefi`, su cierre
  de dependencias, haya un aviso de seguridad o se necesite una corrección.
- El `Cargo.lock` del workspace y este repositorio se actualizan juntos.
- Los crates no se editan a mano ni se relicencian.
- El kernel y sus librerías no añaden dependencias externas; solo el stub UEFI
  usa `uefi`.

Volver al [README del repositorio](../README.md).
