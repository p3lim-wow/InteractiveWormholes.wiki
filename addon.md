### addon:Add(_callback_)

Adds a new callback that will be triggered when interacting with an NPC that has gossip options.  
The callback *must* return positively (`true`) whenever the map should be shown.

This is merely the event `GOSSIP_SHOW` with some pre-processing.

* `callback` - function that will be called when interacting with a gossip NPC _(function)_
   * signature:
      * `self` - the [addon](Addon) namespace

***

### addon:Remove(_callback_)

Adds a new callback that will be triggered when ending the interaction with an NPC that has gossip options.

This is merely the event `GOSSIP_CLOSED` with some pre-processing.

* `callback` - function that will be called when ending interaction with a gossip NPC _(function)_
   * signature:
      * `self` - the [addon](Addon) namespace

***

### addon:RemoveAll()

Removes all markers on the map.

***

### addon:NewMarker()

Creates and returns a new [Marker](Marker).

***

### addon:SetMapID(_mapID_)

Opens up the world map to the desired zone by map ID.

* `mapID` - the map ID of the zone to display _(integer)_

***

### addon:GetMapID()

Returns the map ID of the zone that should be displayed, if any.

***

### addon:IsActive()

Returns `true`/`false` if the map is rendering markers.

***

### addon:GetNPCID()

Returns the currently interacted NPC's ID.

***

### addon:GetMapName(_mapID_)

Returns the localized name for the given map by ID.

Just a shorthand for HereBeDragons' `GetLocalizedMap` method.

* `mapID` - the map ID of the zone to display _(integer)_

***

### addon:GetLines()

Returns a key/value pair table of all gossip options the currently interacted NPC has to offer.

The _key_ is the gossip option's index (used for [Marker:SetID()](Marker#setid)).  
The _value_ is the gossip option's raw text.

***

### addon:GetNumLines()

Returns the number of gossip options the currently interacted NPC has to offer.  

***

### addon:SelectGossipLine(_text_)

An alternative to [SelectGossipOption]() that selects the line by text instead of index.  
Returns true/false if the option exists and was clicked.

* `text` - Full or partial text of a gossip line.

***

### addon:SelectGossipIndex(_index_)

A wrapper for [SelectGossipOption]().

* `index` - Index of a gossip option.
