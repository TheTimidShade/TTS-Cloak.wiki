1. Download the script files via the green 'Code' button in the top right of the repository. Extract the ZIP file somewhere easily accessible.
2. Open your mission folder. You can do this from the 3den Editor using (Scenario > Open Scenario Folder).
3. Copy the 'scripts' folder into your mission folder.
4. If you do not already have an `init.sqf` file in your mission, copy it into your mission folder. If you already have one, copy the contents of my `init.sqf` into yours.
5. If you do not already have a `description.ext` file in your mission, copy it into your mission folder. If you already have one, copy the contents of my `description.ext` into yours. Any 'CfgSomething' classes need to be merged together into one.
e.g.
```cpp
// from TTS Cloak
class CfgFunctions
{
    #include "scripts\tts_cloak\cfgFunctions.hpp"
}
```
and
```cpp
// from TTS Beam Laser
class CfgFunctions
{
    #include "scripts\tts_beam\cfgFunctions.hpp"
}
```
should become
```cpp
// what CfgFunctions should look like when using both
class CfgFunctions
{
    #include "scripts\tts_cloak\cfgFunctions.hpp"
    #include "scripts\tts_beam\cfgFunctions.hpp"
}
```
6. If you do not already have a `stringtable.xml` file in your mission, copy it into your mission folder. If you already have one, copy everything EXCEPT THE FIRST LINE from my `stringtable.xml` into yours.
7. Set up the settings in your `init.sqf` file how you would like (more info on individual settings below)
8. Done! You can now grant a player unit the ability to cloak using 
```sqf
[unit, maxDuration, cooldown] spawn tts_cloak_fnc_giveCloak;
```
Vehicles can be given active camouflage using
```sqf
[vehicle, "uniqueString", maxDuration, cooldown] spawn tts_cloak_fnc_giveVehicleCloak;
```
Alternatively, if you are using Zeus Enhanced you can do this via Zeus modules.