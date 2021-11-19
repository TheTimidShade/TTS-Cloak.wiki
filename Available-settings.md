## Default settings
```sqf
tts_cloak_uniforms = ["U_O_CombatUniform_oucamo"];
tts_cloak_headgear = ["H_HelmetLeaderO_oucamo"];
tts_cloak_requireHolstered = true;
tts_cloak_decloakOnFired = true;
tts_cloak_playSounds = true;
tts_cloak_playVoice = true;
tts_cloak_useUI = true;
tts_cloak_useUIVehicle = true;
```
## Settings
### tts_cloak_uniforms/tts_cloak_headgear  
An array of uniform/headgear classnames. In order to cloak, a player unit must be wearing one of the uniforms/headgear in the array AND been granted the ability to cloak via `tts_cloak_fnc_giveCloak`. If the array contains the empty string (""), that piece of equipment is not required.  
e.g.
```sqf
// Defaults (CSAT uniform/helmet)
tts_cloak_uniforms = ["U_O_CombatUniform_oucamo"];
tts_cloak_headgear = ["H_HelmetLeaderO_oucamo"];
```
```sqf
// Don't require helmet
tts_cloak_uniforms = ["U_O_CombatUniform_oucamo"];
tts_cloak_headgear = [""];
```
```sqf
// Don't require uniform
tts_cloak_uniforms = [""];
tts_cloak_headgear = ["H_HelmetLeaderO_oucamo"];
```

### tts_cloak_requireHolstered
If this is true, the player must have all weapons holstered to activate the cloak so activating the 'Activate Cloak' action will holster the player's weapon. False means the player can have an active weapon while cloaked. Default value is true.

### tts_cloak_decloakOnFired
If this is true, the player will have their cloak deactivated when they fire their weapon or throw grenades. Default value is true.

### tts_cloak_playSounds
If this is true, cloak sounds will be played when cloaking, uncloaking and cloak overheating (same as uncloaking but cloak duration runs out). Default value is true.

### tts_cloak_playVoice
If this is true, the 'Cloak Activated' voice sound effect will play when activating the cloak. Default value is true.

### tts_cloak_useUI 
If this is true, an action will be available that shows/hides a small display in the bottom left corner which shows the cloak status and remaining duration or remaining cooldown. Default value is true.

### tts_cloak_useUIVehicle
If this is true, an action will be available that shows/hides a small display in the bottom left corner which shows the active camo status and remaining duration or remaining cooldown of the current vehicle. The action is only shown when in a vehicle that has active camouflage ability granted via `tts_cloak_fnc_giveVehicleCloak`. Default value is true.