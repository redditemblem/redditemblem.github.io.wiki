[[ Example Team "Characters" sheet ]](https://docs.google.com/spreadsheets/d/10OGJGY4RcLemNcdoGVTrwoc6qJQyv5ONMK09VUyFptc/edit#gid=0)

### Table of Contents
* [Required Fields](#Required-Fields)
  * [Name](#Name)
  * [Sprite](#Sprite)
  * [Class](#Class)
  * [Coordinates](#Coordinates)
  * [Experience](#Experience)
  * [Affiliation](#Affiliation)
  * [Base Stat(s)](#Base-Stats)
* [Optional Fields](#Optional-Fields)
  * [Description](#Description)
  * [Has Moved](#Has-Moved)

## Required Fields
### Name
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The name of the unit. |

### Sprite
|   |   |
|---|---|
| **Accepted Values** | image URL (ex. https://www.example.com/sprite.png) |
| **Description** | The full URL of the unit's map sprite. |
| **Notes** | All major image formats are supported (JPEG, PNG, GIF). |
 
### Class
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The name of the unit's class. |
| **Requirements** | Must match a value in the [Name field of the Classes sheet]. |

### Coordinates
|   |   |
|---|---|
| **Accepted Values** | blank _OR_ <x,y> formatted coordinate pair|
| **Description** | The <x,y> location the unit will be rendered on the map. If left blank, the unit will not be rendered on the map and marked as Hidden in the units list. |

### Experience
|   |   |
|---|---|
| **Accepted Values** | number |
| **Description** |  |

### Affiliation
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | The group that a unit belongs to. (Ex. Heroes/Villains/Allies) |
| **Requirements** | Must match a value in the [Name field of the Affiliations sheet]. |

### Base Stat(s)
|   |   |
|---|---|
| **Accepted Values** | number |
| **Description** | The base stat values for the unit (Ex. Str/Mag/Spd) _excluding_ all modifiers from skills, weapons, buffs, etc. |
| **Notes** | One cell per each system stat required. Non-standard stats (Ex. Con) are supported for unique systems. |

## Optional Fields

### Description
|   |   |
|---|---|
| **Accepted Values** | text |
| **Description** | Any text information about a unit you wish to have displayed, like a short backstory or personality snippet. |
| **Notes** | Can be mapped to multiple cells. |

### Has Moved
|   |   |
|---|---|
| **Accepted Values** | "No", "Yes" |
| **Description** | When "No", the unit will display as normal on the map. When "Yes", the unit will be rendered in grayscale. |