Installation
============

Supported Operating Systems and Compute Modes
---------------------------------------------

- **Windows 10/11 (x64)**: Full PyQt5 desktop GUI, command-line workflows,
  CUDA 12.x GPU acceleration, and automatic CPU-only fallback. The primary
  tested Windows desktop profile uses **Python 3.10**, **CUDA Toolkit 12.8**,
  and a compatible NVIDIA driver (``>= 527.41``).
- **Linux (x64)**: Native Conda or Docker execution for CLI workflows,
  regression tests, CUDA 12.x GPU acceleration (driver ``>= 525.60``), and
  headless (``QT_QPA_PLATFORM=offscreen``) or X11 GUI execution.
- **CPU-Only Environments**: When no NVIDIA GPU, CUDA driver, or CuPy
  installation is available, DISpy automatically falls back to NumPy and
  PyTorch-CPU across data loading, cross-correlation, dispersion imaging,
  dispersion picking, and 1D/2D inversion.

Getting the Source Code
-----------------------

Clone the DISpy repository from GitHub:

.. code-block:: bash

   git clone --branch srl-reproducibility https://github.com/shr1998/DISpy-public.git
   cd DISpy-public

.. note::

   The final release tag/version name is pending. Until the release tag is
   published, use the ``srl-reproducibility`` branch on
   ``shr1998/DISpy-public`` as shown above.

Option A: Windows x64 One-Command Installer (CUDA 12.8 GPU)
-----------------------------------------------------------

1. **Verify GPU driver and CUDA Toolkit 12.8**:

   .. code-block:: powershell

      nvidia-smi
      nvcc --version

   ``nvidia-smi`` should list your NVIDIA GPU, and ``nvcc --version`` should
   report ``release 12.8``. Note that the CUDA version printed by
   ``nvidia-smi`` reflects driver support rather than the installed Toolkit
   version.

2. **Prepare 64-bit Python 3.10** (standalone CPython 3.10 or Conda) so that
   ``py -3.10 --version`` reports ``Python 3.10.x``.

3. **Run the setup script** from the repository root (containing ``main.py``):

   .. code-block:: powershell

      .\setup-windows.ps1

   To point to a specific 64-bit Python 3.10 interpreter:

   .. code-block:: powershell

      .\setup-windows.ps1 -Python 'C:\Path\To\Python310\python.exe'

   If Windows blocks the script after extracting a downloaded ZIP archive,
   inspect the script and run ``Unblock-File -LiteralPath .\setup-windows.ps1``
   first.

4. **Launch DISpy**:

   .. code-block:: powershell

      .\.venv\Scripts\python.exe main.py

Option B: Conda Environments (Windows / Linux x64)
--------------------------------------------------

Two validated Conda environment definitions are provided at the repository
root:

1. **CPU-only + PyQt5 GUI + CLI** (no NVIDIA GPU or CUDA required):

   .. code-block:: bash

      conda env create -f environment.yml
      conda activate dispy-py310

2. **CUDA 12.x GPU + PyQt5 GUI + CLI** (CuPy 13.x + PyTorch ``cu128``):

   .. code-block:: bash

      conda env create -f environment-gpu-cu12.yml
      conda activate dispy-py310-cu12

Launch the desktop interface from the activated environment:

.. code-block:: bash

   python main.py

Option C: Docker (Linux x64)
----------------------------

For reproducible headless execution or containerized deployment:

.. code-block:: bash

   # CPU-only / headless image (runs unit tests during build)
   docker build -t dispy:cpu .
   docker run --rm -e QT_QPA_PLATFORM=offscreen dispy:cpu python -m unittest discover -s /app/tests -v

   # Optional CUDA 12.x runtime base image
   docker build --build-arg BASE_IMAGE=nvidia/cuda:12.4.1-runtime-ubuntu22.04 -t dispy:cu12 .

Verifying the Installation
--------------------------

Run the regression test suite from the repository root:

.. code-block:: bash

   python -m unittest discover -s tests -v

Pretrained U-Net Weights (Optional Automatic Picking)
-----------------------------------------------------

The trained U-Net checkpoint is not tracked in Git because of file-size limits.
To use the automatic dispersion energy-band picker, place a compatible
``UNet(6)`` PyTorch ``state_dict`` checkpoint at:

.. code-block:: text

   models/unet1.pth

Alternatively, browse to any compatible ``.pth`` or ``.pt`` checkpoint directly
from the Pick Window. The reference checkpoint size is approximately 151 MB
with SHA-256 checksum:

.. code-block:: text

   DEFC4349BF5374331CAB3ECC069DFE2CD1617B61FBC85290EB35A93B4A787EBE

Building a Windows Executable (Optional)
----------------------------------------

With PyInstaller installed in the Windows environment, run:

.. code-block:: bash

   pyinstaller packaging/windows/DISpy.spec --distpath pyi_dist --workpath pyi_build

The packaged application is written to ``pyi_dist/DISpy/``.
