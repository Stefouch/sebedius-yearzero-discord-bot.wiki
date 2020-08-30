Draws a random mutation from the MYZ rulebooks.

## Usage

```
!drawmutation [sources...]
!drawmut [sources...]
```

Available sources are (combine one or more):
* `gla` – Mutant: Year Zero (default if none are specified)
* `zc2` – Mutant: GenLab Alpha
* `mek` – Mutant: Mechatron
* `ely` – Mutant: Elysium
* `astra` – Mutant: Ad Astra

Metaplot items are removed by default. Use `meta` to add them to the stack.
Use `all` to pick from all book sources (including metaplot items).

## Examples

* `!artifact myz meta gla`<br>
* `!artifact mek`