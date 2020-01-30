# Units
### Table of Contents
* [Required Fields](#Required-Fields)
  * [Name](#Name)
  * [Sprite URL](#Sprite-URL)
  * [Class](#Class)
  * [Coordinates](#Coordinates)
  * [Experience](#Experience)
  * [Affiliation](#Affiliation)
  * [Stat(s)](#Stats)
* [Optional Fields](#Optional-Fields)
  * [Description](#Description)
  * [Has Moved](#Has-Moved)

### Required Fields
#### Name
_Accepted Values: text_

The name of the unit.

#### Sprite URL
_Accepted Values: image URL (ex. https://www.example.com/sprite.png)_

The full URL of the unit's map sprite. All major image formats are supported (JPEG, PNG, GIF).

#### Class
_Accepted Values: text_

The name of the unit's class. Must match a value in the [Name field of the Classes sheet].

#### Coordinates
_Accepted Values: blank, <x,y> formatted coordinate pair_

The <x,y> location the unit will be rendered on the map. If left blank, the unit will not be rendered.

#### Experience
_Accepted Values: number_

#### Affiliation
_Accepted Values: text_

The group that a unit belongs to. (Ex. Heroes/Villains/Allies) Must match a value in the [Name field of the Affiliations sheet].

#### Stat(s)
_Accepted Values: number_

The stat values for the unit. (Ex. Str/Mag/Spd) Can be mapped to multiple cells. Non-standard values are supported for unique systems.

### Optional Fields

#### Description
_Accepted Values: text_

Any text information about a unit you wish to have displayed. (Ex. short backstory or personality snippets) Can be mapped to multiple cells.

#### Has Moved
_Accepted Values: "No", "Yes"_

When "No", the unit will display as normal on the map. When "Yes", the unit will be rendered in grayscale. Useful for tracking which turns have been processed.