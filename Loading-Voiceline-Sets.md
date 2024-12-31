
Please note: as of writing, the current version of Potatoes' Sound Loader is 4.1.3 which ONLY SUPPORTS .WAV. The upcoming version 4.2.0 supports wav and ogg. If i somehow haven't gotten around to uploading it yet, you must go into the manifest.json and project.yaml and downgrade the supported version from 4.2.0 to 3.0.0 and only use .wav, or else the mod will refuse to load.

***

Voiceline sets, aka VLS, are the lines used by Sosigs while fighting and faffing about.

To begin, go to the examples folder and download [author-my_awesome_sosig_vls_mod-1.0.0](https://github.com/potatoes1286/TNH-BGMLoader/blob/main/examples/author-my_awesome_sosig_vls_mod-1.0.0.zip) by pressing the three dots on the top right and selecting "Download" (ctrl + shift + s).

icon.png, manifest.json, README.md and potentially CHANGELOG.md are all for Thunderstore. Refer to https://thunderstore.io/package/create/docs/.

`project.yaml` - This simply defines that this mod is a sosig vls and relies and loads using Potatoes' Sound Loader.

`plugins/resources/icon.png` - This icon is the one that will show in game, in case you want the in game and thunderstore icon to be different. Otherwise, simply copy+paste the icon over to here.

`plugins/resources/sosigvlsyamlfest.yaml` - This is a text file. Inside, there are a few options.

* `name: [text]` This is the name that will display in game when selecting your mod.
* `guid: [text]` This is a unique GUID that identifies your mod. You should never change this, and it is not shown to the end user. It should be in format `[authorname].[modname]`
* `voicelines: [text]` This is the folder to look for voicelines. The example mod already comes with a folder named "voicelines".
* `base_pitch: [number], default 1.0` Base pitch of the voicelines.
* `base_volume: [number], default 1.2` Base volume of the voicelines.
* `force_death_speech: [true/false], default false` Have not verified what this does, but i assume it forces sosigs to play a death voiceline, instead of only sometimes doing so
* `use_alt_death_on_head_explode: [true/false], default false` Self-explanatory.
* `less_talkative_skirmish: [true/false], default false` Self-explanatory.

Navigate to `plugins/resources/voicelines/..`.

Inside you will find a ton of folders. These folders dictate when the voiceline will be used. At some point, i should catalogue when each one of them occurs but they should all be rather self-explanatory. In each folder, place .wav or .ogg files (ogg preferred) indicating voiceline.

* `unused` is for sound files you are not using right now. You probably shouldn't have anything in here when you upload your mod.
* `example` is for example voicelines, these are played when you select your mod in the tnh menu.


Once you are done, zip up your mod and import it locally using r2mm (settings > import mod). Install [Mason](https://thunderstore.io/c/h3vr/p/Stratum/Mason/) if you have not already, and start the game. This will compile your mod using Mason. Navigate to where your mod is installed (settings > install folder > bepinex/plugins/author-modname ), and you should now see a new file named "bootstrap.dll". Copy this over to your original mod folder, zip up your mod again (it should be identical to your first zip, except with bootstrap.dll), and it is now ready to be uploaded online.
