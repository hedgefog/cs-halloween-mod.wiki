|          Classname         |                                             Description                                             |
|:--------------------------:|:---------------------------------------------------------------------------------------------------:|
| ce_spawner                 | Spawner of custom entities. Using for spawn hwn_item_pumpkin.                                       |
| hwn_boss_target            | Boss spawner.                                                                                       |
| hwn_gift_target            | Gift spawner.                                                                                       |
| hwn_item_pumpkin           | Pumpkin item for collector gamemode.                                                                |
| hwn_item_spellbook         | Spellbook item. Give random spell after pickup.                                                     |
| hwn_npc_ghost              | Ghost npc. Can't be killed by weapon.                                                               |
| hwn_npc_skeleton           | Skeleton NPC. Spawn two small skeletons after death.                                                |
| hwn_npc_hhh                | Headless Horseless Horsemann NPC. Using as boss.                                                    |
| hwn_bucket                 | Bucket for collector gamemode. Using as depository for team pumpkins. Should contains 'team' param. |
| hwn_ambient                | Random ambient sound emitter.                                                                       |
| hwn_prop_explosive_pumpkin | Explosive pumpkin. Explode and damage player in radius after hit.                                   |
| hwn_prop_jackolantern      | Jack'o'Lantern prop. Using as decoration.                                                           |
| hwn_prop_vortex            | Large vortex. Not solid. Using as decoration.                                                       |
| hwn_event_handler          | Handle mod events and activate target.                                                              |

### ce_spawner

|  Param  |                        Description                       |
|:-------:|:--------------------------------------------------------:|
| ce_name | name of entity to spawn (string).                        |
| delay   | delay before spawn (0.0 - spawn once per round) (float). |
| impulse | Max drop velocity for entity after spawn. (float).       |

### hwn_event_handler

#### Params

|  Param  |       Description      |
|:----------:|:-------------------:|
| targetname | event name.         |
| target     | target to activate. |


#### Events


|        Event     |          Description           |
|:----------------:|:------------------------------:|
| new_round        | New round.                     |
| round_start      | Round start.                   |
| round_end        | Round end.                     |
| boss_spawn       | Boss spawned.                  |
| boss_remove      | Boss entity removed.           |
| boss_kill        | Boss killed.                   |
| boss_escape      | Boss escaped.                  |
| boss_teleport    | Boss teleport to spawn.        |
| boss_winner      | For each boss winner.          |
| teampoints_team1 | Terrorist team collect point.  |
| teampoints_team2 | CT team collect point.         |
| playerpoints     | Player collect point.          |
| spell_cast       | Player cast spell.             |
