### Marker:Pin(_mapID, x, y[, showContinent][, showWorld]_)

Adds the Marker to the world map.

* `mapID`         - the map ID of the zone to display the Marker in _(integer)_
* `x`             - the x-axis coordinate to place the Marker _(float)_
* `y`             - the y-axis coordinate to place the Marker _(float)_
* `showContinent` - show the Marker on the relative Continent for the zone _(boolean)_
   * _optional, defaults to `false`_
* `showWorld`     - show the Marker on the World map _(boolean)_
   * _optional, defaults to `false`_

***

### Marker:SetTitle(_title_)

Sets the tooltip title shown when hovering the Marker.

* `title` - Any valid string _(string)_

***

### Marker:GetTitle()

Returns the tooltip title shown when hovering the Marker.

***

### Marker:SetDescription(_desc_)

Sets the tooltip text shown when hovering the Marker.

* `desc` - Any valid string _(string)_

***

### Marker:GetDescription()

Returns the tooltip text shown when hovering the Marker.

***

### Marker:SetNormalAtlas(_atlas_)

Sets the normal atlas texture displayed on the Marker.

* `atlas` - Any valid atlas name _(string)_

***

### Marker:SetHighlightAtlas(_atlas[, add]_)

Sets the atlas texture displayed when hovering the the Marker.

* `atlas` - Any valid atlas name _(string)_
* `add`   - Wether to use addative blending or not _(boolean)_
   * _optional, defaults to `false`_

***

### Marker:SetSize(_width[, height]_)

Sets the size of the Marker.

* `width`  - The width of the Marker (integer)
* `height` - The height of the Marker (integer)
   * _optional, uses the `width` if not defined_

***

### Marker:MarkQuest()

Calling this method will show a quest indicator on the Marker.

***

### Marker:SetSource(_Marker_, _showRoute_)

Sets the source Marker used to draw lines _from_.  
This is typically used for taxi-esque markers.

* `Marker` - The parent Marker to treat as a source _(Marker)_
* `showRoute` - Draw lines through all the source's sources

***

### Marker:GetSource()

Returns the source Marker, if any.

***

### Marker:DisableArrow()

Disables the bouncing arrow above the Marker.

***

### Marker:Disable()

Disables the Marker and desatures its texture/atlas.

***

### Marker:Enable()

Enables the Marker and re-saturates its texture/atlas.

***

### Marker:IsEnabled()

Returns `true` or `false` whether the Marker is enabled or not.

***

### Marker:SetID(_id_)

Sets the ID of the Marker, used to select the gossip option when the Marker is clicked.  
See [addon:GetLines()](Addon#getlines).

* `id` - The ID/index of a gossip options _(integer)_
