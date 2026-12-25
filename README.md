# Afterglow

A music visualizer for Windows and Mac. It reacts to whatever your computer is playing, so there is nothing to connect: open it, play some music and pick an effect.

![The Halo effect in Afterglow](afterglow.jpg)

**[Download the newest version](https://github.com/cbeilke/afterglow/releases/latest)**

This is an alpha version, so expect a few rough edges.

## What it does

- 29 effects, from classic bars and an oscilloscope that draws moving pictures to a concert crowd waving phone lights, a flight through a glowing nebula, an endless Mandelbrot zoom, a bouncing logo that hits the walls on the beat, and a puppy and kitten who dance
- Full screen, or one picture across all your monitors
- Philips Hue lights that move with the music, in 11 styles
- Your own color gradients
- Turns a song into a video, with an optional AI analysis that runs on your own computer

## Which file to download

| Your computer | File |
|---|---|
| Windows | `Afterglow-a0.13-Setup.exe` |
| Windows, without installing anything | `Afterglow-a0.13-Portable.exe` |
| Mac with an Apple chip (M1 or later) | `Afterglow-a0.13-Mac-arm64.zip` |
| Mac with an Intel chip | `Afterglow-a0.13-Mac-x64.zip` |

You can ignore `latest.yml` and the source code files that GitHub adds. The app uses `latest.yml` to check for updates.

**On Windows,** the app isn't signed yet, so Windows may say it doesn't recognize it. Choose **More info**, then **Run anyway**.

**On a Mac,** you need macOS 13 or later. This version hasn't been tested on a real Mac yet. The app isn't signed with Apple, so your Mac may say it is damaged. Move it to Applications, then run these two lines in Terminal once:

```
xattr -cr /Applications/Afterglow.app
codesign --force --deep --sign - /Applications/Afterglow.app
```

The [user guide](How-to-use-Afterglow.pdf) covers everything else.

## Updates and privacy

The installed Windows version updates itself. The portable and Mac versions tell you when there is a new one. You can turn this off under Settings > App.

Afterglow has no accounts, ads or tracking, and your music never leaves your computer. It goes online only to check for updates here, to find a Hue Bridge if you set up lights, and to download the AI analysis if you choose to install it.
