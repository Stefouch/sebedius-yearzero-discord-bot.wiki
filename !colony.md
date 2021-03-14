Generates a **colonized** planet for the *Alien RPG*.

## Usage

```
!colony [name] [-type <planet_type>] [-location <core|arm>] [-uncolonized]
!colo   [name] [-type <planet_type>] [-location <core|arm>] [-uncolonized]
```

| Argument | Description |
| :-- | :-- |
| `[name]` | Specifies a custom colony name. |
| `-type\|-t\|-planettype\|-planet-type <planet_type>` | Specifies the planet type (default is "rocky"). Choices are `rocky`, `icy`, `gasgiant`, `gasgiant-moon` and `asteroid-belt`. |
| `-location\|-l\|-loc <core\|arm>` | Specifies if the colony belongs to the independent `core` system colonies or the american or anglo-japanese `arm`. |
| `-uncolonized\|-uc\|-uncol` | Specifies if the planet is uncolonized. This is the same as just typing [[!planet]]. |

## Examples

* `!colony -type icy -location arm`
* `!colo -t gasgiant -l core`

## See Also

* [[!planet]] *(Alien RPG)*
* [[!star]] *(Alien RPG)*