# uniSave — releases públicas

Repositorio **solo de distribución** de [uniSave](https://github.com/davidadrianrg/unisave): el código fuente (hub, motor y app) es privado y vive en otro repositorio.

Aquí se publican las releases con los binarios para clientes:

- **Android**: `unisave-<version>-release.apk` (firmado, mismo certificado entre versiones)
- **Hub / motor (CLI)**: `unisave-<version>-<os>-<arch>` para Linux, macOS y Windows
- `SHA256SUMS` con el hash de cada fichero

## Actualizaciones

La app Android consulta las releases de este repositorio para ofrecer actualizaciones dentro de la propia app (Ajustes → Actualizaciones).

## Instalación rápida (hub / motor)

```bash
# Linux amd64 (sustituye por tu versión y plataforma)
curl -LO https://github.com/davidadrianrg/unisave-releases/releases/download/<tag>/unisave-<version>-linux-amd64
chmod +x unisave-<version>-linux-amd64
./unisave-<version>-linux-amd64 version
```

Las releases son **pre-releases** mientras el proyecto está en desarrollo (`v0.4.x-pre.N`).
