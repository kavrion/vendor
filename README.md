# vendor — dependencias externas del workspace

Repositorio de las dependencias externas vendorizadas de Kavrion/X Linux:
`uefi 0.42.0` y su cierre de 13 crates (14 en total, unos 7 MB de fuentes).

No es código de Kavrion, no está modificado y no se relicencia: cada crate
conserva su licencia y su procedencia. Es la única excepción a la regla de no
usar crates externos en el kernel.

## Relación con el workspace

- Se clona en `vendor/` con `scripts/sync-repos.sh`; la raíz del workspace
  ignora `/vendor/` y no lo versiona.
- `.cargo/config.toml` sustituye crates.io por `vendor/`, de modo que el
  workspace compila sin red una vez clonado este repo.
- El `Cargo.lock` del workspace fija las versiones; este repo debe coincidir
  exactamente con ese lock.
- Solo se usa al compilar el stub UEFI (`kernel` con la feature `uefi`). El
  kernel bare-metal y sus librerías siguen sin dependencias externas.
- `cargo xtask dist` incluye `vendor/` en el tarball de fuentes.

## Contenido

Nivel = distancia mínima hasta `uefi` en el grafo de dependencias. Las
versiones son las fijadas por el `Cargo.lock` actual.

| Nivel | Crate | Versión | Licencia | Origen |
|---:|---|---|---|---|
| 0 | [`uefi`](https://github.com/rust-osdev/uefi-rs) | 0.42.0 | MIT OR Apache-2.0 | rust-osdev/uefi-rs |
| 1 | [`bitflags`](https://github.com/bitflags/bitflags) | 2.13.2 | MIT OR Apache-2.0 | bitflags/bitflags |
| 1 | [`log`](https://github.com/rust-lang/log) | 0.4.35 | MIT OR Apache-2.0 | rust-lang/log |
| 1 | [`ptr_meta`](https://github.com/rkyv/ptr_meta) | 0.3.2 | MIT | rkyv/ptr_meta |
| 1 | [`ucs2`](https://github.com/rust-osdev/ucs2-rs) | 0.3.3 | MPL-2.0 | rust-osdev/ucs2-rs |
| 1 | [`uefi-macros`](https://github.com/rust-osdev/uefi-rs) | 0.20.0 | MIT OR Apache-2.0 | rust-osdev/uefi-rs |
| 1 | [`uefi-raw`](https://github.com/rust-osdev/uefi-rs) | 0.18.0 | MIT OR Apache-2.0 | rust-osdev/uefi-rs |
| 1 | [`uguid`](https://github.com/google/gpt-disk-rs) | 2.2.1 | MIT OR Apache-2.0 | google/gpt-disk-rs |
| 2 | [`bit_field`](https://github.com/phil-opp/rust-bit-field) | 0.10.4 | MIT OR Apache-2.0 | phil-opp/rust-bit-field |
| 2 | [`proc-macro2`](https://github.com/dtolnay/proc-macro2) | 1.0.107 | MIT OR Apache-2.0 | dtolnay/proc-macro2 |
| 2 | [`ptr_meta_derive`](https://github.com/rkyv/ptr_meta) | 0.3.2 | MIT | rkyv/ptr_meta |
| 2 | [`quote`](https://github.com/dtolnay/quote) | 1.0.47 | MIT OR Apache-2.0 | dtolnay/quote |
| 2 | [`syn`](https://github.com/dtolnay/syn) | 3.0.10 | MIT OR Apache-2.0 | dtolnay/syn |
| 3 | [`unicode-ident`](https://github.com/dtolnay/unicode-ident) | 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | dtolnay/unicode-ident |

## Documentación

| Documento | Contenido |
|---|---|
| [`docs/README.md`](docs/README.md) | Portal, reglas rápidas e inventario. |
| [`docs/estructura.md`](docs/estructura.md) | Árbol, responsabilidades, versionado y relación con el workspace. |
| [`docs/actualizacion.md`](docs/actualizacion.md) | Cuándo y cómo actualizar; qué tocar y qué no. |
| [`docs/procedencia-y-licencias.md`](docs/procedencia-y-licencias.md) | Origen, checksums, licencias y obligaciones de redistribución. |

## Reglas

- No editar los crates vendorizados a mano.
- Actualizar el `Cargo.lock` del workspace y este repo de forma coordinada.
- No añadir dependencias externas al kernel ni a sus librerías; la excepción es
  el stub UEFI.
- Mantener los archivos de licencia y los checksums de cada crate.

## Licencias

Cada crate conserva su licencia original (MIT, Apache-2.0, MPL-2.0 o
Unicode-3.0) y sus archivos de atribución. Este repositorio no relicencia ese
código. El detalle está en
[`docs/procedencia-y-licencias.md`](docs/procedencia-y-licencias.md).
