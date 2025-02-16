This is the quickstart guide for making a soundtrack mod. This should be accessible for most beginners. If you wish to take full advantage of the soundtrack system, please see [the format documentation page.](https://github.com/potatoes1286/TNH-BGMLoader/wiki/Soundtracks-Format-Specification)

If you are confused about the difference between "Bank" mods and "Soundtrack" mods, please see [the page for banks vs. soundtrack mods.](https://github.com/potatoes1286/TNH-BGMLoader/wiki/TNH-Background-Music-loading:-Banks-vs-Soundtrack)

## Setup

Soundtrack mods are used to customise the background music being played during a Take and Hold game.

Prior to starting,

1. Get your audio files. At the very least, you will need two music files (called "tracks"):
- A looping track to play as the "Take" theme.
- A looping track to play as the "Hold" theme. This will be your "Lo" track.

2. Ensure your tracks are in `.ogg`. No .mp3s, .wavs, or .mp4s.
Download Audacity if you haven't already. Import your tracks, save them out as a OGG Vorbis file.

3. Download the example mod.
Go to the examples folder and download [author-my_awesome_soundtrack_mod-1.0.0.zip](https://github.com/potatoes1286/TNH-BGMLoader/blob/main/examples/author-my_awesome_soundtrack_mod-1.0.0.zip) by pressing the three dots on the top right and selecting "Download" (ctrl + shift + s).

Extract out the contents into a folder, and rename the folder "[author (That's you!)]-[my song name]-1.0.0". No spaces. If you wish to have a space, use `_` (underscore) instead

## Editing Metadata

Inside, the folder should look like so:

```
Author-SongName-1.0.0/
	plugins/
		resources/
			soundtrack/
				...
			soundtrack_manifest.yaml
			icon.png
	icon.png
	manifest.json
	project.yaml
	README.md
	CHANGELOG.md (May not exist.)
```

icon.png (the top level one, not the one in the resources folder), manifest.json, README.md and potentially CHANGELOG.md are all for Thunderstore. I'll  defer you to [Thunderstore's packaging format.](https://h3vr.thunderstore.io/package/create/docs/)

Change them as you see fit. json, md, and yaml files are all text files, so open them up with notepad if it doesn't already automatically do it.

Take a look in the resources folder.

```
resources/
	soundtrack/
	icon.png
	soundtrack_manifest.yaml
```

icon.png is what will display in the PTNHBGML menu when selecting your track. Most people simply opt to have icon.png the same as their Thunderstore icon.

Open up `soundtrack_manifest.yaml`.

Don't touch location or gamemode.

Change the guid to format `[author].[soundtrack]` As before, no spaces, please. This is how the game will internally refer to your mod- it's not that important, and users generally wont see it. Just make sure it's unique, and that you won't change it.

Change Name to your heart's content. This is what's shown in game.

Okay. Open soundtrack/. This is where the magic is done.

Inside, by default it should look as follows:

## Adding Tracks

```
soundtrack/
	hold_fallback_MyHoldSong/
		lo_loop_SchemingWeaselFasterKevinMacleod.ogg
	take_fallback_MyTakeSong/
		take_loop_SneakySnitchKevinMacLeod.ogg
	preview.ogg
```

Now replace those ogg files with your own files, and keep the same name.

### Preview

Preview is exactly that. It plays when the song is selected in the TnH menu. You may not change its name.

### Trackset Metadata

The folders are known as tracksets.

You can see each trackset is set up in three parts: `[type]_[timing]_[name]`

Type being either hold or take, for hold or take.

Timing, in this case, is fallback, or "you can use this track whenever you want, if nothing else is available." See the extended section and the format specification for more.

Name can be whatever you want. Just don't use an underscore (_) in there.

### Track Metadata

A song is known as a track.

Each track is setup as [type]_[metadata1]-[metadata2]-[metadata3]..._[name]`

Type indicates when this song should be played. There are many types (see extended section and format spec), but the ones we're interested in right now is lo and take.

Metadata indicates if something special should be done with these songs. In this case, we want these songs to loop infinitely. There are other metadatas you can check out in the extended section and format spec.

Name can be whatever you want. Just don't use an underscore (_) in there.

## Local Installation

Once you are done, zip up your mod and import it locally using r2mm (settings > import mod). Install [Mason](https://thunderstore.io/c/h3vr/p/Stratum/Mason/) if you have not already, and start the game. This will compile your mod using Mason, and your mod should now work!

## Uploading

Navigate to where your mod is installed (settings > install folder > bepinex/plugins/author-modname ), and you should now see a new file named "bootstrap.dll". Copy this over to your **original** mod folder, zip up your mod again (it should be identical to your first zip, except with bootstrap.dll), and it is now ready to be uploaded online.

For the uploading section, I'll again defer you to [Thunderstore's packaging format.](https://h3vr.thunderstore.io/package/create/docs/)

Your zip should now look like:

```
CoolAssUsername-Lame_Song/
	plugins/
		resources/
			...
	bootstrap.dll
	icon.png
	manifest.json
	project.yaml
	README.md
	CHANGELOG.md (May not exist.)
```

Put it all into a .zip file, and upload to thunderstore.

## Extended Information

This section is for extra stuff you can add to your soundtrack for greater variety.

### Different Track Types

The following track types exist:

- An intro to your take track. This will be your "takeintro" track.
- An intro to your lo track. This will be your "intro" track.
- A high-energy looping track to play as a more extreme "lo" theme. This will be your "medhi" track.
- A short track to transition between your "lo" track to your "medhi" track. This will be your "transition" track.
- A short track to transition from hold back to take. This will be your "end" track.
- An alternate to your "end" track to play when you fail to complete the hold in time. This is your "endfail" track.

Can't find enough tracks to fill all this? No problem! Pick and choose which ones you want to include, they're all optional. (with exception that endfail requires end to exist)

Repeat step 2 for your tracks.

Set up your soundtrack folder as such:

```
soundtrack/
	hold_fallback_default/
		intro_default.ogg
		lo_loop_default.ogg
		transition_default.ogg
		medhi_loop_default.ogg
		end_default.ogg
		endfail_default.ogg
	take_fallback_default/
		takeintro_loop_default.ogg
		take_loop_default.ogg
```

### Multiple Track Options

Suppose you want two possible tracks to play,

```
soundtrack/
	hold_fallback_default/
		intro_default.ogg
		lo_loop_default.ogg
		lo_loop_MyOtherAmazingSong.ogg <-- See? you can just drop another lo in there. The game will pick at random which one to use.
		transition_default.ogg
		medhi_loop_default.ogg
		end_default.ogg
	take_fallback_default/	
		takeintro_loop_default.ogg
		take_loop_default.ogg
		take_loop_OtherAmazingSong.ogg <-- Here too! 
```

You can do this with any of the tracks.

## Multiple Trackset Options

What if you have two sets of sequences- and you don't want the game to keep flipping between them mid-hold?

```
soundtrack/
	hold_fallback_CoolBoneNoises/
		intro_BoneRattle.ogg
		lo_loop_SkeletonVibes.ogg
		transition_OtherBoneRattle.ogg
		medhi_loop_SkeleBoss.ogg
		end_BoneRiff.ogg
	hold_fallback_CoolZombieNoises/ <-- We have a second sequence! Again, the game will pick one at random.
		intro_ZombieGroans.ogg
		lo_loop_CoolerZombieGroans.ogg
		transition_ZombieRiff.ogg
		medhi_loop_ZombieGroansSyncedToStayingAlive.ogg
		end_ZombiesDying.ogg
	take_fallback_default/
		takeintro_loop_default.ogg
		take_loop_default.ogg
```

### Timings

What if I want the cool zombie noises to play on the first hold, and the skeleton noises to play on the second hold?

```
soundtrack/
	hold_0_CoolBoneNoises/ <-- Note how we replaced `fallback` with 0! Holds start at 0, then 1, 2, 3, 4. So this is the first hold!
		intro_BoneRattle.ogg
		lo_loop_SkeletonVibes.ogg
		transition_OtherBoneRattle.ogg
		medhi_loop_SkeleBoss.ogg
		end_BoneRiff.ogg
		
	hold_1_CoolZombieNoises/ <-- Note how we replaced `fallback` with 1! Holds start at 0, then 1, 2, 3, 4. So this is the second hold!
		intro_ZombieGroans.ogg
		lo_loop_CoolerZombieGroans.ogg
		transition_ZombieRiff.ogg
		medhi_loop_ZombieGroansSyncedToStayingAlive.ogg
		end_ZombiesDying.ogg
		
	hold_fallback_default/ <-- We also have another fallback sequence so that there's always a sequence to be played! This will only play if there's nothing else to play.
		intro_default.ogg
		lo_loop_default.ogg
		transition_default.ogg
		medhi_loop_default.ogg
		end_default.ogg
	take_0_BoneZone/ <-- Oh, by the way, you can do the same thing here.
		takeintro_loop_BoneZone.ogg
		take_loop_BoneZone.ogg
	take_1_ZombieSong/
	takeintro_loop_ZombieSong.ogg
		take_loop_ZombieSong.ogg
	take_fallback_default/
		takeintro_loop_default.ogg
		take_loop_default.ogg
```

### Death Track

I want a track berating me when i inevitably die.

```
soundtrack/
	hold_fallback_default/
		lo_loop_default.ogg
	take_fallback_default/
		take_loop_default.ogg
	take_death_ShiaLaBoeufInsultingYou/
		take_loop_ShiaLaBoeufInsultingYou.ogg <-- Simple as! (If you don't want it to loop, remove the "_loop" part to be `take_death_ShiaLaBoeufInsultingYou.ogg`
```

### Win Track

In the unlikely event I win, i want a nice cool song to play.

```
soundtrack/
	sequence_fallback_default/
		lo_loop_default.ogg
	take_fallback_default/
		take_loop_default.ogg
	take_win_WeAreTheChampions/
		take_loop_WeAreTheChampionsu.ogg <-- Simple as!
```

### Preview

I want my song to play in the main menu!

Okay, you have two options.

```
soundtrack/
	...
	preview.ogg
```

That's it. Put in a preview of your song, and it'll play. Note the lack of a name. No `preview_BangerSong.ogg`.
My recommendation? Keep it short. No longer than 10 seconds. High energy parts of your track.
Is your preview longer? Google "Audacity trim audio".

The alternative is as such:

```
soundtrack/
	...
	preview_loop.ogg
```

This will keep a looping preview in the main menu until game start.
My recommendation is to keep it longer and low energy, similar to a main menu music track

### Institution

There are five extra trackset metadata tags for Institution:
```
center
north
south
west
east
anyreg
nsbr
```

Example: `hold_0_centre-north_MyTrackset`

If you attach these metadata tags on your track, it will only play those tracks in those locations in Institution. It will have no effect outside Institution.

`anyreg` stats for Any Region, and allows it to be played in any region.

Notably, if your track does NOT have any Institution tag, the song will not change between regions.

`nsbr`, or "No Switch Between Region", does the same thing above. As an example, take `take_0_nsbr-north_MyTrackSet`. This trackset will begin playing if you enter the north region, but when you leave it, it will not switch to a different trackset.

See? It's that simple! For more information, check out the format document for in depth documentation on everything.