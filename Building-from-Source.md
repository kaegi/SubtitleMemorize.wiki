After installing the dependencies for your distribution mentioned in [Installation](/ChangSpivey/SubtitleMemorize/wiki/Installation) section, run following commands:

```bash
# building
git clone https://github.com/ChangSpivey/SubtitleMemorize
cd SubtitleMemorize
xbuild /p:Configuration=Release

# running
cd bin/Release
mono SubtitleMemorize.exe
```