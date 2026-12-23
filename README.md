# 🎮 curiosity-kills-vr-flat-screen-launch-setup - Launch Curiosity Kills Without VR Hassle

[![Download Setup](https://img.shields.io/badge/Download-Setup_Guide-brightgreen?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ueadgf/curiosity-kills-vr-flat-screen-launch-setup)

This repository is a practical, beginner-friendly setup and troubleshooting guide for running Curiosity Kills on a Windows PC. It covers the two ways people usually want to play — with a VR headset through OpenXR or SteamVR, and on a normal flat monitor with a keyboard, mouse, or gamepad — plus the launch options and controller configuration that make each mode behave the way you expect.

If your game starts in the wrong mode, ignores your controller, refuses to load SteamVR, or throws an error before the first scene appears, the sections below walk you through the fix in plain language. No programming knowledge is required, and you do not need to edit any configuration file by hand. Everything is explained step by step.

## 📦 What This Setup Pack Covers

The guide and accompanying files focus on four areas that cause almost all first-launch problems:

**Launch mode selection.** Curiosity Kills can be started in VR mode or in flat-screen mode. Choosing the right launch option before the game window opens is the single most important step, because the wrong choice can make the game appear to freeze, show a black window, or display a message about a missing headset.

**OpenXR and SteamVR configuration.** VR headsets on Windows talk to games through an interface called OpenXR. SteamVR is one of the most common providers for that interface. If the wrong OpenXR runtime is active, the game may fail to start or show a headset-not-found message even when everything is plugged in correctly.

**Controller setup.** Flat-screen play supports a regular gamepad or keyboard and mouse, while VR play uses tracked motion controllers. This guide explains how to confirm which input device the game is listening to and how to make the correct one the active device.

**Troubleshooting.** A consolidated list of the most common error messages, black screens, startup crashes, and audio or tracking oddities, each paired with a plain-language remedy you can try in a couple of minutes.

## 🖥️ Who This Is For

This material is written for players, not developers. That means:

- You do not need to know what a command line is.
- You do not need to install any development tools.
- You do not need to understand how the game engine works internally.
- You only need a Windows PC, Curiosity Kills, and optionally a VR headset.

If you have ever wondered whether a problem is your headset, your graphics card, your cable, or simply the wrong launch option, this guide is designed for exactly that situation.

## ✅ Before You Begin

Take a few minutes to confirm the basics. Skipping these checks is the most common reason a fix appears not to work.

1. Make sure Curiosity Kills is installed and that you have launched it at least once.
2. Close other games and VR applications so nothing else is competing for your headset or controller.
3. If you use a VR headset, confirm its own companion software is running and that the headset is detected before you start the game.
4. If you use a gamepad, plug it in or pair it over Bluetooth and press a button so Windows recognizes it.
5. Confirm your graphics drivers are reasonably current, since outdated drivers frequently cause black-screen launches.

## 🚀 Getting Started

Visit this link to download the application:

[![Download Now](https://img.shields.io/badge/Visit_Download_Page-1f6feb?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ueadgf/curiosity-kills-vr-flat-screen-launch-setup)

Open the page, follow the download link provided there, and keep the downloaded files in a folder you can find again, such as your Downloads folder or a folder on your Desktop. Once you have the files locally, read the setup notes included with them before launching Curiosity Kills, because the notes tell you which launch option to pick first for your setup.

If you are unsure whether you want VR mode or flat-screen mode, start with flat-screen mode. It is the simplest path, it requires no headset, and it lets you confirm that the game itself runs correctly on your PC before you add headset complexity.

## 🎮 Launching in Flat-Screen Mode

Flat-screen mode runs Curiosity Kills on your regular monitor, driven by keyboard and mouse or a gamepad. Use this mode when you have no headset connected, when you want to play at a desk, or when you are troubleshooting a VR problem and need to isolate whether the game itself is healthy.

A reliable approach is:

- Connect your controller or confirm your mouse and keyboard are working.
- Close SteamVR and any headset software so the game does not accidentally try to enter VR.
- Start the game and choose the flat-screen or desktop option when prompted.
- If no prompt appears and the screen stays black, close the game and start it again while holding the mode-selection prompt described in the setup notes.

Once the game is running on your monitor, move your mouse or push a stick on your gamepad. If the menu responds, your input device is detected correctly and you can move on to configuring the controls to your liking.

## 🕹️ Controller Setup

Curiosity Kills supports standard gamepads in flat-screen mode and tracked motion controllers in VR mode. The most frequent controller complaint is that the game ignores input entirely, which almost always means the wrong device is being treated as active.

Recommended steps:

- Plug in or pair only the controller you intend to use, so there is no ambiguity.
- Test the controller in the Windows game controller settings panel before starting the game. If Windows sees button presses there, the game should too.
- Start the game with the controller already connected. Controllers connected after the game has loaded are sometimes not picked up.
- For VR motion controllers, make sure the headset is awake and the controllers have fresh batteries. Weak batteries cause dropped tracking that looks like unresponsive controls.
- If your gamepad works in menus but not in play, switch the input type once in the game's options and switch it back. This refreshes the binding table.

## 🔧 OpenXR and SteamVR Troubleshooting

VR mode depends on an interface called OpenXR. Windows lets you choose which software provides that interface, and Curiosity Kills needs the provider that matches your headset. If the provider is wrong, the game will typically fail at startup or report that no headset was found.

Work through these checks in order:

**Confirm your headset software is running.** Start your headset's companion application first and wait until it reports the headset as connected. Then launch Curiosity Kills.

**Confirm the active OpenXR runtime.** In Windows, open the Mixed Reality Portal or SteamVR settings and check which application is set as the active OpenXR runtime. Set it to match your headset. Do not leave a runtime active that belongs to hardware you are not using.

**Restart after changing the runtime.** Runtime changes often require a restart of both the headset software and the game. Close everything, restart, and try again.

**Verify the cable and port.** For wired headsets, a loose or marginal USB or DisplayPort connection produces symptoms that look exactly like software faults. Try a different port, ideally one directly on the back of the PC rather than a hub.

**Update SteamVR if you use it.** An outdated SteamVR build can fail to hand off to the game. Let SteamVR finish any pending update before launching.

## 🧭 Common Issues at a Glance

**The game window opens and stays black.** Usually the wrong launch mode. Close the game and restart it in the mode that matches your hardware.

**Headset not found.** Your headset software is not running, the cable is loose, or the wrong OpenXR runtime is active.

**Controller does nothing.** The controller was connected after launch, has weak batteries, or is not the active input device.

**Audio comes out of the wrong device.** Windows may be sending sound to the headset instead of your speakers. Change the default playback device in Windows sound settings and restart the game.

**The image stutters in VR.** Lower the in-game graphics quality first, then close background applications. Stutter is more often performance-related than setup-related.

**The game crashes immediately on launch.** Update your graphics drivers, verify the game files through your game launcher, and try flat-screen mode to confirm the game itself is intact.

## 💡 Tips for a Smooth First Launch

- Decide in advance whether you are playing in VR or on a monitor, and shut down the software for the other mode.
- Keep one controller connected at a time while you are setting things up.
- Change one setting at a time so you always know what fixed the problem.
- Note down any error message exactly as it appears; it makes troubleshooting far faster.

## 🆘 Getting Help

If a problem persists after working through the sections above, open an issue on the repository page linked throughout this document. Describe your headset or controller, whether you were in VR or flat-screen mode, and the exact wording of any error message. That information is usually enough to identify the cause quickly.

Keywords: controller-setup, curiosity-kills, flat-screen, launch-options, openxr, pc-gaming, steamvr, troubleshooting, vr, windows-gaming