A layout is defined by an XML file.  There are various tags and attributes available in order to try and customize the layout however you'd like.  Below is a sample file, but we'll go through each tag/attribute that's available.
```xml
<game name="Pokemon Crystal 2P" Font="PKMN RBYGSC" players="2" background="pokemon\Crystal Tourney v2.png" shortname="Pkmn-2">
	<players fontSize="16" width="350" height="30" finalWidth="240" finalHeight="40" finalFont="16" speakerHeight="60">
		<player visible="true" locX="10" locY="565" picX="409" picY="565" finalX="100" finalY="630" audioX="20" audioY="630" />
		<player visible="true" locX="920" locY="565" picX="841" picY="565" finalX="940" finalY="630" audioX="1200" audioY="630" />
	</players>
	<mic fontSize="12" visible="true" locX="420" locY="640" width="360" height="25" micHeight="40" />
	<clock visible="true" fontSize="18" locX="450" locY="560" width="270" height="40" xSize="20" specialSize="14" />
	<pictures xSize="30" ySize="30" xNumber="4">
		<picture>
			<state src="pokemon\Red Dot.png" />
			<state src="pokemon\Orange Dot.png" />
			<state src="pokemon\Green Dot.png" />
			<state src="pokemon\Blue Dot.png" />
			<state src="pokemon\Purple Dot.png" />
		</picture>
	</pictures>
</game>
```

### game
Must be the root, and only one should exist in the XML.
* `name`
* * Name of the layout.  Displayed on the Game Label on the Tracker.
* `Font`
* * Name of a custom font to use rather than Arial.  They are loaded from the `fonts` subdirectory so the user doesn't need to install them if they're not already there.  If there's an error loading this font, the Tracker will default to Arial.
* `players` __required__
* * The number of players to build the layout for and expect definitions for later on in the XML.  2-4 players are currently supported.
* `background` __required__
* * Path to the image to display as the background of the layout.
* `shortname`
* * This attribute isn't used at this time.

### players
Must be a child of the `game` tag.  Only one should exist.
* `fontSize` __required__
* * Size of the font to use when displaying the player's name.
* `width` __required__
* * Width of the 'box' that will contain the player's name.
* `height` __required__
* * Height of the 'box' that will contain the player's name.
* `finalFont` __required
* * Size of the font to use when displaying the player's Final text.
* `finalWidth` __required__
* * Width of the 'box' that will contain the Final text for the player.
* `finalHeight` __required__
* * Height of the 'box' that will contain the Final text for the player.
* `speakerHeight`
* * Height of the speaker icon that will display next to the player when specified.  Defaults to 32 if not defined.

### player
Must be a child of the `players` tag.  Number of tags that exist should match the `players` attribute of the `game` tag.

### freetext
Must be a child of the `game` tag.  Multiple are allowed.  It is not required.

* `fontSize` __required__
* * Size of the font to use when displaying the text.
* `locX` __required__
* * X position of the text.
* `locY` __required__
* * Y position of the text.
* `width` __required__
* * Width of the box to display the text.
* `height` __required__
* * Height of the box to display the text.
* `hAlign`
* * How to align the text horizontally in the box.  Values are `left`, `center`, and `right`.  Defaults to `left` if not defined.
* `name`
* * The name of the freetext field.  Displays in the freetext dropdown in the UI so you know which one you're currently editing the text for.

### pictures
Must be a child of the `game` tag.  Multiple are allowed.  It is not required.

* `name`
* * Used if you have multiple `pictures` elements.  They will be listed in the Sublayout dropdown.
* `xNumber`
* * Used for the grid layout.  Defines how many cells in the grid there are horizontally.
* `xGap`
* * Used for the grid layout.  Defines the horizontal gap between cells.
* `yGap`
* * Used for the grid layout.  Defines the vertical gap between cells.
* `xSize`
* * Used for the grid layout.  Defines the horizontal size of a cell.
* `ySize`
* * Used for the grid layout.  Defines the vertical size of a cell.
* `layout`
* * Defaults to `grid` if not defined.  Can be set to `freeform` to allow use of the freeform layout.

### picture
Must be a child of a `pictures` tag.  Multiple are allowed.  It is not required.
* `src`
* * Relative path of the image to display.  If not defined, checks for child `state` tags.
* `locX`
* * Used for the freeform layout.  X position of the picture relative to the respective player/picX.
* `locY`
* * Used for the freeform layout.  Y position of the picture relative to the respective player/picY.
* `xSize`
* * Used for the freeform layout.  Horizontal size of the picture.
* `ySize`
* * Used for the freeform layout.  Vertical size of the picture.
* `transparentClickable`
* * Whether or not the transparent portion of the image is clickable.

### state
Must be a child of a `picture` tag OR `neutralPic`.  Multiple are allowed.  It is not required.

* `src`
* * Relative path of the image to display.

### mic
Must be a child of the `game` tag.  Only one is allowed.  It is required.

* `visible`
* * If set to false, the mic icon will not be displayed.  Not required.
* `micHeight`
* * Height & Width of the mic con.  Defaults to 32 if not defined.
* `locX`
* * X position of the commentary text.  Required.
* `locY`
* * Y position of the commentary text.  Required.
* `width`
* * Width of the commentary text box.  Required.
* `height`
* * Height of the commentary text box.  Required.
* `fontColor`
* * Color of the commentary text.  Defaults to White if not defined.
* `fontShadowColor`
* * Color of the commentary text shadow.  Defaults to Black if not defined.

### clock
Must be a child of the `game` tag.  Only one is allowed.  It is required.

* `fontSize`
* * Size of the font for the clock text.  Required.
* `fontColor`
* * Color of the clock text.  Defaults to White if not defined.
* `fontShadowColor`
* * Color of the clock text shadow.  Defaults to Black if not defined.
* `locX`
* * X position of the clock text box.
* `locY`
* * Y position of the clock text box.
* `width`
* * Width of the clock text box.
* `height`
* * Height of the clock text box.

### background
Must be a child of the `game` tag.  Multiple are allowed.  It is not required.

* `file`
* * Relative path to the image to display as the background.
* `name`
* * Name to display in the background dropdown for selection.

### neutralPics
Must be a child of the `game` tag.  Multiple are allowed.  It is not required.

* `name`
* * If multiple layouts are supported, this should match the name of the layout to display with.

### neutralPic
Must be a child of a `neutralPics` tag.  Multiple are allowed.  It is not required.

* `src`
* * Relative path of the image to display.  If not defined, checks for child `state` tags.
* `repeat`
* * If defined, how many times to duplicate this neutral pic.
* `xNumber`
* * Defines how many cells in the grid there are horizontally.
* `xGap`
* * Defines the horizontal gap between cells.
* `yGap`
* * Defines the vertical gap between cells.
* `xSize`
* * Defines the horizontal size of a cell.
* `ySize`
* * Defines the vertical size of a cell.
* `locX`
* * X position of the neutral pic.
* `locY`
* * Y position of the neutral pic.
* `transparentClickable`
* * Whether or not the transparent portion of the image is clickable.