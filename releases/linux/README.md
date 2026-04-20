# NapoFarma — Versiones para Linux

Esta carpeta contiene los instaladores y binarios de NapoFarma compilados para **Linux**.

## Formatos de distribución soportados

| Formato       | Descripción                                      |
|---------------|--------------------------------------------------|
| `.deb`        | Paquete para distribuciones basadas en Debian/Ubuntu |
| `.rpm`        | Paquete para distribuciones basadas en Red Hat/Fedora |
| `.AppImage`   | Binario portable, funciona en la mayoría de distribuciones Linux |

## Convención de nombres de archivo

```
NapoFarma_vX.Y.Z_linux.<formato>
```

**Ejemplo:**
```
NapoFarma_v1.0.0_linux.deb
NapoFarma_v1.0.0_linux.AppImage
```

## Instalación

### .deb (Ubuntu / Debian)
```bash
sudo dpkg -i NapoFarma_v1.0.0_linux.deb
```

### .rpm (Fedora / Red Hat)
```bash
sudo rpm -i NapoFarma_v1.0.0_linux.rpm
```

### .AppImage (universal)
```bash
chmod +x NapoFarma_v1.0.0_linux.AppImage
./NapoFarma_v1.0.0_linux.AppImage
```

---

> Para la versión más reciente, visita la sección [Releases](../../../releases) del repositorio.
