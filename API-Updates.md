This is a short article to bring mod developers up to speed with backend API changes.

Remember that if you are going to use a new system, you must update your minimum version for your mod.

## Update

### 4.3.0

#### .ogg support

.ogg support has been added for announcers, sosigvls

Simply replace your .wav files in your mod with .ogg files. This should lead to a great deal in mod size reduction.

#### Better Glob Support

Thank you to O-Deka-K for implementing this.

Mixed globs are now allowed. Where formerly something like `0-2,4,ge6` was not allowed (0-2 and ge6 are both considered "globs"), it is now.

### 4.1.0

#### Track Types

Added alert theme. It is located in the same location the take theme is.

	alert - Optional
		Plays whenever in a fight with Sosigs during a take.
		Returns back to take whenever finished.
		By default, it will return to take at [time played take] + [time played alert], similar to seamless transition (st).
		If you want it to return to start of take track, use "restart" metadata on alert theme.
		If you want take to resume where it stopped, use "return" metadata on alert theme.

#### Trackset Metadata

Added metadata for institution.

```
center
	Makes the trackset play only on central in Institution.
north
	Makes the trackset play only in Government in Institution.
south
	Makes the trackset play only in Industry in Institution.
west
	Makes the trackset play only in Temple in Institution.
east
	Makes the trackset play only in Power in Institution.
anyreg - Any Region
	Makes the trackset play on any region.
	Please note that if none of anyreg, center, north, south, west, or east is present in a trackset, it will be treated as a "fallback", i.e only played if no other track meets the region criteria.
nsbr - No Switch Between Regions
	Does not switch tracks when crossing regions. When selected, will continue to play until hold.
```