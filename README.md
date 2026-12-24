# wax-packages  

The package registry of the [Wax](https://github.com/pannous/wax) language: one folder per package.  

| package | what it does |  
|---|---|  
| [ciphers](ciphers) | Caesar, ROT13, Atbash, Vigenère and Morse code |  
| [colors](colors) | hsl, palettes and contrast on top of the standard module `color` |  
| [egraph](egraph) | equality saturation over code: the smallest form under laws, and whether two forms are equal |  
| [geometry](geometry) | regular polygons, rectangles and perimeters on top of the standard module `geometry` |  
| [life](life) | Conway's Game of Life, as text or on the canvas |  
| [svg](svg) | SVG pictures and bar charts as text |  
| [uniscript](uniscript) | two more words of the [uniscript](https://github.com/pannous/uniscript) library, readable names for Unicode |  
| [webgl](webgl) | filled polygons, stars, grids and bar charts on the canvas of `use draw` |  

## Using a package  

Wax does not fetch packages by name: `use colors` finds only a `colors.wax` beside the program or in Wax's own library.  
Clone the registry into your project as `packages` and use a package by its path:  

```sh
git clone https://github.com/pannous/wax-packages packages
```

```wax
use "packages/colors/colors.wax"
print to_hex(complement(from_hex("#ff8800")))   # #0077ff
```

A program sees the words of the modules it uses itself, not of those a package uses. The release `1.0.0` of `colors` is  
the git tag `colors@1.0.0`: `git -C packages checkout colors@1.0.0` puts the whole registry at that state.  

## Adding a package  

1. A folder named like the package with its module `<name>.wax`. It may use a neighbour, `use "../colors/colors.wax"`.  
2. `package.wax`, a short manifest: `description`, `version` and `license`.  
3. `example.wax`, a program that shows the package at work, and `test_<name>.wax`, which checks its results with  
   `assert`. Run both in the folder, with `--no-window` where they draw.  
4. `README.md` with one example.  
5. A commit on `main` and the tag of the release, `<name>@<version>`.  

All code here is MIT licensed ([LICENSE](LICENSE)): programs may use it freely.  
