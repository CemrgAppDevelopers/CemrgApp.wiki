Available Workflows
-------------------
- Motion Quantification
- Anatomical Measurements
- Scar Quantification
- Morphological Measurements
- Electrophysiology Simulations

Supported Platforms
-------------------
- Linux
- macOS
- Microsoft Windows

Requirements
------------
- CMake 3.16 or newer
- Qt 5.12.0
- MITK 2018.04.2

Prerequisites
-------------
To run all of CemrgApp v2.0 specialised modules, such as the machine learning pipeline for scar quantification, Docker is required to be installed on the user's computer. We also use Docker to expand and collaborate with other centres' software. A more detailed explanation for downloading and configuring Docker can be found in this wiki, under the [prerequisites section](Prerequisites-for-v2.0).

Known Issues
------------
Please note that [a bug in MITK v2018.04.2](https://phabricator.mitk.org/T26451) prevents the DICOM reader from working correctly. This should be addressed in an upcoming release of MITK, but unfortunately at this moment CemrgApp executable binaries for macOS struggle with some DICOM datasets.