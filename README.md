<p align="center"><img src="1.ico" width="64" alt=""></p>
<h1 align="center">Notification at Top</h1>
<p align="center">Choose where notifications appear on Windows 10 and 11.</p>

**This fork is archived.** I recommend [Customize Windows notifications placement](https://windhawk.net/mods/notifications-placement) for Windhawk if you're setting this up today.

## Choose a position

Run the executable for the position you want. For example, `topleft.exe` moves notifications to the top left of the screen. The program keeps running in the background. To stop it, end the process with the same name in Task Manager.

| Row | Left | Middle | Right |
|---|---|---|---|
| Top | `topleft.exe` | `topmiddle.exe` | `topright.exe` |
| Middle | `middleleft.exe` | | `middleright.exe` |
| Bottom | `bottomleft.exe` | `bottommiddle.exe` | `bottomright.exe` |

![Notification placement in Windows](https://user-images.githubusercontent.com/79756986/162231083-41700e52-afbe-4009-b0a0-3348f435435e.png)

This fork fixes notifications appearing outside the screen. The version 1.1.0 notes credit [shankarnewton's suggestion](https://github.com/shankarnewton) for Microsoft Teams support. I haven't tested Teams in this fork. See the [original project](https://github.com/xfrv/notifications-at-top) for its history.

## Build from source

Run [build.cmd](build.cmd) from the project folder on Windows. It compiles [topnotify.cs](topnotify.cs) 8 times with the .NET Framework compiler in `C:\Windows\Microsoft.NET\Framework64\v4.0.30319`. Keep the executable names intact because the program uses its filename to select the position.
