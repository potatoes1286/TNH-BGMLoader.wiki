The template announcer can be found [here.](https://drive.google.com/file/d/1Hw2b5Jq8yyX5Crimo0R2sWm8iJXcZOvU/view?usp=sharing)

### Exporting Audio Lines

When exporting audio lines to be used as an announcer, note that it must be exported as a WAV file. Non-WAV files will not be loaded.

### Prepping for Loading

First, prepare the yamlfest. In the template zip, navigate to `plugins/resources` and open `announceryamlfest.yaml` using any text editor. In there, rename `Example Announcer` to whatever name you prefer, and `h3vr.exampleannouncer` to a new GUID. Preferable form is `[yourname].[myannouncername]` in lowercaps no spaces only. (Conflicting GUIDs will result in only one loading.)

Then open up the voicelines folder, located in `plugins/resources/voicelines`. Here, you can replace the base game voicelines with your own.

Voicelines IDs are identified by their name, _so the base name of a voiceline CANNOT be changed, as it is used to identify the voiceline's ID._ However, after the name, there is no restriction. (Other than being a .wav file.)

As an example, let us look at `encryption_static.wav`. If you have three voicelines that can be used for this voiceline, you can name them 

`encryption_static first.wav`,

`encryption_static second.wav`, and

`encryption_static third.wav`, or any other naming scheme you prefer, such as

`encryption_static_1.wav` (This is used in the template), `encryption_static (1).wav`, `encryption_static ratherrudetone.wav`, or anything inbetween.


**However, it MUST start with encryption_static.**

**Note for the template- `loot_token1` to  `loot_token5` are _not_ the same voice ID. They are five different voiceline IDs- not five voicelines for one voiceline ID.**