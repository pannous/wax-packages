# egraph  

Equality saturation over Wax code (an e-graph, as in [egg](https://egraphs-good.github.io/)): laws and rules add every  
form they make equal to the code and lose none, then the smallest form is taken out. A rule set `rules {…}` rewrites  
one way until nothing fits; an e-graph can hold a law like `a * b = b * a`.  

```wax
use "packages/egraph/egraph.wax"
algebra = law(data(a * b), data(b * a)) + rule(data(a * 1), data(a)) + rule(data(a * b + a * c), data(a * (b + c)))
print simplify(data(x * y + y * z), algebra)                 # y * (x + z)
print equal(data(p * (q * r)), data((r * q) * p), algebra)   # yes
```

- `rule(from, to)`: code shaped `from` becomes `to`, one way. `law(a, b)`: both ways; a way whose result names a  
  variable the other side lacks is left out. In a pattern every name in an operand's place is a variable; a call's name  
  and numbers stand for themselves.  
- `simplify(code, rules)`: the smallest equal code (fewest parts). `equal(a, b, rules)`: whether the rules prove them  
  equal.  
- Limits: `NODE_LIMIT` (10000 e-nodes) and `ROUND_LIMIT` (30 rounds). Laws that never saturate stop there with a  
  warning; the form found is then the smallest so far, and a `no` of `equal` proves nothing.  
- A rule has no conditions: `a / a = 1` holds for a = 0 too.  

Try it in this folder: `wax example.wax`; its tests: `wax test_egraph.wax`.  
