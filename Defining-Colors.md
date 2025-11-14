t-ui supports colors in hexadecimal representations ("\#aarrggbb") and several strings.

<br>

## Hexadecimal

`#aarrggbb`  
or  
`#rrggbb`

- the character `#` is needed: if you don't include it, you will notice unexpected behaviors
- `aa` represents the alpha channel, the transparency. It's optional, so you can exclude it if you don't need transparency. "00" means "completely transparent", "FF" means "fully opaque". So, "80" means "~50% transparent"
- `rr` represents the red color
- `gg` represents the green color
- `bb` represents the blue color

### Examples

- ![#FFC107](https://placehold.it/15/FFC107/000000?text=+) `#FFC107`
- ![#795548](https://placehold.it/15/795548/000000?text=+) `#795548`
- ![#607D8B](https://placehold.it/15/607D8B/000000?text=+) `#607D8B`
- ![#3F51B5](https://placehold.it/15/3F51B5/000000?text=+) `#3F51B5`
- ![#E040FB](https://placehold.it/15/E040FB/000000?text=+) `#E040FB`

### Fully transparent color:

- `#00000000` (but every color with alpha "00" is ok)

### Fully opaque color

- `#FFrrggbb` (replace `rrggbb` with the desired color)

### Nice Sites:

- Official Google Material Palette: [Link](https://material.io/guidelines/style/color.html)
- An other Material Palette: [Link](https://www.materialui.co/colors)
- Many other Colors: [Link](http://cloford.com/resources/colours/500col.htm)

<br>

## String

You can use those strings that represent simplified colors:
- ![#FF0000](https://placehold.it/15/FF0000/000000?text=+) `red`
- ![#0000FF](https://placehold.it/15/0000FF/000000?text=+) `blue`
- ![#00FF00](https://placehold.it/15/00FF00/000000?text=+) `green`
- ![#000000](https://placehold.it/15/000000/000000?text=+) `black`
- ![#FFFFFF](https://placehold.it/15/FFFFFF/000000?text=+) `white`
- ![#888888](https://placehold.it/15/888888/000000?text=+) `gray`
- ![#00FFFF](https://placehold.it/15/00FFFF/000000?text=+) `cyan`
- ![#FF00FF](https://placehold.it/15/FF00FF/000000?text=+) `magenta`
- ![#FFFF00](https://placehold.it/15/FFFF00/000000?text=+) `yellow`
- ![#CCCCCC](https://placehold.it/15/CCCCCC/000000?text=+) `lightgray`
- ![#444444](https://placehold.it/15/444444/000000?text=+) `darkgray`
- ![#00FFFF](https://placehold.it/15/00FFFF/000000?text=+) `aqua`
- ![#FF00FF](https://placehold.it/15/FF00FF/000000?text=+) `fuchsia`
- ![#00FF00](https://placehold.it/15/00FF00/000000?text=+) `lime`
- ![#800000](https://placehold.it/15/800000/000000?text=+) `maroon`
- ![#000080](https://placehold.it/15/000080/000000?text=+) `navy`
- ![#808000](https://placehold.it/15/808000/000000?text=+) `olive`
- ![#800080](https://placehold.it/15/800080/000000?text=+) `purple`
- ![#C0C0C0](https://placehold.it/15/C0C0C0/000000?text=+) `silver`
- ![#008080](https://placehold.it/15/008080/000000?text=+) `teal`