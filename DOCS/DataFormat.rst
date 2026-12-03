Data Format Specification
=========================

Input Waveform Formats
----------------------

DISpy reads continuous DAS and seismic-array recordings in three formats:

1. **HDF5 (``.h5``, ``.hdf5``)** — Handled by ``dispy/h5_auto.py``. Supports
   both nested vendor hierarchies (e.g., ``Acquisition/Raw[0]/RawData``) and
   flat datasets. DISpy automatically:

   - Traverses the HDF5 tree to locate 2D numeric waveform datasets (time by
     channel).
   - Matches scoped attributes on the waveform dataset, its ancestor groups,
     and the file root with automatic unit parsing (e.g., sampling rate in Hz
     or kHz, channel spacing in m or mm).
   - Rejects non-waveform hardware clocks such as interrogator pulse rates
     (``daq_fs``) and gauge-length attributes.
   - Cross-checks sampling rate and sample count against start/end timestamps
     when present, logging warnings if metadata is missing or inconsistent.

   To inspect how DISpy resolves an HDF5 file before running cross-correlation:

   .. code-block:: bash

      python tools/data_processing/inspect_h5_metadata.py path/to/recording.h5

2. **TDMS (``.tdms``)** — Read via ``nptdms``.
3. **SAC (``.sac``)** — Read via ``obspy``.

YAML Configuration File
-----------------------

DISpy configurations use a YAML file containing three top-level sections:
``cc``, ``disp``, and ``inv_para`` (see ``example.yaml`` in the repository
root):

.. code-block:: yaml

   cc:
     datatype: H5
     data_path: ./data/DISpy_DAS_20220325_0000_0015.h5
     files_jug: single
     shape: DISpy_DAS_20220325_*.h5
     cc_len: 30          # s
     time_len: 900       # s
     c_range: 120        # channels
     dr: 2.0             # m
     step: 10            # channels
     outputdir: ./output/hefei-public-15min
     example_path: ./data/DISpy_DAS_20220325_0000_0015.h5
     time_step: 30       # s
     smooth_N: 10        # FFT bins
     freqmin: 2.0        # Hz
     freqmax: 40.0       # Hz
     b_ch: 620           # channel index
     e_ch: 742           # exclusive channel index
     freq_norm: rma
     substack: true
     samplerate: 100     # Hz
     samplerate_in_use: 100  # Hz
     whole_array: false
     files_num: 1
     time_range: 15      # s
     STA: false

   disp:
     range: [0, 10]
     fmin: 2.0           # Hz
     fmax: 40.0          # Hz
     vmin: 150           # m/s
     vmax: 800           # m/s
     dv: 5               # m/s
     df: 0.1             # Hz
     dt: 0.01            # s
     cc_len: 30          # s
     time_range: 15      # s
     save_path: false
     dr: 2.0             # m
     Part: causal
     c_range: 120        # channels
     method: Phaseshift
     step: 10            # channels

   inv_para:
     lr: 0.14
     optimizer: Adam
     es: 1.0e-08
     step_size: 20
     gamma: 0.82
     iter_max: 100.0
     inv_object: vs
     max_mode: 3
     vsrange: [0.9, 1.2] # dimensionless multipliers
     inittal_method: Brocher
     init_model_depth: 60.0  # m
     model_num: 100
     retry_bad_channel: true
     retry_nstart_factor: 1.8
     retry_vsrange_expand: 0.18
     retry_thickness_expand: 0.12
     ls: true
     device: cuda
     fmin: 0.01          # Hz
     fmax: 8             # Hz
     vmin: 100           # m/s
     vmax: 1000          # m/s
     step: 20            # channels

Output and Intermediate File Formats
------------------------------------

.. list-table:: DISpy Output Artifacts
   :header-rows: 1
   :widths: 24 16 60

   * - Default Filename
     - Format
     - Internal Schema and Contents
   * - ``cc_temp.h5``
     - HDF5
     - Dataset ``/data`` with shape ``(n_sources, n_offsets, n_lags)`` and ``attrs['dtype']``, plus group ``/params`` storing acquisition and processing parameters.
   * - ``disp_temp.h5``
     - HDF5
     - Dataset ``/data`` containing stacked dispersion energy matrices, plus group ``/params`` including ``extent`` (``[fmin, fmax, vmin, vmax]``) and ``disp`` settings.
   * - ``pick_temp.pkl``
     - Pickle
     - Python ``dict`` mapping station/channel keys (e.g., ``"620"``) to 2D NumPy arrays of ``(frequency [Hz], phase_velocity [m/s])`` picks.
   * - ``dispersion_<key>.txt``
     - Plain text
     - Exported per-station picked curve with 3 whitespace-separated columns: ``frequency``, ``phase_velocity``, and weight ``1.0`` (``%.6f``).
   * - ``inv_res.pkl``
     - Pickle
     - Dictionary with keys ``"vs_models"`` (2D array of 1D :math:`V_s` profiles), ``"thickness_models"`` (per-station thickness dict in km), and ``"inv_object"``.
   * - ``inv_pro_inter.pkl``
     - Pickle
     - Dictionary with keys ``"grid"`` (interpolated 2D :math:`V_s` profile), ``"inv_object"``, and ``"thickness_all"``.
   * - ``models/unet1.pth``
     - PyTorch
     - Model checkpoint ``state_dict`` compatible with ``UNet(6)`` in ``dispy/unet.py`` (6 classes: background + 5 dispersion modes).
