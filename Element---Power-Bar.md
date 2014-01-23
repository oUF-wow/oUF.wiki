h2. Options

h3. Initialization only

* @frequentUpdates@: Poll power updates instead of waiting for the event. This gives more rapid updates, but the values are estimated between the events.

h3. Update

The following list is ordered by priority.

<!-- Still not happy with this. :( -->
* @colorTapping@: Use @self.colors.tapped@ if the unit isn't tapped by the player.
* @colorDisconnected@: Use @self.colors.disconnected@ if the unit is offline.
* @colorHappiness@: Use @self.colors.happiness[happinessLevel]@ if the unit is a pet with happiness. @happinessLevel@ is defined by GetPetHappiness().
* @colorPower@: Use @self.colors.power[powerType]@ to color the bar based on the units power type. @powerType@ is defined by UnitPowerType().
* @colorClass@: Use @self.colors.class[class]@ if the unit is a player. @class@ is defined by UnitClass()'s second return.
* @colorClassNPC@: Use @self.colors.class[class]@ if the unit is a NPC.
* @colorClassPet@: Use @self.colors.class[class]@ if the unit is player controlled, but not a player.
* @colorReaction@: Use @self.colors.reaction[reaction]@ to color the bar based on the players current reaction to the unit. @reaction@ is defined by UnitReaction().
* @colorSmooth@: Use @self.colors.smooth@ to color the bar with a smooth gradient based on the units power percentage.


h2. Optional sub-elements

h3. bg

Apply the same colors to @self.Power.bg@ as the power status bar. The power element expects this to be an texture, but any object with @:SetVertexColor()@ will work.

h4. Options

* @multiplier@: Multiply the R, G and B values with the value of @self.Power.bg.multiplier@. Used mainly to tint the color. Defaults to 1 if not present.

h2. Supported callbacks/hooks

* @Power.PreUpdate(Power, unit)@
* @Power.Override(self, event, unit)@
* @Power.PostUpdate(Power, unit, min, max)@

h2. Example

```lua
	-- Position and size
	local Power = CreateFrame("StatusBar", nil, self)
	Power:SetHeight(20)
	Power:SetPoint('BOTTOM')
	Power:SetPoint('LEFT')
	Power:SetPoint('RIGHT')

	-- Add a background
	local Background = Power:CreateTexture(nil, 'BACKGROUND')
	Background:SetAllPoints(Power)
	Background:SetTexture(1, 1, 1, .5)

	-- Options
	Power.frequentUpdates = true
	Power.colorTapping = true
	Power.colorDisconnected = true
	Power.colorHappiness = true
	Power.colorPower = true
	Power.colorClass = true
	Power.colorReaction = true

	-- Make the background darker.
	Background.multiplier = .5

	-- Register it with oUF
	self.Power = Power
	self.Power.bg = Background
```