Sets the bot's configuration for your server.

Only a member with administrator rights can use this command.

## Usage

```
!setconf <parameter> [new value]
```
If you omit the new value, it returns the current value.

| Argument | Description |
| :-- | :-- |
| `prefix [new prefix]` | Gets or sets the prefix for triggering the commands of the bot *(can be `?` or `>` or anything else)*. |
| `game [game code]` | Gets or sets the default [[game\|Games]] used *(for dice skins and critical injuries tables)*. |
| `lang [language code]` | Gets or sets the default language *(for translations)*.<br>There are no options currently (it's implemented for future updates). |

## Example

* `!setconf prefix` → Gets the bot's current prefix.
* `!setconf prefix ?` → Sets the bot's prefix to `?`.
* `!setconf prefix prefix` → Sets the bot's prefix to `prefix`. *D'Oh!*
* `!setconf game` → Gets the current value for the "game" parameter.
* `!setconf game t2k` → Sets the game to *Twilight 2000*.
* `!setconf game dtc` → Returns an error.

## See Also

* [[!prefix]]