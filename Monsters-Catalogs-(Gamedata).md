With the [[!monster]] and [[!attack]] commands, you can retrieve monster's details and signature attacks from the various corebooks.

The data is stored in Sebedius inside **Catalogs** `.csv` files in the `./gamedata` folder.

## Contribute

You can help expand Sebedius's Catalogs. Create a Google or Excel sheet following the syntax below, fulfill it with data and send it to me (or make a pull request on this git).

## Filename Syntax

```
Monsters catalog: ./gamedata/<game>/<game>-monsters-catalog.csv
Weapons catalog:  ./gamedata/<game>/<game>-weapons-catalog.csv
```
Replace `<game>` with one of the supported [[game's abbreviations|game]].

## Monsters Catalog Syntax

The table should contain several columns.

### MYZ & FBL

| id | strength | agility | wits | empathy | speed | hp | armor | skills | special | source | attacks |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mmyz-humanoid-cannibal | 5 | 4 | 3 | 2 | 1 | 5 | 0 | Fight 2\|Move 1 | {mutation} | myz | {wmyz-scrapspear}\|{wmyz-slingshot} |
mmyz-monster-airjellies | 6 |  |  |  | 1 | 6 | 1000\|fire:0\|explosive:0 |  | Swarm. See page 177 | myz | {entangle:(6):1:0:Every ~success decreases the Gear Bonus of the target item by one step. The attacks continue until the ~ are destroyed or the victims manage to escape.}
| mmyz-monster-zonespider | 5 |  |  |  | 1 | 5 | 3 | Fight 2\|Move 2 |  | myz | {bite:0:1:0:*Poison* — If the ~’s bite inflicts damage, the poison enters the victim’s body and causes one point of fatigue per turn until the victim is broken. A successful `HEAL` roll (modification −2 if attempting it on oneself) to suck the poison out will stop the process.} |

### Alien RPG

| id | speed | hp | armor | skills | special | source | attacks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| malien-xeno-bloodburster | 3 | 2 | 3\|fire:0 | Mobility 9\|Observation 6 | | alien | atk-xeno-bloodburster |
| malien-juvenileharvester | 1 | 4 | 4 | Mobility 4| | alien| {attack:4:1:0} |