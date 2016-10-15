After installing the above mentioned dependencies for your distribution run following commands:

```bash
# building
git clone https://github.com/ChangSpivey/SubtitleMemorize
cd SubtitleMemorize
xbuild /p:Configuration=Release

# running
cd bin/Release
mono SubtitleMemorize.exe
```