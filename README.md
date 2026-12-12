# Shiva Yadav

**Student · Android developer**

I build developer tools for the device I use every day: my phone. I’m especially interested in the point where Android and Linux meet — opening a shell, editing a file with touch, and testing the result on the same screen.

## Featured project

### [DogeShell for Android](https://github.com/dogeshell/DogeShell-Android)

DogeShell grew out of a simple question: could I edit a website on my phone, preview it in the browser, and share it with someone to test? The app brings that workflow together with a Bash terminal, a visual file manager, and APK Studio for rebuilding and signing my own test apps.

[Explore the source](https://github.com/dogeshell/DogeShell-Android) · [Download the signed APK](https://github.com/dogeshell/DogeShell-Android/releases/download/v1/DogeShell-v1.apk) · [Try the first tutorial](https://github.com/dogeshell/DogeShell-Android#first-five-minutes)

## Inside my Android work

| Area | A piece of the implementation |
| --- | --- |
| Mobile developer experience | [Workspace and file navigation](https://github.com/dogeshell/DogeShell-Android/blob/main/app/src/main/java/dev/dogeshell/FilePanel.java) turns shell files into something you can browse, select and edit by touch. |
| Android build tooling | [APK Studio](https://github.com/dogeshell/DogeShell-Android/blob/main/docs/APK-STUDIO.md) covers the full path from an imported APK to a signed test build. |
| Local networking | The [static site server](https://github.com/dogeshell/DogeShell-Android/blob/main/app/src/main/java/dev/dogeshell/SiteServer.java) lets me preview a project on the phone before sharing it. |

Most of the Android implementation is Java. I use shell scripts for package and runtime tasks, and Python for build tooling. If you try DogeShell on your device, I’d like to hear which workflow you used and what got in your way. [Share feedback](https://github.com/dogeshell/DogeShell-Android/issues)
