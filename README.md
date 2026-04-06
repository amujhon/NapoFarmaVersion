# NapoFarmaVersion

Repositorio oficial de distribución de versiones de **NapoFarma**, una aplicación de escritorio disponible para **Linux** y **Windows**.

---

## 📦 ¿Qué es NapoFarma?

NapoFarma es una aplicación de escritorio diseñada para la gestión farmacéutica. Este repositorio centraliza todas las versiones publicadas de la aplicación, organizadas por sistema operativo.

---

## 🗂️ Estructura del repositorio

```
NapoFarmaVersion/
├── releases/
│   ├── linux/        # Instaladores y binarios para Linux
│   └── windows/      # Instaladores y binarios para Windows
└── .github/
    └── workflows/
        └── release.yml  # Automatización de publicación de versiones
```

---

## ⬇️ Cómo descargar NapoFarma

### Opción 1 — GitHub Releases (recomendado)

1. Dirígete a la sección [**Releases**](../../releases) de este repositorio.
2. Selecciona la versión deseada.
3. Descarga el instalador correspondiente a tu sistema operativo:
   - **Linux**: archivo `.deb`, `.rpm` o `.AppImage`
   - **Windows**: archivo `.exe` o `.msi`

### Opción 2 — Carpeta `releases/`

Navega a la carpeta de tu plataforma:

| Plataforma | Carpeta |
|------------|---------|
| Linux      | [`releases/linux/`](releases/linux/) |
| Windows    | [`releases/windows/`](releases/windows/) |

---

## 🚀 Publicar una nueva versión

El flujo de publicación está automatizado con GitHub Actions. Para publicar una nueva versión:

1. Crea y empuja un tag con el formato `vX.Y.Z`:

   ```bash
   git tag v1.0.0
   git push origin v1.0.0
   ```

2. El workflow `.github/workflows/release.yml` se ejecutará automáticamente y creará el Release correspondiente en GitHub.

3. Adjunta los binarios compilados (Linux y Windows) al Release generado.

---

## 📋 Historial de versiones

| Versión | Fecha      | Plataformas   | Notas |
|---------|------------|---------------|-------|
| —       | —          | —             | Próximamente |

---

## 📄 Licencia

© NapoFarma. Todos los derechos reservados.
