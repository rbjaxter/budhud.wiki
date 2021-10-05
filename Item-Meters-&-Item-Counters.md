## Information

budhud uses #base to make editing item meters and counters easier, though this system may be confusing for those not familiar with it.

Item meters and counters are controlled in `budhud\_budhud\resource\ui\` by every file starting with `huditemeffectmeter`.

## Item Meters
These are positioned so that primary meters are in the center with secondary meters appearing below and melees appearing above. There is currently an inconsistency with the scout-specific weapons (drinks, melees).
- `huditemeffectmeter_base_meters.res`: Contains all of primary values that are then modified by the files below
- `huditemeffectmeter_base_meters_pos1.res`: Melee weapon meters and some specific secondary weapons (scout) appear here
- `huditemeffectmeter_base_meters_pos2.res`: Primary weapon meters appear here
- `huditemeffectmeter_base_meters_pos3.res`: Secondary weapons and some specific melee weapons (scout) appear here

|	This item's position ...	|	... is normally controlled in ...	|	... is actually controlled by ...	|	... and any missing values are pulled from ...	|
|	----------:	|	:----------:	|	:----------:	|	:----------:	|
|	Scout - Flying Guillotine	|	huditemeffectmeter_cleaver	|	huditemeffectmeter_base_meters_pos1	|	huditemeffectmeter_base_meters	|
|	Spy - Sapper (MvM)	|	huditemeffectmeter_sapper	|	huditemeffectmeter_base_meters_pos1	|	huditemeffectmeter_base_meters	|
|	Scout - Bonk! Atomic Punch, Crit-a-Cola, Mad Milk	|	huditemeffectmeter_scout	|	huditemeffectmeter_base_meters_pos1	|	huditemeffectmeter_base_meters	|
|	MvM - Medic shield	|	huditemeffectmeter_scout	|	huditemeffectmeter_base_meters_pos1	|	huditemeffectmeter_base_meters	|
|		|		|		|		|
|	Heavy - (MvM) Push-back upgrade	|	huditemeffectmeter_heavy	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Halloween cart minigame	|	huditemeffectmeter_kartcharge	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Soldier - Cow Mangler 5000	|	huditemeffectmeter_particlecannon	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Engineer - Pomson 6000	|	huditemeffectmeter_pomson	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Pyro - Phlogistinator	|	huditemeffectmeter_pyro	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Sniper - Hitman's Heatmaker	|	huditemeffectmeter_sniperfocus	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Scout - Baby Face's Blaster, Soda Popper	|	huditemeffectmeter_sodapopper	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|	Spy - Spycicle	|	huditemeffectmeter_spyknife	|	huditemeffectmeter_base_meters_pos2	|	huditemeffectmeter_base_meters	|
|		|		|		|		|
|	Scout - Sandman, Wrap Assassin	|	huditemeffectmeter	|	huditemeffectmeter_base_meters_pos3	|	huditemeffectmeter_base_meters	|
|	Soldier - Buff Banner, Battalion's Backup, Concheror	|	huditemeffectmeter	|	huditemeffectmeter_base_meters_pos3	|	huditemeffectmeter_base_meters	|
|	Heavy - Sandvich, Buffalo Steak Sandvich	|	huditemeffectmeter	|	huditemeffectmeter_base_meters_pos3	|	huditemeffectmeter_base_meters	|
|	Sniper - Jarate	|	huditemeffectmeter	|	huditemeffectmeter_base_meters_pos3	|	huditemeffectmeter_base_meters	|
|	Spy - Invis Watch, Clock and Dagger, Dead Ringer	|	huditemeffectmeter	|	huditemeffectmeter_base_meters_pos3	|	huditemeffectmeter_base_meters	|
|	Soldier - Righteous Bison	|	huditemeffectmeter_raygun	|		|	huditemeffectmeter_base_meters	|
|		|		|		|		|
|	Pyro - Thermal Thruster	|	hudrocketpack	|	huditemeffectmeter_base_meters_pos3_2bars	|	huditemeffectmeter_base_meters	|

## Item Counters
These are positioned based on how often you're likely to see the counter.
- `huditemeffectmeter_base_counters.res`: Contains all of primary values that are then modified by the files below
- `huditemeffectmeter_base_counters_pos1.res`: Killstreak counter
- `huditemeffectmeter_base_counters_pos2.res`: Class-specific counters
- `huditemeffectmeter_base_counters_pos3.res`: MvM canteen / other

![Item Meters & Counters](https://user-images.githubusercontent.com/509599/113183856-5bf3d700-9209-11eb-9a97-fd076b645d0f.png)

***