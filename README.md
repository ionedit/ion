# Ion 0.0.3 for Windows and Mac

Ion is a motion design editor. You can animate a title, import video and sound, edit a design from Figma and export a movie. You can work by hand without an AI account.

**Pre-alpha for editors.** Work on a copy of your project and its media. Keep the originals safe. Read the [known issues](Known%20faults.txt) before using a real project.

![Soir multi-layer path-traced project with 13 layers and 58 keyframes inside the Ion editor](screenshots/soir-editor.jpg)
*Multi-layer 3D scene with path-traced lighting, 13 layers, 58 keyframes, and curve editing inside Ion.*

### Procedural Code layers *(in development — coming in upcoming builds)*

![Watch movement procedural Code layer with Effects panel open inside the Ion editor](screenshots/watch-movement.jpg)
*Watch movement rendered inside Ion with a procedural WGSL Code effect (`Properties -> Effects -> Code`, 160 samples).*

![Lizard eye procedural Code layer with animated keyframes and Effects panel inside the Ion editor](screenshots/lizard-eye.jpg)
*Lizard eye rendered inside Ion with animated Code effect keyframes on the timeline (`144 samples`).*

![Redcurrants procedural Code layer with Effects panel open inside the Ion editor](screenshots/redcurrants.jpg)
*Redcurrants rendered inside Ion with a procedural WGSL Code effect (`192 samples`).*

## Install Ion 0.0.3

- [**Windows 11 x64 installer (.exe)**](https://github.com/ionedit/ion/releases/download/v0.0.3/Ion-Setup-0.0.3-Windows-x64.exe) — Run **Ion Setup**, choose **Install**, then open **Ion** from the Start menu.
- [**Mac disk image (.dmg)**](https://github.com/ionedit/ion/releases/download/v0.0.3/Ion-0.0.3-macOS-arm64.dmg) — On Apple silicon with macOS 15 or later, open the disk image, drag **Ion** to **Applications**, then eject the disk image. Open Ion from Applications.

**Updating from 0.0.1 or 0.0.2?** Save your work and quit Ion. Run Windows Setup or replace the app in Applications. If you used a portable copy, back up your preview data first. Keep it until you have reopened your work in the installed app. Install 0.0.3 manually once if you have 0.0.1 or 0.0.2. Ion then checks daily while open. You can also choose Settings > Help and about > Check for updates. You decide when to download and restart.

The Windows installer and app are unsigned. The Mac disk image and app are signed with Developer ID and notarized by Apple. Leave your security protections enabled. See [Read me first](Read%20me%20first.txt) for help. The [release page](https://github.com/ionedit/ion/releases/tag/v0.0.3) has checksums and FFmpeg sources.

## Try the editor

[Start here](Start%20here.txt) walks you through a short film. Both downloads include FFmpeg and EdgeTAM for cutouts. The OpenFX host is included, but finding and using third-party plugins in the editor is unfinished. No third-party plugins or Qwen model are included.

[Connect Claude](Connect%20Claude.md) explains optional Claude Code chat, account requirements and what you share. [Connect Codex](Connect%20Codex.md) explains how to use an eligible ChatGPT account for chat and film edits. Antigravity and Grok Build support sign-in only. Separate API-key connections have their own billing.

## Feedback and credits

Tell **support@ionedit.com** your operating system, what you tried and what happened. Remove private information before sharing a report. Never include sign-in codes, tokens or keys.

Ion is independent of the AI providers. See the included notices for third-party credits. Ion uses [FFmpeg](https://ffmpeg.org/) under the [GNU LGPL 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html). The [release assets](https://github.com/ionedit/ion/releases/tag/v0.0.3) include the corresponding FFmpeg sources and build instructions for each platform.
