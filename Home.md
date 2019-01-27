This is the contributor's guide/notes for Interactive Wormholes.

If you intend to create a new module, please fork the addon and create a new Pull Request when you're ready for it to be reviewed.  
Start by creating a file in the `modules` directory, and add the Lua file to the `modules/modules.xml` file for it to be loaded.

The general format of the module is as follows:

```lua
local addon = select(2, ...) -- retrieve environment
local L = addon.L -- grab localization if needed

addon:Add(function(self)
	-- this is triggered on every GOSSIP_SHOW event, this is where you add your logic.
	-- first, make sure the current NPC the player is interacting with is the correct one.
	if(self:GetNPCID() == 1234) then
		-- set the map ID
		self:SetMapID(987)

		-- loop through the dialog lines of the gossip frame
		for index, line in next, self:GetLines() do
			-- match the gossip option's text with the localized one you've gathered
			if(line:match(name)) then
				-- create a marker, set its ID (so it can be clicked)
				local Marker = self:NewMarker()
				Marker:SetID(index)

				-- give the marker an icon, we're exclusively using atlases in this addon
				Marker:SetNormalAtlas('Taxi_Frame_Gray')
				Marker:SetHighlightAtlas('Taxi_Frame_Yellow')

				-- set the size as appropriate
				Marker:SetSize(30)

				-- add the marker to the map
				Marker:Pin(987, 0.1357, 0.2468)
			end
		end
	end
end)
```

Feel free to browse the [existing modules](https://github.com/p3lim-wow/InteractiveWormholes/tree/master/modules) for inspiration and typical logic handling (UnderbellyPortals is a nice and simple one).

For more documentation on the provided methods and functions, see [addon](addon) and [Marker](Marker).