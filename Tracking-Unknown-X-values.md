### Tracking X with exceptions
Currently we use exceptions to track unknown value, which give the following results:

```
benchmarking RAMs/blockRam# (100% writes)
time                 47.83 μs   (47.39 μs .. 48.29 μs)
                     1.000 R²   (0.999 R² .. 1.000 R²)
mean                 47.09 μs   (46.83 μs .. 47.44 μs)
std dev              985.5 ns   (802.2 ns .. 1.250 μs)
variance introduced by outliers: 17% (moderately inflated)

benchmarking RAMs/blockRam# (0% writes)
time                 28.74 μs   (28.32 μs .. 29.28 μs)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 28.52 μs   (28.33 μs .. 28.86 μs)
std dev              854.1 ns   (565.6 ns .. 1.394 μs)
variance introduced by outliers: 32% (moderately inflated)
```

Not tracking unknown values (i.e. RAMs and registers always power up in a defined state, and using `seq` instead of `seqX`) we see:

```
benchmarking RAMs/blockRam# (100% writes)
time                 40.91 μs   (40.69 μs .. 41.13 μs)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 41.08 μs   (40.96 μs .. 41.22 μs)
std dev              434.0 ns   (325.0 ns .. 616.6 ns)

benchmarking RAMs/blockRam# (0% writes)
time                 25.33 μs   (24.98 μs .. 25.65 μs)
                     0.999 R²   (0.999 R² .. 0.999 R²)
mean                 25.29 μs   (25.11 μs .. 25.49 μs)
std dev              621.5 ns   (517.7 ns .. 796.9 ns)
variance introduced by outliers: 24% (moderately inflated)
```

i.e. from this one micro-benchmark, we see that tracking X-values results in a 10-15% slowdown.

### Tracking X with tagged values
I also tried tracking X-values using explicit tagging `Either String a` at https://github.com/clash-lang/clash-compiler/tree/signal_taggedX, these are the results from the blockRAM micro-benchmark:

```
benchmarking RAMs/blockRam# (100% writes)
time                 57.31 μs   (56.81 μs .. 57.87 μs)
                     0.999 R²   (0.998 R² .. 0.999 R²)
mean                 57.63 μs   (56.96 μs .. 58.37 μs)
std dev              2.270 μs   (1.789 μs .. 3.074 μs)
variance introduced by outliers: 42% (moderately inflated)

benchmarking RAMs/blockRam# (0% writes)
time                 38.86 μs   (38.05 μs .. 40.11 μs)
                     0.996 R²   (0.994 R² .. 0.997 R²)
mean                 40.36 μs   (39.81 μs .. 40.90 μs)
std dev              1.831 μs   (1.472 μs .. 2.188 μs)
```

If we were to draw conclusions from that, we should stick to using exceptions.