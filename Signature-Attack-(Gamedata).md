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
| ref | Reference<br>or range of references | Th die's result corresponding to the attack. Either a single digit, or a range with two digits separated by `-`. |
| name | String | Short name of the attack, in UPPERCASE. |
| base | Number | Quantity of (Skill) dice rolled for the attack. |
| damage | Number | Quantity of damage dealt by the attack. |
| range | Number | [[Range\|Ranges]] of the attack. |
| crit | Number<br>or Boolean | `X`: Gets the X<sup>th</sup> critical injury.<br>`true`: Draws a random critical injury. |
| effect | Text | Effect of the attack, in plain text. |

## Notes

* If an attack don't use a property, don't put a value of `0`. Left it empty instead.