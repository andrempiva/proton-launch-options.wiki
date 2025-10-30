# Launch Options

## Gamemode

> allows games to request a set of optimisations be temporarily applied to the host OS and/or a game process

- `gamemoderun %command%`

## Mangohud

> overlay for monitoring system performance while inside applications and to record metrics for [benchmarking](https://wiki.archlinux.org/title/Benchmarking)

- `mangohud gamemoderun %command%`

Keybinds:

- `RShift+F12` – Toggle overlay
- `RShift+F11` – Change overlay position
- `RShift+F10` – Toggle preset
- `LShift+F2` – Toggle logging
- `LShift+F4` – Reload config

Obs.: `RShift+F11` usually coincides with Steam Overlay's toggle keybind.



## DXVK HUD

I have used this a long time ago but I don't even know if it still works. Nowadays I use mangohud instead.

- `DXVK_HUD=1 %command%`
- `DXVK_HUD=full %command%`

Aditional info at https://github.com/NVIDIAGameWorks/dxvk-remix/blob/main/dxvk_supplemental_readme.md

> Additionally, `DXVK_HUD=1` has the same effect as `DXVK_HUD=devinfo,fps`, and `DXVK_HUD=full` enables all available HUD elements.
>
> The `DXVK_FRAME_RATE` environment variable can be used to limit the frame rate. A value of `0` uncaps the frame rate, while any positive value will limit rendering to the given number of frames per second. Alternatively, the configuration file can be used.

## Games

### Hollow Knight: Silksong

- `STEAM_COMPAT_RUNTIME_SDL2=1 MANGOHUD_CONFIG=vsync=2,fps_limit=240 mangohud gamemoderun %command% --force-vulkan`

### Shapez 2

- `SDL_VIDEODRIVER=wayland gamescope -w 1920 -h 1080 -r 60 --mangoapp -f -- gamemoderun %command%`

### Misc

- `VKD3D_FEATURE_LEVEL=12_1 PULSE_LATENCY_MSEC=60 DXVK_ASYNC=1 WINE_FULLSCREEN_FSR=1 ENABLE_VKBASALT=1 gamemoderun %command%`
