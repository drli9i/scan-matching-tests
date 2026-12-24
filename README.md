# scan-matching-tests
Trilogy of methods for correspondenceless matching of scans from 2D panoramic LIDAR sensors

You may run FSM's code for each dataset with

```
./s2msm_node 5 100 0 7373  0.05 0.035 0 0 0 0 360 360 FMT aces
./s2msm_node 5 100 0 4933  0.05 0.035 0 0 0 0 360 360 FMT fr079
./s2msm_node 5 100 0 13630 0.05 0.035 0 0 0 0 360 360 FMT intel
./s2msm_node 5 100 0 1987  0.05 0.035 0 0 0 0 360 360 FMT mit_csail
./s2msm_node 5 100 0 17479 0.05 0.035 0 0 0 0 360 360 FMT mit_killian

```

## Licensing

The code of this repository is MIT. See [LICENSE](LICENSE).

The logs under `logs` are CC BY 4.0. See the [licence text](https://creativecommons.org/licenses/by/4.0/legalcode).

Four files come from the [CSM library](https://github.com/AndreaCensi/csm) of Andrea Censi and stay under LGPL v3. See the [licence text](third_party_licenses/csm/LICENSE.txt).

- `include/egsl.h` and `include/egsl_macros.h` are unmodified copies.
- `include/gpm.h` and `src/gpm.cpp` are modified copies.

The scans under `datasets/aces`, `datasets/fr079`, `datasets/intel`, `datasets/mit_csail` and `datasets/mit_killian` come from the [SLAM evaluation data sets of the University of Freiburg](http://ais.informatik.uni-freiburg.de/slamevaluation/datasets.php). The scans under `datasets/censi` are Andrea Censi's. The MIT licence does not cover any of these scans.
