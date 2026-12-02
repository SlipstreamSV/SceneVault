# SceneVault
**I built SceneVault — a native Windows Adult-video library manager with facial recognition, integrated playback and VR support**

Hi everyone,

I've been developing a Windows application called SceneVault, originally because I wanted a better way to organize and manage my own collection.

What started as a personal media organizer gradually developed into a much more comprehensive application.

Some of its main features include:

- Visual media library with thumbnails, searching, filtering and ratings
- Performer profiles and local facial recognition
- Integrated VLC-based video player
- Dedicated VR video player with SteamVR support
- Visual and hash-based duplicate detection
- Video diagnostics and lossless repair tools
- Integrated browser with extension support
- NZB and SABnzbd integration
- Automatic updates, migration and recovery tools

SceneVault is a native Windows desktop application. It doesn't require setting up Docker or maintaining a separate media server.

This has been a personal project developed with substantial AI-assisted programming and extensive hands-on testing. I'm now interested in seeing how it works for other people with different hardware and media collections.

I'd appreciate constructive feedback, suggestions and bug reports.

GitHub:
https://github.com/SlipstreamSV/SceneVault

Thanks for checking it out!

— SlipStream

## Screenshots

### Home Dashboard
Library statistics, favorites, recently watched videos and Movie of the Day.

![Home](01-Home.png)

### Video Library
Advanced browsing, searching, sorting and filtering.

![Library](screenshots/02-Library.png)

### Video Identification
Automatic metadata lookup and performer identification.

![Identify](screenshots/03-Identify-Video.png)

### Inbox Organizer
Organize videos, assign categories, performers and tags.

![Organizer](screenshots/04-Inbox-Organizer.png)

### Integrated Browser & Download Manager
Tabbed browsing, browser extensions, NZB capture and SABnzbd integration.

![Browser](screenshots/05-Browser.png)

*Screenshots have been censored for public presentation.*


## Required Software

- .NET 10 Desktop Runtime (x64, 10.0.15 or newer 10.0 patch)
  Required to run SceneVault.
  https://dotnet.microsoft.com/download/dotnet/10.0

- Microsoft Visual C++ Redistributable (x64)
  Required for native library support.
  https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist

- VLC Media Player (64-bit)
  Required for integrated video playback.
  https://get.videolan.org/vlc/last/win64/

- FFmpeg and FFprobe
  Required for thumbnail generation, media processing, video analysis and repair.
  https://ffmpeg.org/download.html

- Microsoft WebView2 Evergreen Runtime
  Required for the integrated web browser.
  https://developer.microsoft.com/microsoft-edge/webview2/


## Additional Software for BinoVR Playback

Only required when using the included customized BinoVR player.

- Qt 6.12.1 (MSVC 2022, 64-bit, including Multimedia and SVG)
  Provides the runtime libraries required by BinoVR.
  https://www.qt.io/development/download-open-source

- OpenVR SDK 2.15.6
  Provides the VR hardware interface for BinoVR.
  https://github.com/ValveSoftware/openvr/releases/tag/v2.15.6

- SteamVR
  Required for compatible VR headset and controller operation.
  https://store.steampowered.com/app/250820/SteamVR/


## Optional Software

- SABnzbd
  Enables integrated Usenet downloading and download management.
  https://sabnzbd.org/downloads

- Whirligig
  Alternative external VR video player.
  https://www.whirligig.xyz/


## Automatically Included or Acquired

The following components are managed by SceneVault and do not require manual installation:

- Customized BinoVR player
- OpenCV / OpenCvSharp
- ONNX Runtime
- Facial recognition AI models
- USearch
- SQLite
- LibVLCSharp
- Other required application libraries

Visual Studio, the .NET SDK, Python and CMake are not required.

VLC and FFmpeg may also be used as portable installations.
Software that is already installed does not need to be installed again.

## License & Acknowledgments

SceneVault is developed by SlipStream with coding done by OpenAI.


### Third-Party Components

SceneVault uses or integrates with the following
third-party projects and services:

- [VLC / LibVLC](https://www.videolan.org/)
- [FFmpeg](https://ffmpeg.org/)
- [Bino](https://bino3d.org/)
- [OpenCV](https://opencv.org/)
- [OpenCvSharp](https://github.com/shimat/opencvsharp)
- [Microsoft .NET](https://dotnet.microsoft.com/)
- [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)
- [OpenVR](https://github.com/ValveSoftware/openvr)
- [SABnzbd](https://sabnzbd.org/)
- StashDB
- JAVStash

Third-party components remain subject to their
respective licenses and copyright notices.

Special thanks to the developers and contributors
of these projects for their work.

## Disclaimer and Limitation of Liability

SceneVault is provided free of charge on an **"AS IS" and "AS AVAILABLE" basis**, without warranties of any kind, either express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, reliability, accuracy, security, and non-infringement.

Use of SceneVault is entirely at your own risk. To the maximum extent permitted by applicable law, the developer, contributors, and distributors shall not be held liable for any direct, indirect, incidental, special, consequential, or other damages arising from the installation, use, misuse, or inability to use this software.

This includes, but is not limited to:

- Loss, corruption, modification, or accidental deletion of files and data.
- System instability, crashes, hardware or software damage.
- Security vulnerabilities, privacy breaches, or unauthorized access.
- Issues arising from third-party software, libraries, plugins, websites, or external services.
- Financial losses, business interruptions, or other damages.
- Legal consequences resulting from the user's activities or use of the software.

Users are solely responsible for maintaining backups of their files, protecting their personal information, and ensuring that their use of SceneVault complies with all applicable laws, copyright regulations, and third-party terms of service.

SceneVault is a media management and playback application. The developer does not provide, host, distribute, or endorse any media content accessed, downloaded, organized, or played through the application.

Third-party components remain subject to their respective licenses and terms of use.

The developer makes no guarantee regarding continued availability, future updates, technical support, or compatibility with any particular hardware or software configuration.

Nothing in this disclaimer is intended to exclude or limit liability where such exclusion or limitation is prohibited by applicable law.

