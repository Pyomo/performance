# Rubber Duck Solver Benchmarks

Time to find the bug, by debugging method (lower is better):

```
Staring at the screen      |########################################  4 h
Adding print statements    |####################                      2 h
Reading the docs           |##########                                1 h
Explaining it to the duck  |#                                         6 min
```

## Methodology

- Each trial used one (1) standard yellow duck, warm-started in a bathtub.
- The duck was not told the objective function in advance.
- Results are optimal to within a tolerance of 1e-6 quacks.

## Known issues

- The duck reports every model as feasible. We suspect it is just being polite.
- Scaling to two ducks made things slower, as they mostly talked to each other.
