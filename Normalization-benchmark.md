## Machine 1

```
$ lscpu
Architecture:          x86_64
CPU op-mode(s):        32-bit, 64-bit
Byte Order:            Little Endian
CPU(s):                8
On-line CPU(s) list:   0-7
Thread(s) per core:    2
Core(s) per socket:    4
Socket(s):             1
NUMA node(s):          1
Vendor ID:             GenuineIntel
CPU family:            6
Model:                 158
Model name:            Intel(R) Core(TM) i7-7700K CPU @ 4.20GHz
Stepping:              9
CPU MHz:               4600.301
CPU max MHz:           4600,0000
CPU min MHz:           800,0000
BogoMIPS:              8400.00
Virtualization:        VT-x
L1d cache:             32K
L1i cache:             32K
L2 cache:              256K
L3 cache:              8192K
NUMA node0 CPU(s):     0-7
Flags:                 fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb invpcid_single pti ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx rdseed adx smap clflushopt intel_pt xsaveopt xsavec xgetbv1 xsaves dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp

$ uname -a
Linux alucard 4.15.0-32-generic #35~16.04.1-Ubuntu SMP Fri Aug 10 21:54:34 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
```

### Baseline
Date:   Fri Sep 7 11:37:29 2018 +0200

commit: 9ac0cb4c05920fb81b2cc8f8503762ec3bdbae26
```
examples/FIR.hs
time                 815.7 ms   (803.9 ms .. NaN s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 807.5 ms   (797.5 ms .. 811.4 ms)
std dev              6.883 ms   (1.128 ms .. 8.926 ms)
variance introduced by outliers: 19% (moderately inflated)

examples/Queens.hs
time                 145.6 ms   (130.8 ms .. 153.7 ms)
                     0.994 R²   (0.984 R² .. 1.000 R²)
mean                 144.3 ms   (131.1 ms .. 151.2 ms)
std dev              13.30 ms   (4.259 ms .. 20.76 ms)
variance introduced by outliers: 26% (moderately inflated)

benchmark/tests/BundleMapRepeat.hs
time                 4.999 s    (4.959 s .. 5.071 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 5.013 s    (5.000 s .. 5.026 s)
std dev              16.48 ms   (943.5 μs .. 20.55 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmark/tests/PipelinesViaFolds.hs
time                 6.956 s    (6.299 s .. 7.710 s)
                     0.999 R²   (0.995 R² .. 1.000 R²)
mean                 6.827 s    (6.721 s .. 6.932 s)
std dev              124.0 ms   (97.26 ms .. 145.0 ms)
variance introduced by outliers: 19% (moderately inflated)
``` 