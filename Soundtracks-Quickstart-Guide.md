Welcome to the quickstart guide. Want a whole ass documentation on every nook and cranny? check out the Format document

1. Get your audio files. At the very least, you will need:
- A looping track to play as the "Take" theme.
- A looping track to play as the "Hold" theme. This will be your "Lo" track.

Got it? Cool. Let's get it ready.

2. Ensure your tracks are in `.ogg`. No mp3s.
Download Audacity if you haven't already. Import your tracks, save them out as a `.ogg` file.

3. Set up your folder.
To save yourself some time, download some other poor fool's Soundtrack mod. It's not plagiarism, it's simply inspiration from your predecessors.
I'll probably add in a good example of a mod to use sometime.

Download using R2MM, go to settings in R2MM, Browse Profile Folder, navigate to BepInEx/plugins and find your mod.

Cool. Now copy and paste it, and rename it in the format `[My_Cool_Ass_Username]-[My_Lame_Mod_Name]. No spaces, if you want a space use underscore (_).

Inside, the folder should look like so:

```
CoolAssUsername-Lame_Song/
	resources/
	bootstrap.dll
	icon.png
	manifest.json
	project.yaml
	README.md
	CHANGELOG.md (May not exist.)
```

Delete bootstrap.dll, and download Mason from thunderstore.

icon.png, manifest.json, README.md and potentially CHANGELOG.md are all for Thunderstore. Refer to https://thunderstore.io/package/create/docs/.

Play around with them to your heart's content.

Open resources.

Inside, you should see:

```
resources/
	soundtrack/
	icon.png
	soundtrack_manifest.yaml
```

icon.png is what will display in the PTNHBGML menu when selecting your track.

Open up `soundtrack_manifest.yaml`. It's a text file- just use notepad or something.

Don't touch location or gamemode.

Change the guid to format `[My_Cool_Ass_Username].[My_Lame_Mod_Name]` As before, no spaces, please. This is how the game will internally refer to your mod- it's not that important. Just make sure it's unique, and you won't change it.

Change Name to your heart's content. This is what's shown in game.

Okay. Open soundtrack/. This is where the magic is done.

Set up your files as following:

```
soundtrack/
	hold_fallback_MyHoldFolder/
		lo_loop_MyHoldTrack.ogg
	take_fallback_MyTakeFolder/
		take_loop_MyTakeTrack.ogg
```

You can change the last bit part to whatever you want as a name. Just don't put a `_` in there.

Congratulations! You've done the absolute bare minimum to make a soundtrack mod! Boot up your game and enjoy your jams.

Now it's time to package up your song for the world to experience.

For most of this, i'll defer you to [Thunderstore's packaging format.](https://h3vr.thunderstore.io/package/create/docs/)

However- there is one tiny thing you have to do. Place your "resources" folder into another folder called "plugins". It should now look like this.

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


"But I want to know more!"

Okay.

4. If you want to get fancy, you can also get:
- A intro to your take track. This will be your "takeintro" track.
- A short track to transition between "Take" and "Lo". This will be your "Intro" track.
- A high-energy looping track to play as a more extreme "Lo" theme. This will be your "MedHi" track.
- A short track to transition between your "Lo" track to your "MedHi" track. This will be your "Transition" track.
- A short track to transition between your "Lo" or "MedHi" track and back to your "Take" track. This will be your "End" track.
- An alternate to your "End" track to play when you fail to complete the hold in time. This is your "EndFail" track.
- A preview track to play in the main menu.

Can't find enough tracks to fill all this? No problem! Pick and choose which ones you want to include, they're all optional. (Except for EndFail. You need to have End for EndFail to work.)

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
Coolio.

5. But what if you have two tracks, and you just can't decide which one you want to put in your music mod? Fret not!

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
	take_fallback_OtherAmazingTakeTheme
		takeintro_loop_OtherAmazingIntro.ogg
		take_loop_OtherAmazingSong.ogg <-- Here too!
```

You can do this with any of the tracks.


6. But what if you have two sets of sequences- and you don't want the game to keep flipping between them mid-hold?

```
soundtrack/
	hold_fallback_CoolBoneNoises/
		intro_BoneRattle.ogg
		lo_loop_SkeletonVibes.ogg
		transition_OtherBoneRattle.ogg
		medhi_loop_SkeleBoss.ogg
		end_BoneRiff.ogg
		
	hold_fallback_CoolZombieNoises/ <-- We have a second sequence!
		intro_ZombieGroans.ogg
		lo_loop_CoolerZombieGroans.ogg
		transition_ZombieRiff.ogg
		medhi_loop_ZombieGroansSyncedToStayingAlive.ogg
		end_ZombiesDying.ogg
	take_fallback_default/
		takeintro_loop_default.ogg
		take_loop_default.ogg
```


7. But what if I want the cool ass zombie noises to play on the first hold, and the skeleton noises to play on the second hold?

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

8. I want a track berating me when i inevitably die.

```
soundtrack/
	hold_fallback_default/
		lo_loop_default.ogg
	take_fallback_default/
		take_loop_default.ogg
	take_death_ShiaLaBoeufInsultingYou/
		take_loop_ShiaLaBoeufInsultingYou.ogg <-- Simple as! (If you don't want it to loop, remove the "_loop" part to be `take_death_ShiaLaBoeufInsultingYou.ogg`
```

9. In the unlikely event I win, i want a nice cool song to play.

```
soundtrack/
	sequence_fallback_default/
		lo_loop_default.ogg
	take_fallback_default/
		take_loop_default.ogg
	take_win_WeAreTheChampions/
		take_loop_WeAreTheChampionsu.ogg <-- Simple as!
```

10. I want my song to play in the main menu!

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

See? It's that simple! For more information, check out the format document for indepth documentation on everything.