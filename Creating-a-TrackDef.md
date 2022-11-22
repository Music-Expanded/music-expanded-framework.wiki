# Description
TrackDef is a subclass of SongDef, so you can expect it to support all the same fields that SongDef does.

# Important fields
- `label` is used for the "Now Playing" feature and should be used to show information about the track's title.
- `vanillaLogic` is a boolean, used to decide if vanilla logic should be used when checking if the track is appropriate to play at the time. This is useful if you want to utilize `allowedSeasons` or other checks from the SongDef fields. If false, we assume the track is always appropriate.
- `cue` can be any of the cue enums. This is used by events and triggers that can play a cue'd track. For example, `MainMenu` cue is triggered on the main menu, and plays when the game starts. If you have multiple tracks with the `MainMenu` cue, one will be selected at random.
- `cueData` is a special field, used for specific cues, such as `HasNamedColonist` to specify what name. See the HasNamedColonist Example below
- `allowedBiomes` is a list field, similar to SongDef's `allowedSeasons`, which can take any BiomeDef, which'll allow the mod to play the track only when the map is one the specified biomes.

## Example
```xml
<MusicExpanded.TrackDef>
  <label>Glitterworld - Aurora Borealis</label>
  <defName>ME_Glitterworld_AuroraBorealis</defName>
  <clipPath>MusicExpanded/Glitterworld/Rim Glitterworld - Aurora Borealis</clipPath>
</MusicExpanded.TrackDef>
```

## HasNamedColonist Example
This TrackDef will play when you start a colony with a colonist named "Odeum"
```xml
<MusicExpanded.TrackDef>
  <label>Glitterworld - Odeum's Song</label>
  <defName>ME_Glitterworld_StartWithOdeum</defName>
  <clipPath>MusicExpanded/Glitterworld/Rim Glitterworld - [Secret Song] Start Colony With a Pawn Named Odeum</clipPath>
  <cue>HasColonistNamed</cue>
  <cueData>Odeum</cueData>
</MusicExpanded.TrackDef>
```