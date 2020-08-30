Draws a random artifact from the MYZ rulebooks.

## Usage

```
!artifact [sources...]
!arto [sources...]
```

Available sources are (combine one or more):
* `myz` – Mutant: Year Zero (default if none are specified)
* `gla` – Mutant: GenLab Alpha
* `mek` – Mutant: Mechatron
* `ely` – Mutant: Elysium
* `astra` – Mutant: Ad Astra

Metaplot items are removed by default. Use `meta` to add them to the stack.<br>
Use `all` to pick from all book sources (including metaplot items).

## Examples

* `!artifact myz meta gla`<br>
* `!artifact mek`