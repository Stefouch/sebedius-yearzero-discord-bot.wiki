Generates a **colonized** planet for the *Alien RPG*.

## Usage

```
!colony [-type <planet_type>] [-location <core|arm>]
!colo   [-type <planet_type>] [-location <core|arm>]
```

| Argument | Description |
| :-- | :-- |
| `-type\|-t\|-planettype\|-planet-type <planet_type>` | Specifies the planet type (default is "rocky"). Choices are `rocky`, `icy`, `gasgiant`, `gasgiant-moon` and `asteroid-belt`. |
| `-location\|-l\|-loc <core\|arm>` | Specifies if the colony belongs to the independent `core` system colonies or the american or anglo-japanese `arm`. |

## Examples

* `!colony -type icy -location arm`
* `!colo -t gasgiant -l core`

## See Also

* [[!planet]] *(Alien RPG)*
* [[!star]] *(Alien RPG)*