To make `SubtitleMemorize` work, you have to install its dependencies first. Scroll down to find the necessary installation commands for your distribution. These are in detail:

-   `mono` to run .NET executable
-   `ffmpeg` for do media-related work (splitting video, extracting images/audio from video, rescaling images, normalizing audio, etc.)
-   `GTK+ 3` for the GUI
-   `mpv` for live audio preview (optional)


After that, download and extract the latest version of SubtitleMemorize from [here](https://github.com/ChangSpivey/SubtitleMemorize/releases). To start the program, execute the file `SubtitleMemorize.sh` or `bin/SubtitleMemorize.exe` in the extracted directory.

###### Ubuntu 16.04 LTS

Open your terminal and type in:

```bash
sudo apt-get install libav-tools libavcodec-extra mono-complete mpv
```

###### Arch Linux

Open your terminal and type in:

```bash
sudo pacman -S mono ffmpeg gtk3 mpv
```

###### Windows and macOS
Your know-how is needed! If you managed to install the dependencies on these platforms and successfully created a SubtitleMemorize deck, please create an issue on the GitHub page, so I can add an installation tutorial.
