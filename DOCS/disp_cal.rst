.. |disp| image:: ../FIGS/disp.png
   :height: 400

.. |picked| image:: ../FIGS/picked.png
   :height: 340

Dispersion Calculation and Picking
==================================

Module Overview
---------------

The dispersion module transforms noise cross-correlation gathers from the
space–time domain into frequency–phase-velocity (:math:`f\text{-}v`) dispersion
spectra and extracts dispersion curves manually or with U-Net assistance.

DISpy supports **three GUI dispersion imaging methods** selectable from the
method combo box (or ``disp.method`` in YAML):

- ``Phaseshift`` — Phase-shift slant-stack transform (CuPy GPU with NumPy CPU fallback).
- ``FK`` — 2D :math:`f\text{-}k` transform mapped onto the :math:`f\text{-}v` grid.
- ``cc_fj`` — Frequency–Bessel (:math:`F\text{-}J`) cross-correlation dispersion imaging.

In addition, ``MFJ_cal`` (modified frequency–Bessel) is implemented in
``dispy/disp_cal.py`` for programmatic/benchmark workflows.

Parameter Reference and Physical Units
--------------------------------------

Parameters are configured in the ``disp`` section of the YAML file and shown
in the **Disp Params** table (``KEY | Value | Unit``).

When a DISpy CCF HDF5 file is loaded via **cc_load** (or computed in the same
session), ``dispy/dispersion_params.py`` automatically inherits acquisition and
array-geometry fields (``cc_len``, ``dr``, ``step``, ``c_range``,
``samplerate``, ``samplerate_in_use``, ``delta``/``dt``) from the CCF metadata
while keeping user dispersion search bounds (``fmin``, ``fmax``, ``vmin``,
``vmax``, ``time_range``).

.. list-table:: ``disp`` Parameters and Units
   :header-rows: 1
   :widths: 22 16 18 44

   * - Parameter
     - Type
     - Physical Unit
     - Description
   * - ``range``
     - list[int]
     - channel index
     - ``[start, end]`` range of virtual-source indices (relative to the first computed source) included in dispersion imaging.
   * - ``fmin``
     - float
     - Hz
     - Minimum frequency of the dispersion grid.
   * - ``fmax``
     - float
     - Hz
     - Maximum frequency of the dispersion grid.
   * - ``df``
     - float
     - Hz
     - Frequency grid increment.
   * - ``vmin``
     - float
     - m/s
     - Minimum phase velocity of the search grid.
   * - ``vmax``
     - float
     - m/s
     - Maximum phase velocity of the search grid.
   * - ``dv``
     - float
     - m/s
     - Phase-velocity grid increment.
   * - ``dt``
     - float
     - s
     - Working CCF sampling interval (``1 / samplerate_in_use``).
   * - ``cc_len``
     - float
     - s
     - Correlation window length of the input CCF gather.
   * - ``time_range``
     - float
     - s
     - One-sided lag window used for dispersion calculation.
   * - ``dr``
     - float
     - m
     - Receiver channel spacing.
   * - ``c_range``
     - int
     - channels
     - Subarray aperture length in channel intervals.
   * - ``step``
     - int
     - channels
     - Channel stride between adjacent virtual-source panels.
   * - ``Part``
     - str
     - branch
     - Lag branch used for dispersion imaging: ``causal``, ``noncausal`` (or ``acausal``), or ``both`` (``symmetric``).
   * - ``method``
     - str
     - algorithm
     - Dispersion imaging algorithm: ``Phaseshift``, ``FK``, or ``cc_fj``.
   * - ``save_path``
     - bool / str
     - flag / path
     - Whether/where to write intermediate dispersion outputs.

Workflow
--------

|disp|

.. list-table:: Dispersion Workflow Overview
   :header-rows: 1
   :widths: 28 72

   * - Stage
     - Core Function
   * - Data Preparation
     - Compute CC in the current session or load a saved CCF file (**cc_load**)
   * - Parameter Loading
     - Load ``disp`` settings from YAML (**Para load**) and verify inherited units
   * - Method & Cut Selection
     - Choose ``Phaseshift``, ``FK``, or ``cc_fj``; optionally toggle **USE CUT**
   * - Dispersion Computation
     - Run dispersion imaging (**Run DISP**) and inspect via **PlotDISP** / **last** / **next**
   * - Curve Picking & QC
     - Pick manually on **Disp Show** (**PICK**) or run U-Net assisted picking (**pick_ML**)
   * - Export
     - Save dispersion spectra (**save**) and picked curves (**Save disp** / text export)

Detailed Operational Procedure
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Data Preparation**: If cross-correlation was run in the same session,
   the CCF cube is already in memory. Otherwise, click **cc_load** to open a
   saved CCF HDF5 file (e.g., ``cc_temp.h5``).
2. **Parameter Loading**: Click **Para load** to load the ``disp`` section of
   your YAML file. Acquisition geometry fields are synchronized automatically
   with the active CCF metadata.
3. **USE CUT Toggle**: On the **Disp Show** toolbar, **USE CUT** (shown as
   ``CUT ✔`` when enabled or ``CUT ✖`` when disabled) controls whether time-domain
   cut points defined in the CC viewer are applied before computing dispersion
   spectra.
4. **Compute and Inspect**: Select the imaging method (``Phaseshift``, ``FK``,
   or ``cc_fj``) and click **Run DISP**. Once finished, enter a channel index
   or click **PlotDISP**, and browse panels with **last** / **next**.
5. **Manual Picking**: Ensure **PICK** is enabled on the **Disp Show** toolbar.
   Left-click to add dispersion points and right-click to delete the nearest
   point.
6. **Experimental U-Net Assisted Picking (pick_ML)**: Click **pick_ML** to open
   the Pick Window:

   |picked|

   - Click **Browse** to select a ``UNet(6)`` checkpoint (default
     ``models/unet1.pth``) and click **Model Load**.
   - Click **PICK** to segment dispersion energy bands and extract centerlines
     via ``dispy/dispersion_centerline.py``.
   - Use **PlotDISP**, **last**, and **next** to inspect the extracted points,
     then return to the main **Disp Show** canvas for manual quality control
     (extending truncated branches or removing spurious points) before
     inversion.

7. **Saving and Exporting**:

   - Click **save** to export raw dispersion energy spectra and metadata to HDF5
     (default ``disp_temp.h5``).
   - Click **Save disp** to save picked dispersion curves to a pickle
     dictionary (default ``pick_temp.pkl``). Picked curves can also be
     exported as per-channel text files (``dispersion_<key>.txt``).
   - Click **disp_load** to reload previously saved ``pick_temp.pkl`` and
     ``disp_temp.h5`` files.
