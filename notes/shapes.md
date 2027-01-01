# shapes: how it was checked, and what is open  

The comparison with shapely lives in `probes/shapes` (not in git). In that folder: `python3 cases.py <seed>`,  
`cases3.py <seed>` and `vor_cases.py <seed>` make the cases; each `*.wax` answers them and its `check*.py` judges.  
`speed.wax` and `speed.py` take the best of five rounds.  

- shapely is no judge everywhere: its Voronoi cells are wrong or invalid for points on a circle, in chains and nearly  
  at one place, and its `make_valid` strays from even-odd where edges lie on each other. `check_near.py` judges cells by  
  random places and their nearest point.  
- Cells by a growing search circle were slow for points in chains with empty space between: long cells reach nearly all  
  points. The Delaunay triangulation now only names the neighbours; each cell is cut by itself, which survives points  
  nearly at one place.  
- Rounding to a coarse grid comes after the overlay: rounded first, thin valid areas fold over themselves.  

Open:  
- Speed, best of five, Wax to shapely: overlays of 669 pairs 230 to 54 ms; union of 300 round circles 150 to 9 ms;  
  1338 buffers by 2.0 3600 to 300 ms. Wide buffers spend their time on crossings of the offset curve at inward corners;  
  simplifying the border by a small part of the distance first, as shapely does, would save most of them.  
- `hull` uses `return` in place of `if … else` until Wax builds that form for classes with a shared parent.  
- Wanted by a user: a public `widened(box, margin)`, since `use shapes` does not show the one in `box_tree.wax`; and a way  
  to name the box type in a program, where `Box` means the one of Wax's module `scene`. Until then a program hands over  
  an `Area` and takes `bounds` of it.  
- Once Wax reads every decimal number exactly: GeoJSON must come back bit for bit (`look4.py`).  
