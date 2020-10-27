With the [[!attack]] command, you can retrieve a monster's signature attacks from the various corebooks.

The data is stored for Sebedius inside `;`-separated `.csv` tables in the `./gamedata/` folder.

# Contribute

You can help expand Sebedius with Signature Attacks. Create a Google or Excel sheet following the syntax below, fulfill it with data and send it to me (or make a pull request on this git).

# Filename Syntax

```
./gamedata/<game>/atk-<monsterName>.<lang>.csv
```
Replace `<game>` with one of the supported [[game's abbreviations|game]].<br>
Replace `<lang>` with the code for the language used in the file. English: `en`.

# Signature Attack Syntax

The table should contain several columns. Each column defines a "property" of the signature attack. Each line defines the properties of a single attack.

| Property | Type | Description |
| :-- | :-- | :-- |
| ref | Reference<br>or range of references | The die's result corresponding to the attack. Either a single digit, or a range with two digits separated by `-`. |
| name | String | Short name of the attack, in UPPERCASE. |
| base | Number | Quantity of (Skill) dice rolled for the attack.<br>**Fixed Value:** Use `(base)` in parentheses to set a fixed value of dice not increased by the monster's stats. |
| damage | Number | Quantity of damage dealt by the attack.<br>**Fixed Value:** Use `(damage)` in parentheses to set a fixed value of damage not increased by stunts. |
| range | Number | [[Range\|Ranges]] of the attack.<br>**Range Prefixes:**<br>• `c` → Forces close-combat. *E.g. `c1`*<br>• `r` → Forces ranged-combat. *E.g. `r0`* |
| crit | Number<br>or Boolean | `X`: Gets the X<sup>th</sup> critical injury.<br>`true`: Draws a random critical injury. |
| effect | Text | Effect of the attack, in plain text.<br>**Auto Replace:**<br>• `~` → Monster's name<br>• `~success` → Success symbol<br>• `\n` – Carriage return |

## Notes

* An attack with a name of `{REROLL}` and no other property will trigger a reroll if the die got that reference.
* If an attack don't use a property, don't put a value of `0`. Left it empty instead.