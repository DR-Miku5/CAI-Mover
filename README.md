# CAI Mover

A small Android app that puts your own memories back in the C.ai app when you move to a new Character.AI account. It works together with **CAI Backup**, a browser extension for your computer.

Character.AI only lets you add memories in its phone app. CAI Backup finds them in your backup, and CAI Mover types them in for you. You don't need this app for your chats or backgrounds.

**[Download the newest version](https://github.com/DR-Miku5/CAI-Mover/releases/latest)** (Android 8 or newer, or an emulator. Not for iPhone.)

> **Use it at your own risk.** The terms of Character.AI don't allow automated tools, and this app types automatically. Character.AI could limit or block your account. This is an independent project. It is not made by, affiliated with or endorsed by Character.AI, so please don't ask their team about it.

## Before you start

- First copy your chats with CAI Backup. A memory belongs to a chat, so the chat has to be there.
- Pick a moment when you won't use Character.AI.
- Try one small chat first.

## Set it up in an emulator (easiest)

An emulator shows an Android phone in a window on your computer, so your own phone stays free.

1. Install an emulator with **network bridging**, such as [LDPlayer](https://www.ldplayer.net/).
2. In its settings, open **Network** and turn on bridging. Install the driver it asks for, choose **DHCP**, save and restart the emulator.
3. In the emulator, install the C.ai app and log in with your **new** account.
4. Download CAI Mover and open the file with the emulator.
5. Open CAI Mover and tap **Set it up**. It shows an address and a code.
6. On your computer, open **Memories** in CAI Backup, click **Put them back** and type them in.
7. Tap **Open Android settings**, choose **CAI Mover memories** and switch it on.

## Set it up on an Android phone

Do steps 3 to 7 on your phone. The phone and the computer have to be on the same Wi-Fi. Android asks if your browser may install apps: allow it.

## The switch is greyed out

Newer Android phones block this switch for apps from outside the Play Store. You can allow it once:

1. Try to switch on **CAI Mover memories** once, so Android refuses it.
2. Hold the CAI Mover icon and open **App info**.
3. Tap the **three dots** at the top right and choose **Allow restricted settings**.
4. Go back and switch on **CAI Mover memories**.

## What the permissions are for

| Permission | Why |
| --- | --- |
| Accessibility (CAI Mover memories) | Reads the screen of the C.ai app and types in it. Only in that app, and only after you press start on your computer. It never deletes anything. |
| Network | The connection with CAI Backup on your own computer. The app connects to nothing else. |
| Notifications and vibration | Tells you when the copying stops. It never makes a sound. |
| Keep running | Keeps the connection while your screen is off. |
| Close background apps | Restarts the C.ai app when it crashed or went black. Nothing else. |

A volume button always stops the typing. Finished? Switch the accessibility permission off again.

## Privacy

There is no server, no login, no ads and no tracking. The app only talks to CAI Backup on your own computer, over your own network, with a code. That connection is not encrypted, so use it on a network you trust.
