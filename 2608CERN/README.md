# August 2026 CERN beam test

The Korea BIC group took these beam-test data at CERN PS T09. The August 2026 analyses are maintained by jryu and bgseo.

## BICDAQ

The ROOT/C++ package calibrates the Bulk calorimeter and SFIL6/7, reconstructs event energies, and measures energy resolution. It also includes Cherenkov and delay wire chamber (DWC) QA.

Run from the BICDAQ directory with ROOT 6 and C++17 support. Pass the directory that contains the event-built `RunNNNNN.root` files.

```bash
cd 2608CERN/BICDAQ
root -l -b -q 'RunAnalysis.C("/path/to/event-built","results")'
```

The [English guide](BICDAQ/README.en.md) and [Korean guide](BICDAQ/README.md) cover the run lists, dated channel maps, Gaussian and Crystal Ball fit options, and the standalone Bulk peak NPe macros. For beam-test data access, see [Raw data files](../README.md#raw-data-files).
