Gets a monster from the catalogs.

If no argument is provided, instead generates a random monster according to the tables found in the *Zone Compendium 1: The Lair of the Saurians*.

## Usage

```
!monster [[game] <monster> [[-attack|-atk|-a] [number]] [-private|-p]]
!mon     [[game] <monster> [[-attack|-atk|-a] [number]] [-private|-p]]
```

| Argument | Description |
| :-- | :-- |
| `[game]` | Specifies the [[game\|Games]] you are using. Can be omitted. |
| `<monster>` | Specifies the name of the monster you want to fetch. |
| `[-attack\|-atk\|-a] [number]` | Specifies that you also want to roll an attack. If a number is added, the bot will use that value instead of rolling a random attack.<br>You can also type `<monster> [number]` instead of the `<monster> -a [number]`). |
| `-private\|-p` | Sends the message in a private DM. |

## Examples

* `!monster myz cannibal -p`
* `!mon myz automaton -a`
* `!mon alien xeno 6 -p`
* `!mon`

## See Also

* [[!attack]]
* [[!demon]] *(Forbidden Lands)*