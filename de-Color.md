<!--- ## de-Color --->

## Farben und ihre Benennung

Es gibt über 16Mio Farben 256x256x256 im [sRGB Farbraum](https://de.wikipedia.org/wiki/SRGB-Farbraum). 
Nur wenige sind einheitlich benannt :
- [X11 color chart](https://en.wikipedia.org/wiki/Template:Color_chart_X11)
- [W3C Basic color keywords](https://www.w3.org/TR/css-color-3/#html4) und [W3C Extended color keywords](https://www.w3.org/TR/css-color-3/#svg-color)

Es gibt zwischen X11 und W3C Unstimmigkleiten bei der Benennung
siehe [Clashes](https://en.wikipedia.org/wiki/X11_color_names#Clashes_between_web_and_X11_colors_in_the_CSS_color_scheme)
- X11 vs W3C : Color names with clashing definitions: 
- X11 vs W3C : Colors with multiple names: awt.Color wie X11

wikipedia und weitere Seiten listen weiter Namen:
 - https://en.wikipedia.org/wiki/List_of_colors:_A%E2%80%93F
 - https://en.wikipedia.org/wiki/List_of_colors:_G%E2%80%93M
 - https://en.wikipedia.org/wiki/List_of_colors:_N%E2%80%93Z
 - https://www.htmlcsscolor.com/hex/CCCCCC
 - https://colornames.org/color/CCCCCC
 - https://icolorpalette.com/color/CCCCCC

### `java.awt.Color`

Ganz wenige Farbnamen gibt es in Klasse `Color`. Auch diese Benennung passt nicht zu den oben genannten.

```
Color.BLACK      , // #000000 	0,0,0
Color.WHITE      , // #FFFFFF 	255,255,255
Color.GRAY       , // #808080 	128,128,128
Color.LIGHT_GRAY , // #C0C0C0 	192,192,192 - auf W3C und anderen: silver
Color.DARK_GRAY  , // #404040 	64,64,64 - keine Übereinstimmung mit anderen Namen
 ...
```

Wenn man also von "dark gray" spricht meint man ja mach Kontext was anderes. 
Ohne Kontext kann man mit "light gray" und "silver" die gleiche Farbe meinen.

Das bezieht sich nicht nuf auf Grautöne, sondern auch auf Farben:

```
Color.MAGENTA    , // #FF00FF 	255,0,255 - heisst in W3C fuchsia
Color.GREEN      , // #00FF00 	0,255,0   - heisst in W3C und X11 lime
 ...
```

Farbe:                               | Kontext awt:       | Kontext X11 | Kontext W3C
------------------------------------ | ------------------ | ----------- | -----------
[[image/W3C-green.png]]      #008000 |                    | Green       | green
[[image/awt-GREEN.png]]      #00FF00 | Color.GREEN        | Lime        | lime
[[image/RGB0x404040.png]]    #404040 | Color.DARK_GRAY    |             | 
[[image/W3C-darkgray.png]]   #A9A9A9 |                    | DarkGray    | darkgray
[[image/W3C-silver.png]]     #C0C0C0 | Color.LIGHT_GRAY   | Silver      | silver
[[image/W3C-lightgray.png]]  #D3D3D3 |                    | LightGray   | lightgray

### Color in SwingSet

in (swingx-plaf) resources/org/jdesktop/swingx/plaf/basic/resources/swingx.properties :

```
# Bittersweet red:
Search.notFoundBackground=FF6666
```
