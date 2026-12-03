# DISpy User Manual

Official Sphinx documentation source for **DISpy**, a Python 3.10+ PyQt5 desktop application and processing toolkit for Distributed Acoustic Sensing (DAS) and dense-array surface-wave ambient-noise imaging.

- Software repository: <https://github.com/shr1998/DISpy-public>
- Contact: <shr0928@mail.ustc.edu.cn>

## Building Locally

Install documentation dependencies and build HTML pages with Sphinx:

```bash
pip install -r requirements.txt
sphinx-build -W --keep-going -b html DOCS _build/html
```
