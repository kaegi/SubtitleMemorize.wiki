Scroll down to find tutorial how to install all necessary dependencies for your operating system - then download and extract the latest version of SubtitleMemorize from [here](https://github.com/ChangSpivey/SubtitleMemorize/releases). To start the program, execute the file `SubtitleMemorize.sh` or `bin/SubtitleMemorize.exe` in the extracted directory.

#### Ubuntu 16.04 LTS

Open your terminal and type in:

```bash
sudo apt-get install libav-tools libavcodec-extra mono-complete mpv
```

#### Arch Linux

Open your terminal and type in:

```bash
sudo pacman -S mono ffmpeg gtk3 mpv
```

#### Windows, macOS and other Linux distributions


Your know-how is needed! If you managed to manually install the dependencies on these platforms and successfully created a SubtitleMemorize deck, please add an installation tutorial here.

SubtitleMemorize depends on the following frameworks/programs:

-   `mono`/`.NET` to start executable
-   `ffmpeg` for media-related work (splitting video, extracting images/audio from video, rescaling images, normalizing audio, etc.)
-   `GTK+ 3` for the GUI (>= version 3.16)
-   `mpv` for live audio preview (optional)

