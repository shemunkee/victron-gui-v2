# About this fork

This code is based on Victron Energy code.

This is a personal fork of [victronenergy/gui-v2](https://github.com/victronenergy/gui-v2), the touchscreen interface of Victron's Venus OS. It's the screen software that runs on a Cerbo GX with a GX Touch display, on an Ekrano GX, and in the browser as Remote Console. It shows and controls a Victron power system: batteries, solar chargers, inverter/chargers, generators and tanks.

I use it to explore and change the interface for my RV's Victron system. It's used only with Victron-based systems, as the license (LICENSE.txt) requires.

## Branches

* `main`: Victron's code, unchanged. Updated from `upstream` (victronenergy/gui-v2).
* `desktop-vrm`: my changes.

## My changes (`desktop-vrm`)

* **The desktop build can connect through VRM.** Victron only builds the VRM WebSocket connection into the browser (WebAssembly) version. This turns it on for the Mac, Windows and Linux desktop build too (`cmake/VeUtil.cmake`, `src/backendconnection.cpp`), so the app can show a live system from anywhere with a VRM access token:

  ```
  venus-gui-v2 --id <VRM portal ID> --user <VRM email> --token "Token <access token>"
  ```

  Never commit a token, portal ID or password. Keep them in a config file outside the repo.

## Building

See the [gui-v2 build wiki](https://github.com/victronenergy/gui-v2/wiki/How-to-build-venus-gui-v2). It needs Qt 6.8.3 with the QtMqtt module (built from source, because the Qt installer doesn't ship it). To run with simulated data and no Victron system, use `venus-gui-v2 --mock`.
