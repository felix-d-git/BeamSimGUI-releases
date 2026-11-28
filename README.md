# BeamSimGUI

**Deutsch:** [README.de.md](README.de.md)

A Windows desktop app for Monte Carlo particle transport simulations with TOPAS/Geant4 that does not require writing parameter files.
You build the setup, start the run and look at the results, all in one window.

![Konstruktion → Lauf → Ergebnisse](docs/screenshots/demo.gif)

> **For research and teaching only. Not for clinical use.**
> BeamSimGUI is an independent project. It is not affiliated with or endorsed by the TOPAS or Geant4 collaborations.

## Download

Get the installer from [Releases](../../releases/latest): `BeamSimGUI_<version>_x64-setup.exe`.

- **Requirements:** Windows 11, or Windows 10 version 2004 or later. You also need:
  - virtualization enabled in the BIOS;
  - about 10 GB of free disk space;
  - internet access for a one-time download of about 1.9 GB.
- **No administrator rights** are needed.
- **The installer is not code-signed yet**, so Windows SmartScreen may warn you. Before running it, compare its checksum with the `.sha256` file attached to the release:
  ```powershell
  Get-FileHash .\BeamSimGUI_<version>_x64-setup.exe -Algorithm SHA256
  ```
- **Updates** are offered inside the app and are verified with a minisign signature before they are installed.
- **On first start**, a setup wizard sets up WSL and the Linux runtime. It then downloads the Geant4 physics data directly from CERN.

## What it can do

### Projects
All projects are listed with their most recent run. From here you can create a project, start one from a template, import one, or jump straight to the results.

![Projects](docs/screenshots/01-projekte.png)

### Build the setup
You can define these in a scene tree:
- the beam;
- objects and materials;
- detectors.

Changes appear immediately in a true-to-scale XZ view. Validation messages flag problems before you run anything.

![Setup 2D](docs/screenshots/02-konstruktion.png)

The same scene in 3D:

![Setup 3D](docs/screenshots/03-konstruktion-3d.png)

### Run
A *Test run* measures how fast the setup simulates and estimates the total duration. Long runs are split into packages of about 10 minutes each. You can pause, stop and resume a run at any time.

![Run](docs/screenshots/04-lauf.png)

### Results
- **Spectra** for each detector.
- **Value vs. distance**.
- **Energy-resolved maps** with an energy window.

All values are normalized per history. Error bars show 1 σ, computed from the spread between packages. Any plot can be exported as PNG or CSV.

![Spectra](docs/screenshots/05-spektren.png)

![Map](docs/screenshots/06-karte.png)

### Parameter studies
A series varies one parameter, such as absorber thickness, and plots each detector against that parameter.

![Series](docs/screenshots/07-serie.png)

### Compare
You can overlay results from different runs or projects. Each curve can have its own scale factor, label and color.

![Compare](docs/screenshots/08-vergleich.png)

## Modes
- **Simple:** templates and the most important settings.
- **Advanced:**
  - nested geometry and more shapes;
  - custom materials;
  - point and volume sources with spectra;
  - choice of physics list;
  - custom scorers (fluence, dose, deposited energy and more);
  - particle tracks;
  - a run queue.

## Source code
This repository contains only the compiled releases and this overview. The source code is maintained privately.

## License
[MIT](LICENSE). The TOPAS/Geant4 runtime and the Geant4 data are subject to their own licenses and are not part of this repository.
