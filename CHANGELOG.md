# Changelog

## 2026-11-27

### Añadido
- **Sincronización opcional de barras de KDE (`sync-panel`):**
  - Lanzador en el menú de aplicaciones (`~/.local/share/applications/bigdatadesk.desktop`) para abrir `bigdatadesk-popup` y reactivar `bigdatadesk-tray` si estaba cerrado.
  - Nuevo subcomando CLI `bigdatadesk sync-panel <on|off>` (desactivado por defecto para no ser intrusivo) y `bigdatadesk panel-opacity <25..100>` para controlar la opacidad de la barra por separado.
  - Nuevo subcomando CLI `bigdatadesk install-panel-colorizer`: instala **Panel Colorizer** en `~/.local` (Fedora `dnf` / Arch `pacman`) y configura únicamente transparencia + difuminado en las barras existentes sin modificar su distribución, tamaño ni widgets.
  - Nuevo slider **"Opacidad barra"** (`25%–100%`), checkbox **"Sincronizar opacidad con ventanas"**, icono informativo (`ⓘ`) y botón **"Instalar y configurar"** / **"Aplicar a barras"** en la pestaña **Cristal** de `bigdatadesk-popup`.
  - En paneles nativos de KDE cambia entre modo `translucent` (Modo Cristal) y `opaque` (Modo Lectura).
  - Si el usuario tiene instalado **Panel Colorizer** (`luisbocanegra.panel.colorizer`), sincroniza directamente la opacidad (`alpha` proporcional al slider) y el difuminado (`blurBehind`) de sus barras sin alterar radios, padding ni widgets.

### Cambios anteriores destacados
- **2026-11-27 (`8912db7`):** Guardia de contraste WCAG, pestaña de actualización en 1 clic y optimizaciones de rendimiento.
- **2026-11-27 (`a6feb32`):** Tema dinámico adaptativo, panel de control en 3 pestañas y menú ligero en la bandeja del sistema.
- **2026-11-26 (`2e303b7`):** Corrección de pausa en el primer frame al cambiar videos individuales en *Smart Video Wallpaper*.
