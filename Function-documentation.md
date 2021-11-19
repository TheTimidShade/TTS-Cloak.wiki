### tts_cloak_fnc_cloakAI
Despite the name this can be used to manually cloak a player or AI unit for a certain duration. If used on a player that has cloak ability, they will be able to disable it before the duration is over. This is used by the 'Cloak Unit' ZEN module.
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