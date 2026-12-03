.. |logo| image:: ../FIGS/logo.png
   :height: 200

DISpy
=====

|logo|

**DISpy** is a Python 3.10+ PyQt5 desktop application and modular processing
toolkit for Distributed Acoustic Sensing (DAS) and dense-array surface-wave
ambient-noise imaging. It unifies data loading and metadata validation
(HDF5, TDMS, and SAC), ambient-noise cross-correlation, surface-wave
dispersion imaging (Phase-Shift, :math:`f\text{-}k`, and CC-FJ), U-Net assisted
and interactive manual dispersion picking, 1D/2D shear-wave velocity
(:math:`V_s`) inversion (CPU damped least-squares Monte Carlo and PyTorch
automatic differentiation), and auxiliary spatial-spectral analysis
(:math:`f\text{-}k` filtering, sensitivity kernels, and beamforming).

GPU acceleration via CUDA and CuPy/PyTorch is supported across heavy
computational stages, with automatic CPU-only fallbacks when no NVIDIA GPU or
CUDA runtime is present.

- Source repository: `DISpy-public on GitHub <https://github.com/shr1998/DISpy-public>`_
- Reference dataset: `Mendeley Data (DOI: 10.17632/6stx9wytt9.1) <https://doi.org/10.17632/6stx9wytt9.1>`_

Contents
--------

.. toctree::
   :maxdepth: 3

   Installation
   QuickStart
   UI_intro
   CrossCorrelation
   disp_cal
   AuxiliaryAnalysis
   inv
   DataFormat

If you have any questions, please contact `<shr0928@mail.ustc.edu.cn>`_.
