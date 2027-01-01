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
- Measures: `area`, `length`, `centroid`, `bounds`, `hull(points)`, `distance(area, point)`, `contains(area, point)`.  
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
random areas: overlays differ by less than 10^-8 of the area. Shapely is faster: overlays take about 5 times as long  
here, unions of hundreds of areas 4 to 25 times, buffers and Voronoi cells 10 to 25 times.  

Written from published papers, named in each file, without code of another library. The overlay is snap rounding  
(Hobby 1999) with exact orientation tests (Dekker 1971).  

Try it in this folder: `wax example.wax`; its tests: `wax test_shapes.wax`.  
