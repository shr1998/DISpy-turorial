.. |inv| image:: ../FIGS/inved.png
   :height: 400

Inversion
=========

Module Overview
---------------

The inversion module performs 1D and 2D shear-wave velocity (:math:`V_s`)
inversion from picked dispersion curves. Clicking **inv** in the main window
opens the five-panel Inversion Window:

- **Inversion Parameter Table** (``inv paras``): Displays ``inv_para`` in a
  ``KEY | Value | Unit`` table.
- **Initial Velocity Model Table** (``init model range``): Displays and edits
  layer bounds with explicit units.
- **Dispersion Fitting Window** (``Disp_Inv_Process``): Shows observed vs.
  predicted dispersion curves during optimization.
- **1D Velocity Evolution Window** (``Vel_Inv_Process``): Shows current and
  candidate 1D :math:`V_s` depth profiles.
- **2D Profile Canvas** (``Vs Profile``): Stitches 1D results into a 2D
  shear-wave velocity cross-section.

Inversion Backends (``ls`` Parameter)
-------------------------------------

DISpy supports two inversion engines selected by the ``ls`` boolean parameter:

- ``ls: true`` — **CPU Damped Least-Squares Monte Carlo** (``dispy/ls_inv.py``
  + ``gsurf96``): Multi-start adaptive damped least-squares inversion with
  automatic bad-channel retry and configurable monotonicity regularization
  (``mono_weight``). Supports both ``vs`` and ``vsandd`` (joint thickness and
  :math:`V_s`) inversion.
- ``ls: false`` — **PyTorch Automatic Differentiation (AD)** (``dispy/SDI.py``):
  Gradient-based optimization supporting ``cuda`` or ``cpu`` execution and
  batched multi-subarray inversion.

.. important::

   **Layer Table Physical Units**: In the **init model range** table, layer
   thickness ``d`` is specified in **km**, shear-wave velocity ``Vs`` is
   specified in **m/s**, and ``density`` is specified in **g/cm³**. Internally,
   DISpy converts :math:`V_s` to **km/s** for the forward dispersion solver
   (``gsurf96`` / PyTorch forward engine) and Brocher :math:`V_p/\rho`
   empirical relations.

Parameter Reference and Physical Units
--------------------------------------

.. list-table:: ``inv_para`` Parameters and Units
   :header-rows: 1
   :widths: 24 14 16 46

   * - Parameter
     - Type
     - Physical Unit
     - Description
   * - ``ls``
     - bool
     - engine flag
     - ``true`` for CPU damped least-squares Monte Carlo (``dispy/ls_inv.py``); ``false`` for PyTorch automatic differentiation (``dispy/SDI.py``).
   * - ``device``
     - str
     - device
     - Computation device for AD inversion: ``cuda`` or ``cpu``.
   * - ``optimizer``
     - str
     - algorithm
     - PyTorch optimizer used when ``ls`` is ``false``: ``Adam``, ``AdamW``, or ``SGD``.
   * - ``lr``
     - float
     - step size
     - Initial learning rate for PyTorch AD optimization.
   * - ``es``
     - float
     - tolerance
     - Early-stopping loss improvement threshold.
   * - ``iter_max``
     - int / float
     - iterations
     - Maximum number of optimization iterations per run.
   * - ``step_size``
     - int
     - iterations
     - Learning-rate scheduler decay interval.
   * - ``gamma``
     - float
     - factor
     - Multiplicative learning-rate decay factor applied every ``step_size`` iterations.
   * - ``inv_object``
     - str
     - target
     - Target inversion parameterization: ``vs`` (velocity only) or ``vsandd`` (joint :math:`V_s` and layer thickness).
   * - ``max_mode``
     - int
     - modes
     - Maximum number of surface-wave dispersion modes considered (default ``3``).
   * - ``vsrange``
     - list[float]
     - ratio
     - Dimensionless multiplicative bounds ``[min_factor, max_factor]`` applied to the initial :math:`V_s` model (e.g., ``[0.9, 1.2]``), not absolute velocity in m/s.
   * - ``inittal_method``
     - str
     - relation
     - Empirical relation for :math:`V_p` and density from :math:`V_s`: ``Brocher`` (default) or ``Poisson``.
   * - ``init_model_depth``
     - float
     - m
     - Total depth of the automatically constructed starting velocity model (not individual layer thickness).
   * - ``model_num``
     - int
     - models
     - Number of initial candidate models / multi-start realizations.
   * - ``retry_bad_channel``
     - bool
     - bool
     - Whether poorly fitted channels automatically trigger a broadened retry.
   * - ``retry_nstart_factor``
     - float
     - ratio
     - Multiplier on ``model_num`` during bad-channel retry (default ``1.8``).
   * - ``retry_vsrange_expand``
     - float
     - ratio
     - Fractional expansion of ``vsrange`` bounds during retry (default ``0.18``).
   * - ``retry_thickness_expand``
     - float
     - ratio
     - Fractional expansion of thickness bounds during retry (default ``0.12``).
   * - ``mono_weight``
     - float
     - weight
     - Optional monotonicity regularization weight in ``dispy/ls_inv.py`` (default ``0.12``; set ``0.0`` to disable monotonic penalty for low-velocity-layer inversion).
   * - ``fmin`` / ``fmax``
     - float
     - Hz
     - Frequency bounds synchronized with the active dispersion configuration.
   * - ``vmin`` / ``vmax``
     - float
     - m/s
     - Phase-velocity bounds synchronized with the active dispersion configuration.
   * - ``step``
     - int
     - channels
     - Spatial step between inverted virtual-source stations.

