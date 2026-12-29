# InstaScience installers

Installers for InstaScience, a personal app for learning from short videos. The app looks here for new versions of itself.

Get the newest from [Releases](https://github.com/danXignat/instascience-releases/releases/latest):

- **Linux** (x86-64): the `.AppImage`. Make it executable and run it. It needs `ffmpeg` installed. Keep it somewhere you can write, so it can update itself.
- **Windows** (x86-64): the `-setup.exe`. It isn't signed with a Microsoft certificate, so Windows may warn before running it.

The AppImage includes unmodified libraries from Ubuntu 24.04, among them WebKitGTK, GStreamer and FFmpeg, under their own licences. Their source is available from [Ubuntu's archive](https://packages.ubuntu.com/noble/).
