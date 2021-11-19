### tts_cloak_fnc_giveCloak
Grants cloak ability to a player with the specified maximum cloak duration and cooldown period. Should be executed locally on the player.  
NOTE: This only effectively 'allows' the player to cloak, they still need the required equipment defined in `tts_cloak_uniforms` and `tts_cloak_headgear` in order for the cloak actions to be shown.
```
Parameters:  
  0: OBJECT - Player unit to grant cloak ability to.
  1: NUMBER (OPTIONAL) - Maximum duration in seconds player can remain cloaked before automatically uncloaking. Default: 30s 
  2: NUMBER (OPTIONAL) - Duration in seconds of cooldown period before cloak can be used again. Default: 60s 
Returns:  
  Nothing
```
Example:
```sqf
// init.sqf example (will grant all players the ability to cloak)
[player, 30, 60] spawn tts_cloak_fnc_giveCloak;

// another example to grant cloak via script
// remoteExec used to execute where '_playerUnit' is local
[_playerUnit, 30, 60] remoteExec ["tts_cloak_fnc_giveCloak", _playerUnit, false];
```

### tts_cloak_fnc_giveVehicleCloak
Grants active camouflage ability to a vehicle with the specified maximum cloak duration and cooldown period. Should be executed from the server. It is recommended to grant active camouflage ability at mission start since the creation of cameras required for the script can be disruptive to Zeus and spectator. The identifier is a string used to create the PIP texture surfaces referenced in the script, it can be anything but each camouflaged vehicle must have a different string for the texture to work correctly.
```
Parameters:  
  0: OBJECT - Vehicle to give active camouflage to.
  1: STRING - Unique identifier for PIP texture generation.
  1: NUMBER (OPTIONAL) - Maximum duration in seconds vehicle can remain cloaked before automatically uncloaking. Default: 120s
  2: NUMBER (OPTIONAL) - Duration in seconds of cooldown period before cloak can be used again. Default: 300s 
Returns:  
  Nothing
```
Example:
```sqf
[_myVehicle, "vehicle_cloak_1", 120, 300] spawn tts_cloak_fnc_giveVehicleCloak;
```

### tts_cloak_fnc_cloakAI
Despite the name this can be used to manually cloak a player or AI unit for a certain duration. If used on a player that has cloak ability, they will be able to manually disable it before the duration is over if they have been granted cloak ability. This is used by the 'Cloak Unit' ZEN module.
```
Parameters:  
  0: OBJECT - Unit to cloak  
  1: NUMBER (OPTIONAL) - Duration to cloak unit for in seconds. Default: 30s
Returns:  
  Nothing
```
Example:
```sqf
// remoteExec used to execute where '_unit' is local
[_unit, 30] remoteExec ["tts_cloak_fnc_cloakAI", _unit, false];
```

### tts_cloak_fnc_hasCloak
Tests if the given unit has the required equipment to cloak based on the `tts_cloak_uniforms` and `tts_cloak_headgear` arrays defined in `init.sqf`.
```
Parameters:  
  0: OBJECT - Unit to check for cloak equipment
Returns:  
  BOOL - True if unit has proper equipment, false if not
```
Example:
```sqf
private _canCloak = [_unit] call tts_cloak_fnc_hasCloak;
```

### tts_cloak_fnc_removeCloak
Removes cloak/active camouflage ability from the given unit/vehicle. If used on a unit cloaked via `tts_cloak_fnc_cloakAI` it will uncloak the unit.
```
Parameters:  
  0: OBJECT - Unit/vehicle to remove cloak/active camo from
Returns:  
  Nothing
```
Example:
```sqf
// remoteExec used to execute where '_unit' is local
[_unit] remoteExec ["tts_cloak_fnc_removeCloak", _unit, false];
```