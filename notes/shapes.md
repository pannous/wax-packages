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
- shapely's buffers now and then fill a small true hole, and `check_buffers.py` therefore asks the distance itself.  
- Places that are nearly one are found with a hash table over small squares; sorting them by lists of [slant, place]  
  took over a third of the time of all Voronoi cells.  

Open:  
- Tuning stops here by the user's wish: what is still slow shall teach Wax, not grow this package.  
- Untried for Voronoi cells: adding the points from the middle outwards needs half the edge flips (counted in Python on  
  4000 random points: 3.3 instead of 6.2 a point), but each new point must still lie outside the hull.  
- Speed: the README's table has the native numbers of 1.0.4. Overlays of pairs take twice as long as shapely's, the union  
  of 300 round areas and narrow buffers 4 times, 200 deep overlaps 8 times, wide buffers 2.5 times, Voronoi cells twice  
  as long; many cells joined are 4 times as fast. No stage of an overlay stands out: cutting, edges and cover each take a  
  part. Wide buffers of areas with few corners cut 170000 edges into 415000 pieces, since an inward corner between edges  
  shorter than the distance sends two long edges through the area. A corner may be cut short at its crossing only while  
  that takes no more than half of each edge; beyond, a point covered by every strip of a hole would be lost.  
  Tried without gain: one point for gentle turns, joining 4 or 8 areas at once in place of 16, and all at  
  once where they overlap only a few deep (round areas a tenth faster, circles of few corners 1.8 times as slow).  
  Untried: simplifying the border by a small part of the distance first, at a known loss of precision.  
- `hull` uses `return` in place of `if … else` until Wax builds that form for classes with a shared parent.  
- Wanted by a user: a public `widened(box, margin)`, since `use shapes` does not show the one in `box_tree.wax`; and a way  
  to name the box type in a program, where `Box` means the one of Wax's module `scene`. Until then a program hands over  
  an `Area` and takes `bounds` of it.  
- Once Wax reads every decimal number exactly: GeoJSON must come back bit for bit (`look4.py`).  

What was slow because of Wax, by plain code and what stands here in its place (measured on a busy Mac, so rough):  
- a program run with `wax program.wax` in place of `wax build`: 2 to 5 times as slow.  
- a small list and a map for each node: chains in flat lists of ints instead; with searches that visit in place of  
  returning lists, overlays became 10 to 25 % faster.  
- `sin` and `cos` for each point of an arc: the direction turned by a fixed step, buffers 10 to 20 % faster.  
- reading JSON: about 7 µs a character, 28 s for 4 MB of coordinates where Python takes 0.05 s; no way around it here.  
- whole numbers beyond 64 bits: about 550 times as slow as Python's; this package keeps its numbers below.  
