# colors  

Palettes, hsl and contrast on top of the standard module `color`, whose `Color`, `rgb`, `hsv`, `mix` and named colors  
it works with, so a palette color fills a `rect` of `use draw` as it is.  

```wax
use "packages/colors/colors.wax"
base = from_hex("#ff8800")
print triad(base).map(to_hex)         # ["#ff8800", "#00ff88", "#8800ff"]
print to_hex(lighten(base, 0.5))      # #ffc480
print contrast(black, white)          # 21, the WCAG contrast ratio
```

Words: `from_hex`, `to_hex`, `hsl`, `to_hsl`, `lighten`, `darken`, `gradient`, `rotate_hue`, `complement`, `triad`,  
`analogous`, `rainbow`, `luminance`, `contrast`, `text_color_on`.  

Try it in this folder: `wax example.wax`; its tests: `wax test_colors.wax`.  
