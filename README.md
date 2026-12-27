# Ion for Windows: alpha

Ion is a motion design app with an AI that works in your film. You tell the AI what to change, or you change it by hand, and you export a finished video.

Ion is not made by Anthropic and has no connection with it.

**This is an alpha: an early test copy, not the first public release.** It has faults, some of them are below. Please don't use it for work with a deadline.

## Get it

1. Open [Releases](https://github.com/ionedit/ion/releases/latest) and download the file that begins with `Ion-Setup`.
   Every version there is published by the GitHub account `orenkupe`.
2. Double-click it. Ion is installed only for you and needs no administrator.
3. To use the chat, you need Claude Code and a paid Claude plan of your own. Ion uses your own installed and signed-in Claude Code. [Connect Claude](Connect%20Claude.md) shows the steps. With each message, what you write and the names, texts and settings of the open film go to Anthropic. Pictures of the film go there only after your yes.
4. [Start here](Start%20here.txt) leads you through the first half hour. Where a text names "Connect an AI.html", open [Connect Claude](Connect%20Claude.md).

**Windows will warn you**, because this copy has no signature from a company yet.

- "Windows protected your PC": click "More info". The file has to begin with `Ion-Setup`, and it says "Unknown publisher". If you downloaded it from this page, click "Run anyway".
- Your browser says that the file is not often downloaded: you can keep it, if it came from this page.
- If Smart App Control blocks it, or there is no "Run anyway", there is no way around that for a single program. Please don't switch the protection off for Ion. Write to us instead.
- If your virus scanner names a virus, don't allow it. Send us the name it shows.

To check the file, compare its SHA-256 with the one in the text of the release:
`Get-FileHash .\Ion-Setup-0.3.1-trial.exe` in PowerShell.

## What your PC needs

- Windows 11, 64 bit. Windows 10 is not tried, and Windows on ARM neither.
- A graphics card with a current driver. We tried it with a GeForce RTX 5070 Ti, and in parts with the much slower graphics unit inside a Ryzen 7 9800X3D. No other card is tried. We don't know the smallest PC that is enough.
- About 250 MB for Ion, and more for your movies and for 3D light.

If Ion doesn't start or is slow on your PC, that is worth knowing: write to us.

## Updates

Ion looks here once a day for a newer version. It sends no name, no version and nothing about your PC or your film. GitHub sees your internet address, as with any page. Ion loads a new version only when you click, installs it only when you click again, and first checks that it comes from us.

**If a new version doesn't start:** download an older `Ion-Setup` from [Releases](https://github.com/ionedit/ion/releases) and open it. It goes over the newer one. Your films and settings stay.

## Known faults

- In rare cases Ion closes by itself. Start it again: after some seconds it offers your unsaved work. Save often.
- A full graphics card, for example because of a game, can stop an export. Ion then starts again with your film.
- The AI looks at single pictures and not at the movement between them. Play the film yourself before you export it.
- Films with path tracing can show grain. Many or detailed 3D objects are slow. Path tracing is off in new films.
- Most of our own tests of the window ran on a Mac. On Windows we have not run all of them.
- Tools marked "Experimental" can be wrong without a warning.

Please read the [full list](Known%20faults.txt) before you begin. What your PC needs and what we have not tried stands in [Read me first](Read%20me%20first.txt).

## Report a problem

In Ion: Settings, "Help and about", "Report a problem", "Make a report". You see everything that is in the file and can take parts out. Save it and send it to **support@ionedit.com** with one sentence about what you did. Ion doesn't send the report itself.

## Work of others in Ion

Ion holds work of others. Their names and license texts are in `THIRD_PARTY.txt`, which lies beside every release and in the folder of Ion.

Ion uses FFmpeg, as programs of its own, under the GNU LGPL. The exact source of the FFmpeg in each version, with the recipe of its build, is the file `FFmpeg-…-source.zip` beside that version.

The source of Ion itself is not on this page.
