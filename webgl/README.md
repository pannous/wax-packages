# webgl  

Filled polygons, stars, grids and bar charts on the canvas of the standard module `draw`. Points are `[x, y]` in  
pixels, y down.  

```wax
use "packages/webgl/webgl.wax"
use draw
canvas(200, 100)
clear(white)
grid(20, color(0xE0E0E0))
star(50, 50, 40, 16, 5, orange)
show()
```

![a star and a triangle on a grid](example.png)  

Words: `outline`, `fill_polygon`, `star_points`, `star`, `grid`, `bar_chart`. Lines through points and graphs of  
functions are draw's own `polyline` and `plot`.  

Try it in this folder: `wax --no-window example.wax` (it saves webgl_example.png); its tests:  
`wax --no-window test_webgl.wax`.  
