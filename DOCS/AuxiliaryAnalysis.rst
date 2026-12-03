Auxiliary Analysis
==================

.. |auxiliary| image:: ../FIGS/auxiliary.png
   :width: 100%

The **Free Show** panel in the main window provides a **View** drop-down menu
(``FK``, ``Sensitivity``, and ``Beamforming``) for spatial-spectral diagnostics
and forward sensitivity analysis on the active cross-correlation gather or
inverted velocity model.

|auxiliary|

F–K Analysis and Interactive Filtering (``FK``)
-----------------------------------------------

When **View** is set to ``FK``, clicking **FK** computes and displays the 2D
frequency–wavenumber (:math:`f\text{-}k`) spectrum of the currently selected
virtual-source cross-correlation panel. If an active time-domain cutpoint is
present from the CC viewer, it is applied prior to the transform.

Interactive :math:`f\text{-}k` filtering is controlled via the toolbar buttons:

- **PICK** (toggle): When active, left-click on the :math:`f\text{-}k` plot
  to add mask vertices and right-click to remove the nearest vertex.
- **CUT**: Builds the :math:`f\text{-}k` filter mask from the picked points,
  applies it to the 2D spectrum, transforms back to the space–time domain, and
  updates the active cross-correlation panel.

Sensitivity Kernel Computation (``Sensitivity``)
------------------------------------------------

When **View** is set to ``Sensitivity`` (and an inverted velocity model is
available in memory), the panel evaluates local ``srfker96``-style finite-difference
phase-velocity sensitivity kernels with respect to model parameters:

- Layer thickness: :math:`\partial \ln c / \partial \ln d`
- P-wave velocity: :math:`\partial \ln c / \partial \ln \alpha`
- S-wave velocity: :math:`\partial \ln c / \partial \ln \beta`
- Density: :math:`\partial \ln c / \partial \ln \rho`

Enter a target station/channel index in the station text box (or leave it blank
to use the currently displayed channel) and trigger the plot action. In the
current GUI workflow, fundamental-mode (``mode = 0``) kernels for all four
parameter types are plotted together against depth.

Beamforming (``Beamforming``)
-----------------------------

When **View** is set to ``Beamforming``, selecting the analysis trigger
computes an array beamforming spectrum from the current 2D receiver–time
cross-correlation gather (applying any active CC cutpoint first). The phase
velocity search bounds are read from ``vmin`` and ``vmax`` (in m/s) in the
active dispersion/CC parameters.
