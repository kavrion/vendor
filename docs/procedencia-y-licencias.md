# Procedencia y licencias

## Origen

Los 14 crates proceden de **crates.io** en las versiones fijadas por el
`Cargo.lock` del workspace. No son código de Kavrion y no han sido modificados.

Cada carpeta incluye:

- `Cargo.toml` y fuentes publicadas.
- Archivos de licencia del proyecto original.
- `.cargo-checksum.json`, que permite a Cargo verificar que el contenido
  coincide con el paquete publicado.

La tabla de versiones, niveles y enlaces upstream está en el
[`README.md`](../README.md).

## Licencias

| Licencia | Crates | Obligación principal |
|---|---|---|
| MIT | `ptr_meta`, `ptr_meta_derive` | Conservar copyright y permiso. |
| MIT OR Apache-2.0 | `uefi`, `uefi-macros`, `uefi-raw`, `bitflags`, `bit_field`, `log`, `proc-macro2`, `quote`, `syn`, `uguid` | Conservar avisos; Apache-2.0 añade concesión de patentes. |
| MPL-2.0 | `ucs2` | Copyleft a nivel de archivo; se distribuye sin modificaciones. |
| (MIT OR Apache-2.0) AND Unicode-3.0 | `unicode-ident` | Cumplir ambas licencias. |

No se relicencia el código de terceros. La doble licencia GPL-3.0-or-later /
comercial de Kavrion se aplica al kernel y a sus repos, no a estos crates. La
documentación propia de este repositorio (README y `docs/`) describe el uso y
la procedencia.

## Redistribución

- Mantener las licencias y atribuciones de cada crate.
- Mantener los checksums.
- Incluir este repositorio o la carpeta `vendor/` completa cuando se
  redistribuya el código fuente del workspace.
- `cargo xtask dist` ya incluye `vendor/` en el tarball de fuentes.

## Auditoría y seguridad

Kavrion no audita el código de estos crates. Al actualizar, revisar las notas
del proyecto upstream y los avisos de seguridad que afecten a las versiones
fijadas.

Como los crates están sin modificar, cualquier cambio local se detecta por el
checksum de Cargo y debe considerarse un error. Si algún día hiciera falta un
parche, habría que documentarlo como tal y dejar de tratar ese crate como
vendor sin modificar.
