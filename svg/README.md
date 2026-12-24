# svg  

SVG pictures as text, for a web page or a file, and a bar chart in one call.  

```wax
use "packages/svg/svg.wax"
print svg(120, 80, [circle(60, 40, 25, color("#ffd700")), label(8, 16, "sun & sky", black)])
print bar_chart([3, 5, 2, 8])
```

Words: `svg`, `bar_chart`, `rect`, `circle`, `line`, `polyline`, `polygon`, `label`. A shape is an `Element` of the  
standard module `xml`, a color a `Color` of the standard module `color`. The package uses [colors](../colors) beside it.  

Try it in this folder: `wax example.wax` (it writes svg_example.svg); its tests: `wax test_svg.wax`.  
