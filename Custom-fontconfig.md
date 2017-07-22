```xml
<?xml version='1.0'?>
<!DOCTYPE fontconfig SYSTEM 'fonts.dtd'>
<fontconfig>
	<!-- Default font (no fc-match pattern) -->
	<match>
		<edit mode="prepend" name="family"><string>Source Sans Pro</string></edit>
	</match>

	<!-- Default sans-serif font -->
	<match target="pattern">
		<test name="family" qual="any"><string>sans-serif</string></test>
		<edit name="family" mode="prepend" binding="same"><string>Source Sans Pro</string></edit>
	</match>

	<!-- Default serif fonts -->
	<match target="pattern">
		<test name="family" qual="any"><string>serif</string></test>
		<edit name="family" mode="prepend" binding="same"><string>Source Serif Pro</string></edit>
	</match>

	<!-- Default monospace fonts -->
	<match target="pattern">
		<test name="family" qual="any"><string>monospace</string></test>
		<edit name="family" mode="prepend" binding="same"><string>Source Code Pro</string></edit>
	</match>

	<!-- No hinting for italic or bold -->
	<match target="font">
		<edit mode="assign" name="autohint"><bool>true</bool></edit>
		<edit mode="assign" name="lcdfilter"><const>lcddefault</const></edit>
		<edit mode="assign" name="hintstyle"><const>hintslight</const></edit>
		<edit mode="assign" name="antialias"><bool>true</bool></edit>
		<edit mode="assign" name="rgba"><const>rgb</const></edit>
	</match>

	<match target="font">
		<test name="pixelsize" qual="any" compare="more"><double>15</double></test>
		<edit mode="assign" name="autohint"><bool>false</bool></edit>
		<edit mode="assign" name="hintstyle"><const>hintnone</const></edit>
		<edit mode="assign" name="lcdfilter"><const>lcdlight</const></edit>
	</match>

	<match target="font">
		<test name="weight" compare="more"><const>medium</const></test>
		<edit mode="assign" name="autohint"><bool>false</bool></edit>
		<edit mode="assign" name="hintstyle"><const>hintnone</const></edit>
		<edit mode="assign" name="lcdfilter"><const>lcdlight</const></edit>
	</match>

	<match target="font">
		<test name="slant" compare="not_eq"><double>0</double></test>
		<edit mode="assign" name="autohint"><bool>false</bool></edit>
		<edit mode="assign" name="hintstyle"><const>hintnone</const></edit>
		<edit mode="assign" name="lcdfilter"><const>lcdlight</const></edit>
	</match>

	<!-- Disable embedded bitmap fonts -->
	<match target="font">
		<edit name="embeddedbitmap" mode="assign"><bool>false</bool></edit>
	</match>

	<!-- Fallback fonts preference order -->
	<alias>
		<family>sans-serif</family>
		<prefer>
			<family>Source Sans Pro</family>
			<family>PT Sans</family>
			<family>Noto Sans</family>
			<family>Droid Sans</family>
			<family>Roboto</family>
		</prefer>
	</alias>
	<alias>
		<family>serif</family>
		<prefer>
			<family>Source Serif Pro</family>
			<family>PT Serif</family>
			<family>Noto Serif</family>
			<family>Droid Serif</family>
			<family>Roboto Slab</family>
		</prefer>
	</alias>
	<alias>
		<family>monospace</family>
		<prefer>
			<family>Source Code Pro</family>
			<family>PT Mono</family>
			<family>Inconsolata</family>
			<family>Droid Sans Mono</family>
			<family>Roboto Mono</family>
		</prefer>
	</alias>
</fontconfig>

```