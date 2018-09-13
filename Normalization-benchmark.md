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

## Machine 2

```
$ lscpu
Architecture:        x86_64
CPU op-mode(s):      32-bit, 64-bit
Byte Order:          Little Endian
CPU(s):              8
On-line CPU(s) list: 0-7
Thread(s) per core:  2
Core(s) per socket:  4
Socket(s):           1
NUMA node(s):        1
Vendor ID:           GenuineIntel
CPU family:          6
Model:               158
Model name:          Intel(R) Core(TM) i7-7700K CPU @ 4.20GHz
Stepping:            9
CPU MHz:             4800.004
CPU max MHz:         4800.0000
CPU min MHz:         800.0000
BogoMIPS:            8400.00
Virtualisation:      VT-x
L1d cache:           32K
L1i cache:           32K
L2 cache:            256K
L3 cache:            8192K
NUMA node0 CPU(s):   0-7
Flags:               fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf tsc_known_freq pni pclmulqdq dtes64 monitor ds_cpl vmx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault invpcid_single pti ssbd ibrs ibpb stibp tpr_shadow vnmi flexpriority ept vpid fsgsbase tsc_adjust bmi1 hle avx2 smep bmi2 erms invpcid rtm mpx rdseed adx smap clflushopt intel_pt xsaveopt xsavec xgetbv1 xsaves dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp flush_l1d

$ uname -a
Linux multivac 4.15.0-33-generic #36-Ubuntu SMP Wed Aug 15 16:00:05 UTC 2018 x86_64 x86_64 x86_64 GNU/Linux
```

### Baseline
Date:   Fri Sep 7 14:30:59 2018 +0200

commit: 1d02f8fb9f576b0d00225cc94c9f9ee2ac3c7ef5q
```
examples/FIR.hs
time                 831.1 ms   (824.4 ms .. 834.2 ms)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 829.0 ms   (825.8 ms .. 830.4 ms)
std dev              2.291 ms   (785.2 μs .. 3.110 ms)
variance introduced by outliers: 19% (moderately inflated)

examples/Queens.hs
time                 151.5 ms   (146.0 ms .. 154.1 ms)
                     0.999 R²   (0.996 R² .. 1.000 R²)
mean                 151.2 ms   (148.6 ms .. 153.8 ms)
std dev              3.875 ms   (2.584 ms .. 5.868 ms)
variance introduced by outliers: 12% (moderately inflated)

benchmark/tests/BundleMapRepeat.hs
time                 4.919 s    (4.907 s .. 4.933 s)
                     1.000 R²   (1.000 R² .. 1.000 R²)
mean                 4.918 s    (4.914 s .. 4.921 s)
std dev              4.190 ms   (2.282 ms .. 5.910 ms)
variance introduced by outliers: 19% (moderately inflated)

benchmark/tests/PipelinesViaFolds.hs
time                 6.672 s    (5.967 s .. 7.360 s)
                     0.999 R²   (0.995 R² .. 1.000 R²)
mean                 6.863 s    (6.666 s .. 7.143 s)
std dev              270.8 ms   (76.54 ms .. 366.9 ms)
variance introduced by outliers: 19% (moderately inflated)
``` 

### The Rapier
Date:   Wed Aug 15 16:49:59 2018 +0200

commit: 4b57d48bdbc0f34789437d2ecdc9555437a72626
```
examples/FIR.hs
time                 68.83 ms   (67.80 ms .. 69.76 ms) (12x speedup over baseline)
                     0.999 R²   (0.997 R² .. 1.000 R²)
mean                 68.38 ms   (67.73 ms .. 69.12 ms) (12x speedup over baseline)
std dev              1.294 ms   (900.2 μs .. 1.742 ms)

examples/Queens.hs
time                 12.95 ms   (12.62 ms .. 13.24 ms) (11.5x speedup over baseline)
                     0.995 R²   (0.992 R² .. 0.998 R²)
mean                 12.77 ms   (12.61 ms .. 13.03 ms) (12x speedup over baseline)
std dev              527.8 μs   (430.0 μs .. 727.1 μs)
variance introduced by outliers: 17% (moderately inflated)

benchmark/tests/BundleMapRepeat.hs
time                 122.1 ms   (119.9 ms .. 123.4 ms) (40x speedup over baseline)
                     1.000 R²   (0.998 R² .. 1.000 R²)
mean                 120.1 ms   (118.3 ms .. 121.5 ms) (41x speedup over baseline)
std dev              2.412 ms   (1.736 ms .. 3.080 ms)
variance introduced by outliers: 11% (moderately inflated)

benchmark/tests/PipelinesViaFolds.hs
time                 128.5 ms   (125.7 ms .. 131.3 ms) (52x speedup over baseline)
                     0.999 R²   (0.998 R² .. 1.000 R²)
mean                 128.5 ms   (127.8 ms .. 130.2 ms) (53.5x speedup over baseline)
std dev              1.887 ms   (1.356 ms .. 2.642 ms)
variance introduced by outliers: 11% (moderately inflated)
``` 