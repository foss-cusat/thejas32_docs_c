# VEGA Processor Documentation

Sphinx (reStructuredText) documentation for the **VEGA family of RISC-V microprocessors** and related THEJAS32/THEJAS64 SoCs, developed by [C-DAC](https://www.cdac.in/) under India's MeitY-funded Microprocessor Development Programme.

Covers SoC architecture and address maps, board bring-up/setup, and the C-DAC VEGA SDK (building, flashing, Eclipse IDE usage, licensing).

## Structure

```
source/
  index.rst          # master toctree
  socoverview/       # microprocessor & SoC details, address map, boards
  boardsetup/        # board install, setup, pinmap, configure
  sdkuserguide/       # SDK installing, building, running, Eclipse, license
  linuxOnVega.rst
  remote-access.rst
```

Hardware reference files (datasheets, pinout, flash programming manual, OrCAD library, footprint drawing) are committed at the repo root.

## Building locally

Requires Python 3 and Sphinx.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -U sphinx sphinxcontrib-images
make html
```

Output is written to `build/html/`. Open `build/html/index.html` in a browser.

## Hosting

Built and deployed automatically to **GitHub Pages** via [`.github/workflows/docs.yml`](.github/workflows/docs.yml) on every push to `master`. Live at: https://foss-cusat.github.io/thejas32_docs_c/

## Related links

- VEGA SDK: https://gitlab.com/cdac-vega/
- SDK API docs: https://cdac-vega.gitlab.io/vega-sdk
