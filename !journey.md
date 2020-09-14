Performs a *Forbidden Lands* Journey.

## Usage

The command is invoked with `!journey` or `!jou`.

The command has two subcommands:

* `create` – Creates a Journey (basic).
* `mishap` – Draws a random Journey mishap.

### Cooldown

The command has a cooldown of **1** minute.

## Create

```
!journey create  [arguments...] [title]
!journey c       [arguments...] [title]
!journey -create [arguments...] [title]
!journey -c      [arguments...] [title]
```

| Argument | Description |
| :-- | :-- |
| `-quarter\|-q\|\|-d`<br />`-quarterday\|-qd`<br />`<label>` | Defines the current **Quarter of Day**.<br />Available labels are:<br />• `MORNING`<br />• `DAY` *(default)*<br />• `EVENING`<br />• `NIGHT` |
| `-season\|-s <label>` | Defines the current **Season**.<br />Available labels are:<br />• `SPRING` *(default)*<br />• `SUMMER`<br />• `AUTUMN`<br />• `WINTER` |
| `-terrain\|-t <label>` | Defines the current **Terrain** type.<br />Available labels are:<br />• `PLAINS` *(default)*, `FOREST`, `DARKFOREST`<br />• `HILLS`, `MONTAINS`, `HIGHMOUNTAINS`<br />• `LAKE`, `RIVER`<br />• `MARSHLANDS`, `QUAGMIRE`<br />• `RUINS` |

## Mishap

```
!journey mishap  [activity] [title]
!journey m       [activity] [title]
!journey -mishap [activity] [title]
!journey -m      [activity] [title]
```

Possible activities that have Mishaps:
* Lead The Way: `leadtheway`
* Make Camp: `makecamp`
* Forage: `forage`
* Hunt: `hunt`
* Fish: `fish`
* Sea Travel: `seatravel`

## Other Arguments

These arguments are common to both subcommands.

| Argument | Description |
| :-- | :-- |
| `-lang\|-language\|-lng <language_code>` | Uses a different language. See [[!setconf]] for available options. |

All other unrecognized words are merged and turned into a custom title for the journey.

## Examples

* `!journey` – Nothing happens. A subcommand must be used.
* `!journey create -d evening -s summer -t hills` – A journey into hills at evening during the Summer.
* `!jou c -d night -t forest` – A journey into forest at night during the Spring.
* `!journey mishap` – Starts a menu to choose an activity.
* `!jou m hunt` – Draws a random Hunting Mishap.
* `!jou m leadtheway` – Draws a random Leading the Way Mishap.