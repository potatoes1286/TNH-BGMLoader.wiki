TL;DR use soundtracks. Banks are outdated.

***

# Banks

TnH plays its background tracks using a system called FMOD. It is generally hard to mess around with FMOD, and thus our ability to change the TNH soundtrack is quite limited.

The original method to perform this is called Bank loading. "Bank" is a FMOD format for songs. We effectively open up this bank, replace the default TNH songs with our own, and zip it back up. This is incredibly limited as we cannot extend bgms, play a diverse set of bgms, and the "take" bgm is not so much a bgm but rather a set of a ton of soundbytes that are all played randomly.

You can find Sora's tutorial on creating a bank [here,](https://h3vr-modding.github.io/wiki/creating/asset_replacement/tnh_music/hold_music.html) and the tutorial to load them using Potatoes' Sound Loader [here.](https://github.com/potatoes1286/TNH-BGMLoader/wiki/Loading-Banks)

This type of loading is considered deprecated. It will be supported for as long as I can maintain it, but it will not (and really can't) gain new features. As an example, bank mods do not work with Institution. They are also prone to breaking.

***

# Soundtrack

The soundtrack system is designed to supercede bank loading using Unity's default audio player. You can find the quickstart [here](https://github.com/potatoes1286/TNH-BGMLoader/wiki/Soundtracks-Quickstart-Guide) and the format specification [here.](https://github.com/potatoes1286/TNH-BGMLoader/wiki/Soundtracks-Format-Specification) It is far more powerful and gives the mod author far more control over playing songs than the bank system.

