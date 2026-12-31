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
| **Scroll sin freno** | El impulso de tu dedo no se frena: sigue hasta que toques la pantalla. Uno por app. |

Después de instalar, cierra jinsb del todo, ábrelo y toca **Inject**.

## Scroll sin freno

Funciona dentro de cada app, así que se activa en la pestaña **Apps** de jinsb: elige la app y toca **Inject**. Dura hasta que cierres esa app. En LiveContainer, abre primero la app que quieras usar y después toca **Inject**. No funciona en Configuración ni en otras apps de iOS.

## Antes de usarlos

- **BS Activador**: apaga Triggr Lite, porque usan los mismos botones.
- **AppData Panel**: apaga AppData de Jond_ie, porque usan el mismo gesto. "Borrar datos" no se puede deshacer.
- **Cyanide**: si también lo usas, aplica primero Cyanide y después jinsb. Para volver a usar Cyanide, cierra jinsb y haz respring.

## Créditos y licencia

GPL-3.0 (ver `LICENSE`). El código de cada tweak está completo dentro de `repo.json`.

- BS Activador se basa en Triggr Lite y AppData Panel en AppData, ambos de [Jond_ie](https://github.com/Jond-ie/jinsb-repo).
- El diseño del panel sigue el AppData de [mlgm66](https://github.com/mlgm66/jinsb), a partir del original de Fouad Raheb.
- Atajos en silencio usa la misma vía que [StopShortcutsNotifications](https://github.com/itsjafer/StopShortcutsNotifications), de itsjafer.
- La idea de BS Activador viene de Activator, de Ryan Petrich.
