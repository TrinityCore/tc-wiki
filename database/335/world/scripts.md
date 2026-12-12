---
title: '*_scripts'
description: ''
tags: ''
published: true
editor: markdown
date: 2026-01-12T22:49:57.955Z
dateCreated: 2023-07-09T16:57:16.125Z
---

# Tables: \*_scripts
This table format is used for 2 different tables to control possible scripts activated by different actions:
* **[event_scripts](../world/event_scripts)**: Holds scripts activated whenever an event is activated, be it by an object or as the spell effect SPELL_EFFECT_SEND_EVENT (61).
* **[waypoint_scripts](../world/waypoint_scripts)**: Holds scripts used in the waypoint_data table.

> Note: An entry in this table may have more than one row as a script may do more than just one action. Also each action the script may make can have a separate delay attached to it. In that case, the core will activate the appropriate action after the correct delay.
{.is-info}

## Structure

| Field | Type | Attributes | Key | Null | Default | Extra | Comment |
| --- | --- | --- | :---: | :---: | --- | --- | --- |
| [id](#id-alt) | mediumint | unsigned |  | NO | 0 |  |  |
| [delay](#delay) | int | unsigned |  | NO | 0 |  |  |
| [command](#command) | mediumint | unsigned |  | NO | 0 |  |  |
| [datalong](#command) | mediumint | unsigned |  | NO | 0 |  |  |
| [datalong2](#command) | int | unsigned |  | NO | 0 |  |  |
| [dataint](#command) | int | signed |  | NO | 0 |  |  |
| [x](#command) | float |  |  | NO | 0 |  |  |
| [y](#command) | float |  |  | NO | 0 |  |  |
| [z](#command) | float |  |  | NO | 0 |  |  |
| [o](#command) | float |  |  | NO | 0 |  |  |
| [guid](#guid) <sup>\[1]</sup> | int | signed | PRI | NO | 0 |  | Acts as primary key and is set automatically using the GM command 'wp event add' |
| [Comment](#comment) | varchar(255) |  |  | NO | '' |  |  |

<sup>1</sup> present in waypoint_scripts table only.
&nbsp;
## Description of fields

### id {#id-alt}
* `spell_scripts`: [Spell ID](/files/DBC/335/spell#id-alt)
* `waypoint_scripts`: [waypoint_data.action](../world/waypoint_data#action-alt)
* `event_scripts`: an event ID. There doesn't exist currently a full list of events. In any case, the event IDs are taken directly from gameobject WDB data or spell effect data. If both a gameobject and a spell activate the same event, the IDs will match.
&nbsp;

### delay
Delay in seconds before this current step of the script activates. 0 = instant.
&nbsp;

### command
The type of action performed by the script after **delay** has passed. The value of this field affects what other fields also need to be set.

::: details TALK (0)
Creature say/whisper/yell/textemote.

* **datalong**:
[ChatType](https://github.com/TrinityCore/TrinityCore/blob/3.3.5/src/server/game/Globals/ObjectMgr.h#L135-L145)
* **datalong2**:
Talk source:
  * 0: creature
  * 1: player
* **dataint**:
[broadcast_text id](../world/broadcast_text#id-alt)
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details EMOTE (1)
Play emote on creature.

* **datalong**:
[Emote ID](/files/DBC/335/emotes#id-alt)
* **datalong2**:
Play emote as:
  * 0: oneshot
  * 1: state
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details FIELD_SET (2)
Change the value at an index for the player.

* **datalong**:
Field index
* **datalong2**:
Value to be set
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details MOVE_TO (3)
Relocate creature to a destination.

* **datalong**:
0
* **datalong2**:
Time for movement (in seconds?)
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
Destination
:::

::: details FLAG_SET (4)
Turns on bits on a flag field at an index for the player.

* **datalong**:
Field index
* **datalong2**:
Bitmask to be set
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details FLAG_REMOVE (5)
Turns off bits on a flag field at an index for the player.

* **datalong**:
Field index
* **datalong2**:
Bitmask to be unset
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details TELEPORT_TO (6)
Teleports the player to a location.

* **datalong**:
Destination [Map ID](/files/DBC/335/map#id-alt)
* **datalong2**:
Target:
  * 0: player
  * 1: creature
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
Destination

:::

::: details QUEST_EXPLORED (7)
Satisfies the explore requirement for a quest.

* **datalong**:
[Quest ID](../world/quest_template#id-alt) to satisfy
* **datalong2**:
Minimum distance to target to satisfy (minimum: 5 m)
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details KILL_CREDIT (8)
Gives kill credit to the player.

* **datalong**:
[Creature entry](../world/creature_template#entry) to credit
* **datalong2**:
Granted to:
  * 0: player
  * 1: player and his party
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details RESPAWN_GAMEOBJECT (9)
Spawns a despawned gameobject.

* **datalong**:
[Object GUID](../world/gameobject#guid) to spawn
* **datalong2**:
Despawn delay in seconds (minimum: 5 s)
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details TEMP_SUMMON_CREATURE (10)
Temporarily summons a creature.

* **datalong**:
[Creature entry](../world/creature_template#entry) to spawn
* **datalong2**:
Despawn delay in seconds
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
Destination

:::

::: details OPEN_DOOR (11)
Opens a door gameobject (type 0).

* **datalong**:
[Object GUID](../world/gameobject#guid) to open
* **datalong2**:
Reset delay in milliseconds (minimum: 15000 ms)
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details CLOSE_DOOR (12)
Closes a door gameobject (type 0).

* **datalong**:
[Object GUID](../world/gameobject#guid) to close
* **datalong2**:
Reset delay in milliseconds (minimum: 15000 ms)
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details ACTIVATE_OBJECT (13)
Activates an object.

* **datalong**:
0
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details REMOVE_AURA (14)
Removes an aura due to a spell.

* **datalong**:
[Spell ID](/files/DBC/335/spell#id-alt) to remove
* **datalong2**:
Remove from:
  * 0: target
  * 1: source
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details CAST_SPELL (15)
Casts a spell.

* **datalong**:
[Spell ID](/files/DBC/335/spell#id-alt) to cast
* **datalong2**:
  * 0: source to target
  * 1: source to source (self cast)
  * 2: target to target
  * 3: target to source (cast back)
  * 4: [creature entry](../world/creature_template#entry) from **dataint**
* **dataint**:
Cast type:
  * **datalong2** < 4:
    * 0: normal cast
    * 1: triggered cast
  * **datalong2** = 4:
    * **dataint** > 0: [creature entry](../world/creature_template#entry)
    * **dataint** < 0: [creature entry](../world/creature_template#entry) + triggered cast
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details PLAY_SOUND (16)
Plays a sound.

* **datalong**:
[SoundEntry ID](/files/DBC/335/soundentries#id-alt) to play
* **datalong2**:
  * 0x1: play to everyone instead of player
  * 0x2: play with distance falloff
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details CREATE_ITEM (17)
Creates a specified amount of items for the player.

* **datalong**:
[Item entry](../world/item_template#entry) to create
* **datalong2**:
Amount
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details DESPAWN_SELF (18)
Forces the unit to despawn.

* **datalong**:
Despawn delay (in seconds?)
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details LOAD_PATH (20)
Loads a path to the unit, then starts waypoint movement.

* **datalong**:
Waypoint [path ID](../world/waypoint_data#id-alt) to load
* **datalong2**:
Repeatable:
  * 0: no
  * 1: yes
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details CALLSCRIPT_TO_UNIT (21)
Calls a script from one of the \*_scripts tables with the given unit as source.

* **datalong**:
[Creature GUID](../world/creature#guid) to load script on
* **datalong2**:
Script **id**
* **dataint**:
Source:
  * 1:`event_scripts` table
  * 2:`waypoint_scripts` table
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details KILL (22)
Changes the creature state to dead and optionally removes its corpse.

* **datalong**:
0
* **datalong2**:
0
* **dataint**:
  * 0: leave corpse
  * 1: despawn corpse
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details ORIENTATION (30)
Changes the unit's orientation. Used in waypoint scripts.

* **datalong**:
Face:
  * 0: **o** value
  * 1: target
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
0, 0, 0, **o** (0 &ndash; 2π)

:::

::: details EQUIP (31)
Sets creature equipment.

* **datalong**:
ID from [creature_equip_template](../world/creature_equip_template#id-alt)
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details MODEL (32)
Sets creature model.

* **datalong**:
[CreatureDisplayInfo ID](/files/DBC/335/creaturedisplayinfo#id-alt)
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details CLOSE_GOSSIP (33)
Closes the gossip window. This command is only used for Gossip Scripts.

* **datalong**:
0
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details PLAYMOVIE (34)
Plays a movie.

* **datalong**:
[Movie ID](/files/DBC/335/movie#id-alt) to play
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details MOVEMENT (35)
Updates creature movement.

* **datalong**:
MOTION_TYPE:
  * 1: RANDOM
  * 2: WAYPOINT
* **datalong2**:
Distance in metres for RANDOM_MOTION_TYPE
* **dataint**:
[Path ID](../world/waypoint_data#id-alt) for WAYPOINT_MOTION_TYPE
* [**World Position**](/how-to/worldposition)
&ndash;

:::

::: details PLAY_ANIMKIT (36)
(NOT ON 3.3.5A, DON'T REUSE)

* **datalong**:
0
* **datalong2**:
0
* **dataint**:
0
* [**World Position**](/how-to/worldposition)
&ndash;

:::

### guid
Acts as primary key for waypoint_scripts. It is set automatically using the GM command `.wp event add`.
> Note: only present in [waypoint_scripts](../world/waypoint_scripts)
{.is-info}

&nbsp;

### Comment
This field is for any comment you want to make. It is arbitrary text.
&nbsp;
