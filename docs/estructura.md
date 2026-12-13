# Estructura

Este repositorio contiene únicamente dependencias externas vendorizadas. No
tiene código propio de Kavrion ni un workspace Cargo: cada carpeta es un crate
completo tal como lo distribuye crates.io.

## Árbol

```text
vendor/
├── README.md
├── .gitignore
├── docs/
│   ├── README.md
│   ├── estructura.md
│   ├── actualizacion.md
│   └── procedencia-y-licencias.md
├── uefi/
├── uefi-macros/
├── uefi-raw/
├── bitflags/
├── bit_field/
├── log/
├── proc-macro2/
├── ptr_meta/
├── ptr_meta_derive/
├── quote/
├── syn/
├── ucs2/
├── uguid/
└── unicode-ident/
```

Cada carpeta incluye `Cargo.toml`, fuentes, archivos de licencia y
`.cargo-checksum.json`. Las versiones no se eligen aquí: vienen del
`Cargo.lock` del workspace.

## Responsabilidad de cada ruta

| Ruta | Responsabilidad | Se versiona |
|---|---|---|
| `README.md` y `docs/` | Documentación de propósito, estructura, actualización y licencias. | Sí |
| `.gitignore` | Excluir artefactos locales del repo de dependencias. | Sí |
| `<crate>/` | Fuente original del crate publicado y sus licencias. | Sí |
| `<crate>/target/` | Build local si alguien compila dentro del crate. | No |
| `*.log`, `*.img` | Trazas e imágenes locales. | No |

## Relación con el workspace

- El workspace clona este repositorio en `vendor/` mediante
  `scripts/sync-repos.sh`. La raíz del workspace ignora `/vendor/`: no forma
  parte del repo del workspace.
- `.cargo/config.toml` del workspace sustituye crates.io por `vendor/`.
- El `Cargo.lock` del workspace es la fuente de verdad de las versiones. Este
  repo debe contener exactamente esas versiones.
- Solo se usa al compilar el stub UEFI (`kernel`, feature `uefi`). El kernel
  bare-metal y sus librerías no dependen de estos crates.
- `cargo xtask dist` incluye `vendor/` en el tarball de fuentes.

## Qué se versiona

Se versionan las fuentes completas de los 14 crates, sus licencias y sus
checksums. También la documentación y las reglas de este repositorio.

No se versionan `target/`, logs, imágenes ni artefactos de build. No se edita
ningún archivo dentro de las carpetas de los crates.

## Añadir o quitar dependencias

La regla del proyecto permite una única dependencia externa: `uefi` para el
stub. No se añaden crates a `kernel`, `kernel-fs`, `kernel-net`, etc.

Si el stub necesita una dependencia nueva:

1. Justificarla y añadirla en `repos/kernel/Cargo.toml` (con la feature
   `uefi`).
2. Actualizar `Cargo.lock` y regenerar este repositorio.
3. Actualizar la tabla del README y las licencias.
4. Seguir [`actualizacion.md`](actualizacion.md).

## Límites

- No es un repositorio de código Kavrion ni se le aplica la licencia doble del
  kernel; cada crate conserva la suya.
- No se parchean crates a mano. Si hiciera falta un parche, dejaría de ser
  vendor sin modificar y requeriría un procedimiento y una revisión aparte.
- No se versionan binarios ni artefactos de compilación.
- No se usa `vendor/` para dependencias de herramientas o tests que no sean el
  stub UEFI.
