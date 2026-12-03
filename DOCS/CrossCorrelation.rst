.. |cc| image:: ../FIGS/cc.png
   :height: 400

CrossCorrelation
================

Module Overview
---------------

The cross-correlation module reads continuous DAS or dense-array waveforms
(HDF5, TDMS, or SAC), applies preprocessing (detrending, bandpass filtering,
and spectral normalization), and computes subarray noise cross-correlation
functions (NCFs) on GPU (CuPy) with automatic CPU (NumPy) fallback.

For HDF5 inputs, ``dispy/h5_auto.py`` automatically discovers waveform
datasets, resolves scoped sampling-rate and channel-spacing metadata, and guards
against hardware interrogator clocks such as ``daq_fs`` (see :doc:`DataFormat`).

Parameter Reference and Physical Units
--------------------------------------

Parameters are configured in the ``cc`` section of the YAML configuration file
and displayed in the GUI parameter table with three columns:
``KEY | Value | Unit``.

.. list-table:: ``cc`` Parameters and Units
   :header-rows: 1
   :widths: 22 16 18 44

   * - Parameter
     - Type
     - Physical Unit
     - Description
   * - ``datatype``
     - str
     - format
     - Input waveform format: ``H5``, ``TDMS``, or ``SAC``.
   * - ``data_path``
     - str
     - path
     - Root file or directory containing raw waveform recordings.
   * - ``files_jug``
     - str
     - mode
     - Directory layout mode: ``single`` (flat directory or single file) or ``mul`` (nested subdirectories).
   * - ``shape``
     - str
     - glob pattern
     - Filename wildcard pattern used to match input files (e.g., ``DISpy_DAS_20220325_*.h5``).
   * - ``example_path``
     - str
     - file path
     - Reference waveform file used to inspect dataset structure and metadata.
   * - ``outputdir``
     - str
     - directory path
     - Output directory for intermediate files and exported results.
   * - ``b_ch``
     - int
     - channel index
     - Starting channel index (inclusive) for cross-correlation processing.
   * - ``e_ch``
     - int
     - channel index
     - Ending channel index (exclusive upper bound).
   * - ``whole_array``
     - bool
     - bool
     - If ``true``, process all available channels; if ``false``, use ``[b_ch, e_ch)``.
   * - ``c_range``
     - int
     - channels
     - Subarray aperture length (number of receiver channel intervals per virtual source).
   * - ``dr``
     - float
     - m
     - Physical channel spacing along the fiber cable or array.
   * - ``step``
     - int
     - channels
     - Channel stride between consecutive virtual-source positions.
   * - ``cc_len``
     - float
     - s
     - Correlation time-window length per segment.
   * - ``time_len``
     - float
     - s
     - Duration per input recording file.
   * - ``time_step``
     - float
     - s
     - Time-step stride between consecutive correlation windows (overlap occurs when ``time_step < cc_len``).
   * - ``time_range``
     - float
     - s
     - Half-lag range retained in the saved NCF (must satisfy ``time_range < cc_len / 2``).
   * - ``samplerate``
     - float
     - Hz
     - Raw waveform sampling rate (validated against HDF5 metadata when available).
   * - ``samplerate_in_use``
     - float
     - Hz
     - Working sampling rate after integer-factor anti-aliased decimation.
   * - ``freqmin``
     - float
     - Hz
     - Lower corner frequency of the bandpass filter.
   * - ``freqmax``
     - float
     - Hz
     - Upper corner frequency of the bandpass filter.
   * - ``freq_norm``
     - str
     - method
     - Spectral normalization method (e.g., ``rma`` running-mean average or ``onebit``).
   * - ``smooth_N``
     - int
     - FFT bins
     - Half-width of the spectral running-mean smoothing window for ``rma`` normalization.
   * - ``substack``
     - bool
     - bool
     - Whether to enable sub-stacking across time windows.
   * - ``files_num``
     - int
     - files
     - Maximum number of input files to process.
   * - ``meta_flag``
     - bool
     - bool
     - Whether an external channel-location metadata file is provided.
   * - ``meta_file``
     - str
     - file path
     - Path to the external channel-location file (ignored when ``meta_flag`` is ``false``).
   * - ``STA``
     - bool
     - bool
     - Whether to include external seismic-station data in cross-correlation.
   * - ``sta_file``
     - str
     - file path
     - Path to seismic-station waveform data (used only when ``STA`` is ``true``).

Workflow
--------

|cc|

.. list-table:: Cross-Correlation Workflow Overview
   :header-rows: 1
   :widths: 30 70

   * - Stage
     - Core Function
   * - Parameter Loading
     - Select a YAML file (**Browse**) and load parameters (**Paraload**)
   * - Computation Launch
     - Start GPU/CPU cross-correlation (**Run CC**)
   * - Metadata Verification
     - Inspect detected start/end time, sampling rate, and channel count in **Data Properties**
   * - Real-Time Visualization
     - Browse virtual-source gathers (**last** / **next** / **Plot**) in ``line`` or ``imshow`` mode
   * - Common-Mode Noise Suppression
     - Define time-domain muting boundaries (**CUT**) on positive and negative lags
   * - Safe Termination
     - Stop computation cleanly after the current window (**Stop CC**)
   * - Result Export
     - Save computed CCF cube and metadata to HDF5 (**Save cc files**)

Detailed Operational Procedure
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Parameter Loading**: Click **Browse** to select a YAML configuration file
   (such as ``example.yaml``) and click **Paraload** to populate the
   ``KEY | Value | Unit`` table. Parameters can be edited directly in the table
   before starting computation.
2. **Cross-Correlation Computation**: Click **Run CC**. DISpy validates the
   input files and metadata, logs warnings if any HDF5 attributes conflict,
   and updates the progress bar and log panel (**Running text**) as windows
   are processed. If no CUDA/CuPy GPU runtime is available, computation runs
   on the CPU backend automatically.
3. **Data Attribute Verification**: After loading the first file, the **Data
   Properties** panel displays start time, end time, actual sampling rate, and
   channel count for sanity checking.
4. **Visualization and Navigation**: Click **Plot** (or enter a channel index)
   and use **last** / **next** to step through virtual sources. Switch between
   ``line`` and ``imshow`` display modes using the plot-toolbar toggle.
5. **Time-Domain Cut (Noise Suppression)**: Toggle **CUT** on the CC canvas,
   left-click to place muting points (at least two points in both positive and
   negative time windows) or right-click to delete the nearest point, then
   click the panel **CUT** button to confirm. These cut points can be applied
   directly during downstream dispersion imaging via **USE CUT**.
6. **Termination and Export**: Click **Stop CC** to terminate safely after the
   active window, or click **Save cc files** to export the CCF cube and
   parameters to an HDF5 file (default ``cc_temp.h5``).
