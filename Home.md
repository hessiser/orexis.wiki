> [!WARNING]
The risk of receiving an infraction for using this and similar software is considered extremely low given server-client validation is easier to verify compared to an open-world game. However, there have been no documented reports of infractions using such softwares. While the application is implemented as a DLL that is loaded into the game process, its function is limited to reading data and automating legitimate server–client requests. Server–client validation in this context is straightforward, and the tool does not generate abnormal server-side activity.\
That said, this software does not comply with the game’s Terms of Service. By using it on official servers, you acknowledge and accept any associated risks. We cannot guarantee immunity from enforcement action by the publisher.

# Installation Guide

## 1. Install the Loader

1. Navigate to the releases page and download the [DLL](https://github.com/hessiser/railway/releases).

2. Locate your game installation directory — this is the folder containing `StarRail.exe`.

3. Extract the downloaded files directly into the same directory where `StarRail.exe` is located.

---

## 2. Install the Plugin

1. Inside the same directory as `StarRail.exe`, create a new folder named `plugins`.

2. Navigate to the plugin releases page and download the [DLL](https://github.com/hessiser/orexis/releases).

3. Place the downloaded `.dll` file inside the `plugins` folder you created.

Your directory structure should look similar to:

```
StarRail.exe
<other game files>
umpdc.dll
plugins/
    orexis.dll
```

---

## 3. Launch the Game

Start the game normally. Next, install the [extension](https://github.com/NightKoneko/orexis-extension) for [Fribbels](http://fribbels.github.io/hsr-optimizer).


# Fribbels Support

## Live Import
> [!NOTE]
This is not required for applying loadouts in-game. It just helps to synchronize Fribbels with the changes.

<img width="967" height="379" alt="image" src="https://github.com/user-attachments/assets/37763473-5815-46fe-a7dc-d035b7e63f4f" />

Set ``Websocket URL`` under ``Advanced Settings`` to ``ws://127.0.0.1:945/ws``. Toggle ``Enable Live Import (Recommended)`` and ``Enable updating characters' equipped relics and lightcones``.
