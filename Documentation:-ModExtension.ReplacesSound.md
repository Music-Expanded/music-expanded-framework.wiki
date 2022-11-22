# Description
SoundDefs with this ModExtension, when used with a ThemeDef will replace vanilla sounds with the SoundDef defined. A common use for this is to replace the starting scenario's guitar twang. See the examples for more info.

# Fields
| Type | Field | Default | Description of Use
| - | - | - | -
| `List<SoundDef>` | `sounds` | | Used to denote that this specific SoundDef replaces one or more vanilla SoundDefs.

# Example
This SoundDef, when used in a ThemeDef will replace the game's `GameStartSting` sounddef,which is the guitar twang on a new scenario. It'll only replace that sound when this SoundDef is a part of a ThemeDef, and that ThemeDef is selected.
```xml
    <SoundDef>
        <defName>ExampleMod_StartSting</defName>
        <modExtensions><li Class="MusicExpanded.ModExtension.ReplacesSounds"><sounds><li>GameStartSting</li></sounds></li></modExtensions>
        <subSounds>
            <li>
                <onCamera>True</onCamera>      
                <grains>
                    <li Class="AudioGrain_Clip">
                        <clipPath>ExampleMod/StartSting</clipPath>
                    </li>
                </grains>      
                <volumeRange>100~100</volumeRange>
            </li>
        </subSounds>
    </SoundDef>
```