# life  

Conway's Game of Life on a grid that wraps around its edges. A world is a list of rows of 0 (dead) and 1 (alive);  
`world_of` and `picture_of` read and write it as text, `#` alive and `.` dead.  

```wax
use "packages/life/life.wax"
world = place(GLIDER, 8, 8, 1, 1)
print picture_of(run(world, 4))               # the glider, one cell further right and down
```

Words: `world_of`, `picture_of`, `place`, `neighbours`, `step`, `run`, `population`, `draw_world`, and the patterns  
`GLIDER` and `BLINKER`. `draw_world(world, size)` paints the living cells on the canvas of `use draw`.  

`wax animate.wax` shows a glider crossing a window. Try it in this folder: `wax example.wax`; its tests: `wax test_life.wax`.  
