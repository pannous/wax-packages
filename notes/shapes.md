# shapes: how it was checked, and what is open  

The comparison with shapely lives in `probes/shapes` (not in git). In that folder: `python3 cases.py <seed>`,  
`cases3.py <seed>` and `vor_cases.py <seed>` make the cases; each `*.wax` answers them and its `check*.py` judges. `check_all.sh <seed>` does all of it.  
`speed.wax` and `speed.py` take the best of five rounds, `stages.wax` times each stage, and `versus.sh` the working copy  
against a release unpacked in `old/`, in turns: on a busy Mac single runs stray by half. Measure the native program:  
`wax build probes/shapes/speed.wax` from the repository's top folder (it fails from elsewhere), then `./speed` in  
`probes/shapes`; the same for `cells_speed.wax`.  

- shapely is no judge everywhere: its Voronoi cells are wrong or invalid for points on a circle, in chains and nearly  
  at one place, and its `make_valid` strays from even-odd where edges lie on each other. `check_near.py` judges cells by  
  random places and their nearest point.  
- Cells by a growing search circle were slow for points in chains with empty space between: long cells reach nearly all  
  points. The Delaunay triangulation now only names the neighbours; each cell is cut by itself, which survives points  
  nearly at one place.  
- Rounding to a coarse grid comes after the overlay: rounded first, thin valid areas fold over themselves.  

Open:  
- Speed: the README's table has the native numbers of 1.0.3. Overlays of pairs take twice as long as shapely's, the union  
  of 300 round areas and narrow buffers 4 times, 200 deep overlaps 8 times, wide buffers 2.5 times, Voronoi cells 3.5  
  times; many cells joined are 4 times as fast. No stage of an overlay stands out: cutting, edges and cover each take a  
  part. Wide buffers of areas with few corners cut 170000 edges into 415000 pieces, since an inward corner between edges  
  shorter than the distance sends two long edges through the area. A corner may be cut short at its crossing only while  
  that takes no more than half of each edge; beyond, a point covered by every strip of a hole would be lost.  
  Tried without gain: one point for gentle turns, and joining 4 or 8 areas at once in place of 16.  
  Untried: simplifying the border by a small part of the distance first, at a known loss of precision.  
- `hull` uses `return` in place of `if … else` until Wax builds that form for classes with a shared parent.  
- Wanted by a user: a public `widened(box, margin)`, since `use shapes` does not show the one in `box_tree.wax`; and a way  
  to name the box type in a program, where `Box` means the one of Wax's module `scene`. Until then a program hands over  
  an `Area` and takes `bounds` of it.  
- Once Wax reads every decimal number exactly: GeoJSON must come back bit for bit (`look4.py`).  
