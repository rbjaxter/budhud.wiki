## Information

budhud uses #base to make editing item meters and counters easier, though this system may be confusing for those not familiar with it.

Item meters and counters are controlled in `../budhud/_budhud/resource/ui/` by every file starting with `huditemeffectmeter`.

## Item Meters
These are positioned so that primary meters are in the center with secondary meters appearing below and melees appearing above (except for scout drinks and melees, because they share the same file in the base game).
- `huditemeffectmeter_base_meters.res`: Contains all of primary values that are then modified by the files below
- `huditemeffectmeter_base_meters_pos1.res`: Melee weapon meters and some specific secondary weapons (scout) appear here
- `huditemeffectmeter_base_meters_pos2.res`: Primary weapon meters appear here
- `huditemeffectmeter_base_meters_pos3.res`: Secondary weapons and some specific melee weapons (scout) appear here

## Item Counters
These are positioned based on how often you're likely to see the counter.
- `huditemeffectmeter_base_counters.res`: Contains all of primary values that are then modified by the files below
- `huditemeffectmeter_base_counters_pos1.res`: Killstreak counter
- `huditemeffectmeter_base_counters_pos2.res`: Class-specific counters
- `huditemeffectmeter_base_counters_pos3.res`: MvM canteen / other

![Item Meter & Counter Positioning](https://user-images.githubusercontent.com/509599/113183856-5bf3d700-9209-11eb-9a97-fd076b645d0f.png)
![Where Meters & Counters Get Values From](https://user-images.githubusercontent.com/509599/135954952-79c47a20-0997-4ddf-8d5c-850146044afa.png)

***