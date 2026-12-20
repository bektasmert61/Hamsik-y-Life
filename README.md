# HAMSİKÖY LIFE

A playable browser-based 3D open-world game foundation designed for Android touchscreens.

## Run
Open `index.html` in a modern browser with internet access. Three.js is loaded from jsDelivr, so the first launch needs a connection. Landscape mode is recommended.

For local testing, serve this folder with any static HTTP server (for example `python -m http.server 8000`) and open `http://localhost:8000`.

## Controls
- Left virtual joystick: walk / steer
- Drag on the right side of the world: camera
- Gas / brake / left / right: vehicle driving
- E or ARACA BİN: enter/exit nearby vehicle
- ETKİLEŞİM: talk to nearby villager or visit the rice-pudding shop
- ZIPLA, HARİTA, HAVA, KAYDET

## Current build scope
This is a playable 3D prototype/foundation with a procedurally generated Hamsiköy-inspired environment, third-person movement, drivable vehicles, NPCs, village interactions, weather presets, day/night cycle, minimap and local save. It is not a surveyed 1:1 reconstruction of Hamsiköy, and it is not yet a production-scale GTA-sized game. Traffic AI, detailed interiors, quests, audio, collision/navigation, multiplayer, asset streaming and device-specific profiling remain future development work.

## Android packaging
The included source is web-based. To ship an APK, wrap the game in a Capacitor Android project, then build with Android Studio / Android SDK. A signed APK has not been generated or tested in this environment.
