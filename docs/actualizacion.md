# Actualización

No hay una cadencia fija. Este repositorio cambia solo cuando cambia la
dependencia externa del stub UEFI o su cierre de dependencias. En la práctica
se espera que sea poco frecuente.

## Cuándo actualizar

- Cambio de versión de `uefi` en `repos/kernel/Cargo.toml`.
- Cambio en `Cargo.lock` que afecte a `uefi` o a cualquiera de sus 13
  dependencias.
- Aviso de seguridad o de licencia en alguno de los crates.
- Necesidad de una corrección o funcionalidad nueva del stub UEFI.
- Cambio de toolchain/MSRV que obligue a una versión más reciente.

No se actualiza por rutina, por inactividad ni para “estar al día”. La versión
actual está fijada a propósito.

## Invariantes

1. `Cargo.lock` del workspace y las carpetas de `vendor/` contienen las mismas
   versiones.
2. Los crates no se modifican a mano; si aparece un diff en su interior, la
   actualización está mal hecha.
3. Los archivos de licencia y `.cargo-checksum.json` se conservan.
4. El cambio se hace de forma coordinada en el repo del workspace y en este
   repo.

## Pasos

Desde el workspace del kernel:

1. Cambiar la versión fijada en `repos/kernel/Cargo.toml`
   (`uefi = "=X.Y.Z"`) si cambia `uefi`.
2. Actualizar el lock:

   ```bash
   cargo update -p uefi --precise X.Y.Z
   ```

   Si el cambio afecta solo a dependencias transitivas, basta con el
   `cargo update` que corresponda.

3. Regenerar el contenido vendorizado a partir del lock:

   ```bash
   cargo vendor --locked vendor
   ```

   Revisar el diff: deben aparecer solo las versiones afectadas y sus
   checksums. Cargo puede reescribir la carpeta; no editar nada a mano.

4. Actualizar la tabla del `README.md` y, si cambian, las licencias y
   [`procedencia-y-licencias.md`](procedencia-y-licencias.md).

5. Verificar en el workspace:

   ```bash
   source scripts/env.sh
   cargo test --workspace
   cargo clippy -p kernel --target x86_64-unknown-uefi --features uefi \
     --bin kernel-uefi -- -D warnings
   cargo xtask image
   bash repos/kernel-tests/qemu/boot-smoke.sh esp
   ```

6. Commit en este repo (`dev`, PR a `main` y nivelación) y commit coordinado
   en el workspace con `Cargo.toml`/`Cargo.lock`.
7. En otros checkouts, `./scripts/sync-repos.sh` actualiza `vendor/` a `dev`.

## Qué se modifica

- `repos/kernel/Cargo.toml` y `Cargo.lock` del workspace, solo si cambia la
  versión o el cierre de dependencias.
- Las carpetas afectadas de este repositorio, regeneradas por `cargo vendor`.
- `README.md` y `docs/` si cambian versiones, licencias o procedencia.
- No se tocan los crates a mano ni se borran sus licencias/checksums.

## Qué no hacer

- Actualizar `vendor/` sin actualizar `Cargo.lock`, o al contrario.
- Regenerar solo una parte del cierre de dependencias.
- Borrar `.cargo-checksum.json` o los archivos de licencia.
- Añadir crates externos al kernel o a sus librerías.
- Actualizar por moda o sin una razón concreta.

## Frecuencia esperada

Solo cuando `uefi` o su cierre cambie. Si no hay cambios en el lock ni avisos
de seguridad, este repositorio puede quedarse igual durante meses.
