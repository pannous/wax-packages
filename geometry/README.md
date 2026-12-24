# geometry  

Regular polygons, rectangles and perimeters on top of the standard module `geometry`, which has the vectors, areas,  
centroids, hulls and point-in-polygon. A point is a list `[x, y]`, a polygon a list of points.  

`use geometry` is always the standard module; this package is used by its path:  

```wax
use "packages/geometry/geometry.wax"
hexagon = regular_polygon([0, 0], 1, 6)
print perimeter(hexagon)                      # 6
print polygon_area(rectangle([0, 0], 2, 3))   # 6, the standard module's word
```

Words: `regular_polygon`, `rectangle`, `perimeter`.  

Try it in this folder: `wax example.wax`; its tests: `wax test_geometry.wax`.  
