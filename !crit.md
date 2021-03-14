Rolls for a random critical injury.

## Usage

```
!crit [game] [table] [number] [-private|-p]
!critalien|crita    [table] [number] [-private|-p]
!critfbl|critf      [table] [number] [-private|-p] [-lucky <rank>]
!critmyz|critm      [table] [number] [-private|-p]
!critcoriolis|critc [table] [number] [-private|-p]
```

| Argument | Description |
| :-- | :-- |
| `[game]` | Specifies the [[game\|Games]] you are using. Can be omitted if you set it with [[!setconf]]. *(Default is "myz".)* |
| `[table]` | Specifies the table you want from this game. See below for possible options. *(Default is "damage".)* |
| `[number]` | Specifies a fixed reference. |
| `-private\|-p` | Sends the result in a DM. |
| `-lucky\|-ly <rank>` | *Lucky* talent — On rank `1`, rolls twice and takes the lowest. On `2`, rolls twice and takes the lowest inverted. On `3`, takes the first critical injury (#11). |

## Available Critical Tables

### ☢️ Mutant: Year Zero

* `dmg` | `damage` – Critical injuries from damage
* `h` | `horror` – The *Forbidden Lands* Horror traumas, adapted for MYZ
* `nt` | `atypical` | `nontypical` – Critical injury for non-typical damage
* `p` | `pushed` – Critical injury for pushed damage (none)

### ⚔️ Forbidden Lands

* `sl` | `slash` – Critical injuries due to Slash wounds
* `bl` | `blunt` – Critical injuries due to Blunt force
* `st` | `stab` – Critical injuries due to Stab wounds
* `h` | `horror` – Horror traumas
* `nt` | `atypical` | `nontypical` – Critical injury for non-typical damage
* `p` | `pushed` – Critical injury for pushed damage (none)

### 👾 Alien RPG

* `dmg` | `damage` – Critical injuries from damage
* `s` | `synth` | `synthetic` – Critical injuries on Synthetics and Androids
* `x` | `xeno` – Critical injuries for Xenomorphs
* `m` | `mental` – Permanent mental traumas

### 🌟 Coriolis

* `dmg` | `damage` – Critical injuries from damage
* `nt` | `atypical` | `nontypical` – Critical injury for non-typical damage

### 🦋 Vaesen

* `dmg` | `damage` – Physical critical injuries.
* `m` | `mental` – Mental critical injuries.

## Examples

* `!crit` → Draws a random critical injury from the Damage table in the default game (*MYZ* or any other).
* `!crit fbl slash` or `!critf slash` → Draws a random critical injury from the Slash damage table in *Forbidden Lands*.
* `!crita 66` → Draws the 66<sup>th</sup> critical injury from the Damage table in *Alien RPG*. You're dead.