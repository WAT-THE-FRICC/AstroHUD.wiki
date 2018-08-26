# Fonts
### Provided font customizations
Currently supports custom fonts, just go to the AstroHUD/Customizations/[fontname]/clientscheme_astrofonts.res file, copy it, and paste it into AstroHUD/resource. It WILL overwrite the existing file but it is fine.

Fonts provided are:
* Glacial Indifference (regular, bold)
* DIN 1451
* Lato Black
* TF2 Build (the bold TF2 font in EveHUD)
* TF2 Secondary (the non-bold font you usually see on the health indicator in the stock HUD)

### Adding your own fonts
If you really want to add your own font for any reason, the clientscheme_astrofonts.res file controls the majority of the HUD fonts.
Go to the clientscheme.res file, scroll down to the section with "CustomFontFiles", and add an entry with the format below: (double slashes // are comments and are not needed)

	"16" // make sure the numbers are not in use above it, or it will override whichever font it is
	{
		// note that the root folder is AstroHUD
		//and if you put it directly in the AstroHUD file, do NOT add 'resource'
		"font" "resource/YourFontFileName.ttf" // or otf.

		// open the font file with your system's font viewer and look for the PostScript name. Use that one.
		"name" "YourFontFileName"
	}

### Customizing the menu font
To customize the menu font and the other fonts not covered by "astrofonts", go to the clientscheme_fonts file.
Use Ctrl+F to find everything that is "GlacialIndifference-Regular" and use the "replace all" button with your desired font, as defined in your ClientScheme.res file.

# Colors
To customize the HUD colors (health, overheal, low health, ammo, Uber etc, go to the ClientScheme.res file. These lines control key values, and should be self-explanatory:

	QHUDOverheal
	QHUDNormal
	QHUDLow
	QHUDMedicCharge1
	QHUDMedicCharge2
	QHUDAmmoInClip
	QHUDAmmoInReserve
	QHUDAmmoLowClip
	QHUDAmmoLowReserve