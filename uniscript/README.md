# uniscript  

Readable ASCII names for Unicode: `\:alpha` is α. The standard module `uniscript` has `uniscript(source)` and  
`unicode_to_uniscript(t)` in every program; this package adds two words of the C library of  
[pannous/uniscript](https://github.com/pannous/uniscript), which is installed with Wax.  

```wax
use "packages/uniscript/uniscript.wax"
print explicit("<:alpha>")                    # \:alpha
print problems("\\:alpha")                    # [], else what has no Unicode counterpart
```

Try it in this folder: `wax example.wax`; its tests: `wax test_uniscript.wax`.  
