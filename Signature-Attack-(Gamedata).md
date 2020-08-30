With the [[!attack]] command, you can retrieve a monster's signature attacks from the various corebooks.

The data is stored for Sebedius inside `;`-separated `.csv` tables in the `./gamedata` folder.

# Contribute

You can help expand Sebedius with Signature Attacks. Create a Google or Excel sheet following the syntax below, fulfill it with data and send it to me (or make a pull request on this git).

# Filename Syntax

```
./gamedata/<game>/atk-<monsterName>.csv
```
Replace `<game>` with one of the supported [[game's abbreviations|game]].

# Signature Attack Syntax

The table should contain several columns. Each column defines a "property" of the signature attack. Each line defines the properties of a single attack.

| Property | Type | Description |
| :-- | :-- | :-- |
| id | String | The unique identification string for the weapon. Syntax is `w<game>-name`. |
| grip | Number | Number of hands needed to use the weapon.<br>`1`: one-handed weapon<br>`2`: two-handed weapon<br>`-1`: mounted weapon (can't be carried) |
| bonus | Number | Weapon's bonus. |
| damage | Number | Weapon's damage. |
| range | Number | Weapon's [[range\|ranges]]. |
| ranged | Boolean | Whether the weapon is ranged or not. Allowed values: `true` or `false`. |
| features | Keyword(s) | Weapon's features. Multiple keywords are separated with a `\|` horizontal bar character. Allowed keywords are: `armor piercing N`, `artifact`, `barrels N`, `blast power N`, `clip`, `energy`, `explosive`, `fire`, `fullauto`, `gyrojet`, `heavy`, `juryrigged`, `mounted`, `light`, `rot` and `tiny`. *(Replace N with a number.)* |
| special | Text | Any additional special features. Plain text. |
| source | Keyword | Source of the weapon (which defines its dice mechanics). See [[game's abbreviations\|game]]. |