# Methods

### Hwn_Spell_Register
Register new spell.

| Param          | Description                                        |
|----------------|----------------------------------------------------|
| szName         | Name of the spell                                  |
| szCastCallback | Callback. Will be executed when player cast spell. |

### Hwn_Spell_GetCount
Get count of registered spells.

### Hwn_Spell_GetName
Get name of spell by spell handler

| Param  | Description               |
|--------|---------------------------|
| spell  | Spell handler.            |
| szName | Output array.             |
| maxlen | Max len of output string. |


***

# Utils

***

# Create your spell using magic ball entity.

### At first you should register your spell and save returned handler to the global variable

````````
#include <amxmodx>

#include <hwn>
#include <hwn_spell_utils>

new g_hSpell;

public plugin_init()
{
    register_plugin(PLUGIN, HWN_VERSION, AUTHOR);
    g_hSpell = Hwn_Spell_Register("Boo Spell", "OnCast");
}

public OnCast(id)
{
}

````````

### Now we implement cast handler

You can use hwn_spell_utils to spawn spellball entity.

````````
    new ent = UTIL_HwnSpawnPlayerSpellball(id, g_sprSpellball, EffectColor);
````````
