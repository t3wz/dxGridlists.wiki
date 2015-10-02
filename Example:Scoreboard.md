This example adds a scoreboard which can be toggled by pressing **tab**.

```lua
local gridlist	-- variable that will store the gridlist.

function toggleScoreboard ( _, state )
	if state == "down" then -- if the player pressed the button
		local screen_size = { guiGetScreenSize() }

		-- Check if the gridlist isn't already created
		if not gridlist then
			-- Create the gridlist
			gridlist = dxGrid:Create ( ( screen_size[1] / 2 ) - 250, ( screen_size[2] / 2 ) - 150, 500, 300 );

			-- Add two columns to the gridlist
			gridlist:AddColumn ( "Nick", 400 )
			gridlist:AddColumn ( "Ping", 100 )
		else
			gridlist:SetVisible ( true )
			gridlist:Clear()
		end

		-- Add all players to the gridlist
		for _, v in ipairs ( getElementsByType ( "player" ) ) do
			local item = gridlist:AddItem ( 1, getPlayerName ( v ) );
			gridlist:AddItem ( 2, tostring( getPlayerPing ( v ) ) );
		end
	elseif state == "up" then -- player released the button
		-- Make the gridlist invisible
		gridlist:SetVisible ( false )
	end
	showCursor ( not isCursorShowing() )
end
bindKey ( "tab", "both", toggleScoreboard )

```