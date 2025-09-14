Bases (both starter bases and user-made ones) are also stored though JSON files.

## Base configs have two types. One is a "blueprint" type and the other is not:
### Blueprint:
* Parsed per planet pack (PlanetSystem.cs)
* Will not be parsed if a non-blueprint base exists
* Once instantiated, it's treated the same as any other base
* Instances are saved as a non-blueprint
* Should be used for things like default bases (including the starter base)
### Non-blueprint:
* Parsed before planet packs (ActiveSave.cs)
* Stored in the save folder (won't parse if it's outside of the selected save)
* Should ideally never be used and instead be handled by the save system

Example of a base config. (In this case, it's the config for the default space center):
```json
{
    "configType": "Base",
    "parent": "Gnobe",
    "blueprint": true,
    "name": "Gnome Space Center",

    "position": [0,0,600176.0],
    "rotation": [90,0,0],

    "buildings": {
        "GSC_VAB": {
            "position": [0,0,0],
            "rotation": [0,0,0],
            "scale": [1,1,1],
            "destroyed": false,

            "additionalData": {},

            "attachedBuildings": {}
        }
    }
}
```