.. note::

   In the current codebase (``example.yaml``, ``dispy/main.py``, and
   ``dispy/SDI.py``), the empirical relation key is spelled
   ``inittal_method``. Keep this exact key name in YAML files so the parameter
   is recognized by DISpy.

Workflow
--------

|inv|

.. list-table:: Inversion Workflow Overview
   :header-rows: 1
   :widths: 28 72

   * - Stage
     - Core Function
   * - Data Preparation
     - Pick dispersion curves manually or with **pick_ML**, or load via **disp_load**
   * - Window Initialization
     - Click **inv** in the main window to open the Inversion Window and auto-build starting models
   * - Model Adjustment
     - Edit layer thickness (km), :math:`V_s` bounds (m/s), and density (g/cm³); use **add layer** / **remove layer**
   * - Parameter Loading
     - Review ``inv_para`` in the table or click **load** to reload parameters
   * - Inversion Execution
     - Click **run inversion** for all stations, or **single inv** for the currently selected station
   * - 2D Profile & Export
     - Click **plot** to render the 2D :math:`V_s` section; **save** / **load** results (``inv_res.pkl`` & ``inv_pro_inter.pkl``)

Detailed Operational Procedure
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

1. **Data Preparation**: Ensure valid picked dispersion curves are loaded
   (either picked in the current session or loaded with **disp_load**), then
   click **inv** in the main window.
2. **Initial Model Construction**: DISpy interpolates the picked curves and
   builds a default layered starting model down to ``init_model_depth`` (in m).
   You can adjust layer count via **add layer** / **remove layer** and edit
   bounds directly in the table (``d`` in km, ``Vs`` in m/s, ``density`` in
   g/cm³).
3. **Run Inversion**: Click **run inversion** to invert all picked stations
   sequentially (``ls: true``) or in batches (``ls: false``). Progress is
   tracked by the progress bar while **Disp_Inv_Process** and
   **Vel_Inv_Process** update live.
4. **Single-Station Re-Inversion (``single inv``)**: Enter a station index in
   the station selector box and click **single inv** to re-run inversion for
   that individual station after refining its starting model or parameters.
5. **2D Profile Visualization and Saving**:

   - Click **plot** (or **Plot Inv** in the main window) to interpolate and
     display the 2D :math:`V_s` cross-section.
   - Click **save** to write two pickle archives: the gridded 2D section
     (default ``inv_pro_inter.pkl``) and the 1D station model dictionary
     (default ``inv_res.pkl``).
   - Click **load** to reload a saved ``inv_res.pkl`` archive for plotting.
