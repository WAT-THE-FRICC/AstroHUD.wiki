# Colors
To customize the HUD colors (health, overheal, low health, ammo, Uber etc, go to the clientscheme_colors.res file. It is extensively annotated to make your time easier.
All of the values are in the format of "R G B A" with RGB being red, green, and blue; and A being opacity.

# Layout
All of the layout customizations have readme instructions included. Most involve copying them to `resource/ui`.
Note that some layout customizations will conflict.

# Themes
I added a few themes to emulate yAhud and some other HUDs. For each theme, some layout customizations might need to be installed.

# Fonts
### Provided font customizations
Currently supports custom fonts, just go to the AstroHUD/resource/clientscheme_astrofonts.res file, and remove the double slashes `//` before the font's associated line.

Fonts provided are:
* Glacial Indifference (regular, bold, and a self-edited version)
* Montserrat (one of the ToonHUD fonts)
* DIN 1451
* Lato (budHUD)
* Code Pro (aHUD)
* Cerbetica (raysHUD)
* Open Sans
* Roboto (Android)
* TF2 Build (the bold TF2 font in EveHUD)
* TF2 Secondary (the non-bold font you usually see on the health indicator in the stock HUD)

### Adding your own fonts
Go to the clientscheme_astrofonts.res file, scroll down to the section with "CustomFontFiles", and add an entry with the format below: (double slashes // are comments and are not needed)

	"16" // make sure the numbers are not in use above it, or it will override whichever font it is
	{
		// note that the root folder is AstroHUD
		//and if you put it directly in the AstroHUD folder, do NOT add 'resource'
		"font" "resource/YourFontFileName.ttf" // or otf.

		// open the font file with your system's font viewer and look for the PostScript name. Use that one.
		"name" "YourFontFileName"
	}
Then go to `resource/customfonts/_custom.res` and `_custom_menufonts.res`. In most text editors, use Ctrl+F to open up the Find/Replace function. Use the "Replace All" button to instantly replace everything that matches a certain word or words.
Find `GlacialIndifference-Medium` and replace it with your primary font.
Find `GlacialIndifference-Regular` and replace it with your secondary font.