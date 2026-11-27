# Changelog

## 2026-11-27

### Añadido
- **Optimización de videos y modo ahorro en `Fondos`:**
  - Nuevo subcomando CLI `bigdatadesk optimize-videos [fps] [res]` (`24|30|60|original`, `720|1080|1440|original`): recodifica con `ffmpeg` (`libx264 -preset slow -tune fastdecode -bf 0 -crf 23`, sin audio) hacia `~/Vídeos/Fondos/Optimizadas/` (y `Vertical/`) para minimizar el consumo de CPU/GPU/RAM al reproducirse, manteniendo los archivos originales intactos y omitiendo videos ya optimizados con el mismo perfil.
  - Nuevo subcomando CLI `bigdatadesk use-optimized <on|off>` para alternar entre originales y copias optimizadas conservando el fondo actual.
  - Nuevo subcomando CLI `bigdatadesk pause-on-windows <on|off>`: aplica `PauseMode=2` (*WindowVisible*) al instante en *Smart Video Wallpaper* para pausar el video cuando haya ventanas visibles y ahorrar CPU/GPU/batería.
  - Nueva sección **«Optimización y ahorro»** en la pestaña **Fondos** de `bigdatadesk-popup` con selectores de resolución/FPS, botón **«Optimizar videos»**, checkbox **«Usar optimizadas»**, checkbox **«Pausar video cuando haya ventanas visibles»** y acceso directo a la carpeta `Optimizadas/`.
- **Mejora visual en `bigdatadesk-popup`:**
  - `EqualTabBar`: las 4 pestañas ahora se reparten el ancho completo de la ventana de forma uniforme y sin flechas de desplazamiento.
- **Corrección en actualización desde la interfaz (`bigdatadesk update`):**
  - `install.sh` ya no mata `bigdatadesk-popup` cuando la actualización se lanza desde el propio panel (`BIGDATADESK_KEEP_POPUP=1`), evitando que el proceso se aborte a mitad de camino; además el popup muestra el progreso en vivo.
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
