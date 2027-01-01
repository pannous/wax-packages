# shapes  

Areas with holes and what is asked of them: union, intersection, difference, buffers, Voronoi cells, simpler borders,  
distances, and which areas are near a point. A point is `[x, y]`, a ring a list of points without the first repeated.  

```wax
use shapes
park = polygon([[0, 0], [8, 0], [8, 6], [0, 6]], holes: [[[3, 2], [5, 2], [5, 4], [3, 4]]])
path = buffer(Lines([[[-1, 1], [9, 1]]]), 0.5)
lawn = difference(park, path)
print area(lawn)             # 36
print #parts(lawn)           # 2, one on each side of the path
print geojson(lawn).json
```

- Shapes: `polygon(border, holes)` and `area_of(box)` make an `Area`; `Points`, `Lines` and `Shapes` (a collection) are  
  the others. `parts` and `rings` take an area apart.  
- Measures: `area`, `length`, `centroid`, `bounds`, `hull(points)`, `distance(area, point)`, `contains(area, point)`,  
  and `point_inside(shape)`, a point surely inside, as shapely's `representative_point`.  
- Overlays: `union(areas)` of any number, `union(a, b)`, `intersection`, `difference`, `symmetric_difference`. With  
  `grid: 0.01` every point of the result lies on a multiple of it. Borders that areas share vanish without a sliver.  
- `buffer(shape, distance, corners: 16)`: everything within the distance, with so many edges to a quarter circle; a  
  negative distance shrinks an area.  
- `voronoi(points, around: box(left, bottom, right, top))`: for each point, in order, the area it is nearest to.  
- `simplify(shape, tolerance)` keeps borders from crossing; `segmentize(shape, longest)`, `on_grid(area, width)` and  
  `transformed(area, move)` change points one by one.  
- `index_of_areas(areas)` and `near(index, point, distance)`: the places of the areas that hold the point or are that near.  
- `from_geojson(value)` of what `json.parse_json` reads, `only_area(shape)` for its polygons, `geojson(shape)` back.  

An area that crosses itself is refused with an error; `repaired(area)` makes a valid one of it (inside is what its rings  
surround an odd number of times). Polygons of one area must not overlap: `union` of `parts` joins them.  

Results were compared with [shapely](https://github.com/shapely/shapely) 2 on thousands of plain, touching, thin and  
random areas: overlays differ by less than 10^-8 of the area. Best times of shapely and of this package, in a program  
built with `wax build` (run without building, `wax program.wax` takes two to five times as long):  

| work | shapely | shapes |  
|---|---|---|  
| 667 unions of two areas | 42 ms | 76 ms |  
| 7139 cells joined to 89 areas | 207 ms | 46 ms |  
| union of 300 round areas | 9 ms | 40 ms |  
| 89 ragged areas, each buffered by about its width | 52 ms | 8 ms |  
| 1334 areas with few, far corners, buffered by 2 | 199 ms | 504 ms |  
| the same, buffered by 0.05 | 49 ms | 208 ms |  
| the same, simplified | 19 ms | 19 ms |  
| which of 50 areas are near each of 20000 points | 41 ms | 46 ms |  
| Voronoi cells of 10000 points | 17 ms | 37 ms |  

A notch whose mouth is narrower than half an edge of a buffer's arcs is bridged, which moves the border out by less than  
1 % of the distance with 3 corners to a quarter circle and 0.03 % with 16.  

Written from published papers, named in each file, without code of another library. The overlay is snap rounding  
(Hobby 1999) with exact orientation tests (Dekker 1971).  

Try it in this folder: `wax example.wax`; its tests: `wax test_shapes.wax`.  
