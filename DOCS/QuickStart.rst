Quick Start
===========

Public Hefei 15-Minute Field Example (GUI)
------------------------------------------

DISpy includes a ready-to-run root configuration file (``example.yaml``) for
the first public 15-minute Hefei urban DAS record from Mendeley Data v1
(`DOI: 10.17632/6stx9wytt9.1 <https://doi.org/10.17632/6stx9wytt9.1>`_).

1. Download ``DISpy_DAS_20220325_0000_0015.h5`` from Mendeley Data v1 and place
   it under ``data/`` at the repository root:

   .. code-block:: text

      data/DISpy_DAS_20220325_0000_0015.h5

2. Launch DISpy from the repository root:

   .. code-block:: bash

      python main.py

3. In the cross-correlation panel, select ``example.yaml`` with **Browse**
   (if not already populated) and click **Paraload**.
4. Click **Run CC**. Once cross-correlation finishes, enter channel ``620``
   and click **Plot** to inspect the virtual-source gather (240 m subarray).
5. In the dispersion panel, click **Para load**, select ``Phaseshift`` from the
   method selector, and click **Run DISP**.
6. Enter channel ``620`` in the dispersion panel and click **PlotDISP** to
   display the phase-shift dispersion image.

Command-Line Utilities and Reproducibility Scripts
--------------------------------------------------

In addition to the GUI, the ``tools/`` directory provides command-line scripts
for metadata inspection, field reproduction, and CPU/GPU benchmarking:

- **HDF5 Metadata Dry-Run Inspector** (inspects dataset paths, sampling rate,
  and channel spacing without loading the full waveform):

  .. code-block:: bash

     python tools/data_processing/inspect_h5_metadata.py data/DISpy_DAS_20220325_0000_0015.h5

- **Hefei 15-Minute Field Reproduction**:

  .. code-block:: bash

     python tools/manual_tests/run_hefei_public_15min.py --data-file data/DISpy_DAS_20220325_0000_0015.h5

- **Data-Free Synthetic CPU/GPU Benchmark**:

  .. code-block:: bash

     python tools/benchmarks/run_scalability_benchmark.py --synthetic --out benchmark_synthetic.json

- **Continuous HDF5 Scalability Benchmark**:

  .. code-block:: bash

     python tools/benchmarks/run_scalability_benchmark.py \
       --data-dir /path/to/h5_dir \
       --max-files 10 \
       --channels 256 \
       --c-range 60 \
       --step 1 \
       --cc-len 30 \
       --time-step 15 \
       --time-range 15 \
       --out benchmark_hefei.json
