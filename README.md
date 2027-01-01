# BS Tweaks para jinsb

Tweaks para iOS 27 con [jinsb](https://github.com/34306/jinsb). En jinsb, abre **Sources** y agrega:

```
https://raw.githubusercontent.com/bernardojsm89/jinsb-tweaks/main
```

| Tweak | Qué hace |
|---|---|
| **BS Activador** | Asigna acciones a los botones, a gestos en el inicio, a la barra de estado y a eventos. |
| **AppData Panel** | Desliza hacia arriba sobre un ícono: cachés, datos, carpetas y ajustes de esa app. |
| **Atajos en silencio** | Quita el aviso "Ejecutando…" de las automatizaciones de Atajos. |
| **Scroll automático** | En todo el sistema, también Configuración: un botón sobre la app hace que baje sola y se detenga al final; en apps sin fin, como Facebook, sigue. Experimental. |
| **Cerrar todo** | En la multitarea, arrastra una tarjeta hacia abajo y se cierran todas las apps. |
| **Captura silenciosa** | Silencia el sonido de la captura de pantalla, incluso fuera del modo silencio. |
| **BSQuickCC** | Cierra el Centro de Control al elegir una red Wi-Fi o un Bluetooth, y con un toque largo. |
| **BS Sin Aviso de Pegar** | Quita el aviso "Permitir pegar" cuando la pantalla de inicio lee el portapapeles. |

Después de instalar **o actualizar**, toca **Respring** en jinsb, ábrelo otra vez y toca **Inject**, en ese orden. Sin eso sigue corriendo la versión anterior. Si solo cierras jinsb y vuelves a inyectar sin respring, varios tweaks que usan el mismo botón pueden dejar de responder.

## Antes de usarlos

- **BS Activador**: apaga Triggr Lite y RealActionButton, porque usan los mismos botones.
- **AppData Panel**: apaga AppData de Jond_ie, porque usan el mismo gesto. "Borrar datos" no se puede deshacer.
- **Cyanide**: si también lo usas, aplica primero Cyanide y después jinsb. Para volver a usar Cyanide, cierra jinsb y haz respring.

## Créditos y licencia

GPL-3.0 (ver `LICENSE`). El código de cada tweak está completo dentro de `repo.json`.

- BS Activador se basa en Triggr Lite y AppData Panel en AppData, ambos de [Jond_ie](https://github.com/Jond-ie/jinsb-repo).
- El diseño del panel sigue el AppData de [mlgm66](https://github.com/mlgm66/jinsb), a partir del original de Fouad Raheb.
- Atajos en silencio usa la misma vía que [StopShortcutsNotifications](https://github.com/itsjafer/StopShortcutsNotifications), de itsjafer.
- La idea de Cerrar todo viene de KillControl, de Ginsu; el código es nuevo.
- La idea de BS Activador viene de Activator, de Ryan Petrich.
