# Blitzball on Xbox

A UWP app for Xbox that plays [Blitzball Remake](https://blitzballremake.com/) with an Xbox
controller.

The app is a small host: it opens the live site in a WebView2 (Chromium) view and feeds the
console's controller into the page. The game already has its own gamepad support, so its
menus, hints and play bindings work as soon as the pad is visible to it. No pointer is shown.

The site is not bundled. The app always loads it from the web, so the console needs a network
connection and a site update needs no new package. Match saves and the web cache live in the
app's `LocalState` folder.

## Download

The latest release has one zip with everything you install:

| File | What it is |
| --- | --- |
| `Blitzball.msix` | the app |
| `Microsoft.UI.Xaml.2.8.appx` | the framework package that holds the WebView2 control |

## Install

Needs an Xbox in **Developer Mode** with Device Portal on, and a Windows PC with the Windows
SDK, which provides `WinAppDeployCmd.exe`. A retail console cannot install this.

1. **Framework first, once per console.**

        WinAppDeployCmd.exe install -file Microsoft.UI.Xaml.2.8.appx -ip <console-ip> -pin <pin>

2. **Then the app.**

        WinAppDeployCmd.exe install -file Blitzball.msix -ip <console-ip> -pin <pin>

   The PIN comes from Dev Home → *Show Visual Studio Pin*. Pairing is remembered, so later
   installs need only `-ip`.

3. Start **Blitzball Remake** from the dashboard.

If the site cannot be reached, the window says so and offers **Try again**. The host log is
`LocalState\blitzball-uwp.log` inside the package, readable through Device Portal.

## Controls

The Xbox controller is the only input. There is no mouse pointer.

**In a match** (the game's own Settings → Controls page)

| Action | Button |
| --- | --- |
| Swim | Left stick or D-pad |
| Action menu (pass, shoot or dribble) | **X** |
| Choose | **A** |
| Formation (changes team shape and pauses play) | **Y** |
| Pause | **Menu** (the Start button) |
| Send feedback | **View** |

**In menus**

| Action | Button |
| --- | --- |
| Move | Left stick or D-pad |
| Select | **A** |
| Back | **B** |
| Previous or next device tab | **LB** / **RB** |

**App**

- B is a normal game button. It goes back in the game and no longer closes the app.
- To close the app, press the Xbox button and choose **Quit**.
- The Settings → Controls page has Keyboard, Mouse and Controller tabs. On the console only
  the Controller tab applies.

## Support

Help support my projects: **[ko-fi.com/drrockso85](https://ko-fi.com/drrockso85)**

## Notes

- The package is signed with a self-signed developer certificate. In Dev Mode the console
  accepts it as above; no certificate step is needed.
- The site and the game are the work of the Blitzball Remake project. This repository only
  holds the Xbox host and its installer files.
