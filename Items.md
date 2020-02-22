[[ Example Team "Items" sheet ]](https://docs.google.com/spreadsheets/d/10OGJGY4RcLemNcdoGVTrwoc6qJQyv5ONMK09VUyFptc/edit#gid=376599160)

### Table of Contents
* [Required Fields](#Required-Fields)
  * [Name](#Name)
  * [Category](#Category)
  * [Rank](#Rank)
  * [Utilized Stat](#Utilized-Stat)
  * [Deals Damage](#Deals-Damage)
  * [Uses](#Uses)
  * [Minimum Range](#Minimum-Range)
  * [Maximum Range](#Maximum-Range)
* [Optional Fields](#Optional-Fields)
  * [Sprite](#Sprite)
  * [Text Fields](#Text-Fields)
  

## Required Fields
### Name
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The name of the item. |

### Category
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The category of the item. (Ex. Sword, Lance, Staff, Consumable, etc.) |

### Rank
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The minimum weapon rank required for a unit to equip this item. (Ex. A, E) |

### Utilized Stat
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The unit stat that the item uses to perform calculations. (Ex. Str, Mag) See [Calculating Item Ranges](#Calculating-Item-Ranges) for further information. |


### Deals Damage
|   |   |
|---|---|
| **Accepted Values** | "No", "Yes" |
| **Description** | When "No", the item will be classified as a utility item or consumable. When "Yes", the item will be classified as an attacking item. See [Calculating Item Ranges](#Calculating-Item-Ranges) for further information. |

### Uses
|   |   |
|---|---|
| **Accepted Values** | number |
| **Description** | The maximum number of uses that a single item of this type has. For consumables with a single use OR items with infinite uses, this value should be 0. |

### Minimum Range
|   |   |
|---|---|
| **Accepted Values** | number |
| **Description** | The minimum tile range of the item. For items with no range, this value should be 0. |

### Maximum Range
|   |   |
|---|---|
| **Accepted Values** | number |
| **Description** | The maximum tile range of the item. For items with no range, this value should be 0. |

## Optional Fields
### Sprite
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The URL for the item's sprite image.|
| **Notes** | The maximum display size is 24 x 24 pixels. |

### Text Fields
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | Any text information about an item you wish to have displayed, like functionality information or physical descriptions. |
| **Notes** | Can be mapped to multiple cells. |

## Calculating Item Ranges
There are two categories of items and item ranges. **Attacking** items have a red range on the map, while **utility** items have a green range. Both attack and utility ranges for a unit are calculated using the *smallest* [Minimum Range](#Minimum-Range) value and _greatest_ [Maximum Range](#Maximum-Range) value from _all_ items of each respective category contained in the unit's inventory.

* The API recognizes an item as an **attacking** item when there is a value in the [Utilized Stat](#Utilized-Stat) column and the [Deals Damage](#Deals-Damage) column is set to "Yes".
* The API recognizes an item as an **utility** item when there is a value in the [Utilized Stat](#Utilized-Stat) column and the [Deals Damage](#Deals-Damage) column is set to "No".
* Items with a blank [Utilized Stat](#Utilized-Stat) column will not be considered for unit range calculations, regardless of whether or not they have a minimum/maximum range value set.