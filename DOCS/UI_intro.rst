UI Overview
===========

.. |main| image:: ../FIGS/main.png
   :height: 300

.. |inv| image:: ../FIGS/inv.png
   :height: 300

.. |pick| image:: ../FIGS/pick.png
   :height: 300

.. note::

   The UI screenshots below show the baseline layout. Updated screenshots
   reflecting the three-column parameter unit tables and auxiliary controls
   will be refreshed once the final release UI is frozen.

Main Window
-----------

The main window integrates cross-correlation computation, dispersion imaging
and picking, and auxiliary spatial-spectral analysis in one workspace:

- **Cross-Correlation Panel**: Loads YAML parameters into a three-column
  ``KEY | Value | Unit`` table, inspects HDF5/TDMS/SAC data properties, runs
  or stops cross-correlation (**Run CC** / **Stop CC**), plots virtual-source
  gathers in ``line`` or ``imshow`` mode, applies interactive time-domain
  **CUT** muting, and exports CCF gathers (**Save cc files**).
- **Dispersion Panel**: Inherits acquisition geometry from loaded CCF data or
  YAML, computes dispersion spectra using ``Phaseshift``, ``FK``, or
  ``cc_fj`` (**Run DISP**), toggles **USE CUT** (displayed as ``CUT ✔`` /
  ``CUT ✖``) to apply CC cut points, supports interactive manual **PICK**, and
  launches the automatic picking or inversion windows.
- **Auxiliary Analysis Panel (Free Show)**: Provides a **View** selector
  switching between **FK** (interactive :math:`f\text{-}k` spectrum and
  filtering), **Sensitivity** (depth sensitivity kernels), and **Beamforming**.

|main|

Inversion Window
----------------

The inversion window is a five-panel interface for 1D/2D :math:`V_s` inversion
and profile visualization:

- **Inversion Hyperparameters**: Displays ``inv_para`` in a ``KEY | Value | Unit``
  table.
- **Initial Velocity Model Table**: Displays layer bounds with explicit
  physical units: ``d (km)``, ``Vs (m/s)``, and ``density (g/cm³)``, with
  **add layer** and **remove layer** controls.
- **Dispersion Fitting & 1D Velocity Panels**: Stream live dispersion curve
  fits and intermediate 1D velocity models during inversion.
- **2D Profile Canvas**: Stitches inverted 1D models into a 2D :math:`V_s`
  section (**plot**), supports single-station re-inversion (**single inv**),
  and saves/reloads inversion archives (**save** / **load**).

|inv|

Automatic Dispersion Picking Window
-----------------------------------

The automatic picking window loads a trained ``UNet(6)`` PyTorch checkpoint
(default ``models/unet1.pth``), segments dispersion energy bands across computed
images, extracts mode centerlines, and returns ``(frequency, phase velocity)``
points to the main dispersion canvas for visual inspection and manual quality
control.

|pick|
