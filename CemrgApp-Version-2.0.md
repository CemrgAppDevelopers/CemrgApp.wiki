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
- Qt 5.11.1
- MITK 2018.04.2

Prerequisites
-------------
To run all of CemrgApp v2.0 specialised modules, such as the machine learning pipeline for scar quantification, Docker is required to be installed on the user's computer. We also use Docker to expand and collaborate with other centres' software. A more detailed explanation for downloading and configuring Docker can be found in this wiki, under the [prerequisites section](Prerequisites-for-v2.0).

Known Issues
------------
Please note that [a bug in MITK v2018.04.2](https://phabricator.mitk.org/T26451) prevents the DICOM reader from working correctly. This should be addressed in an upcoming release of MITK, but unfortunately at this moment CemrgApp executable binaries for macOS struggle with some DICOM datasets. If you find yourself with this problem, CemrgApp still functions normally and can read NIfTI (.nii) files with ease. Our suggestion would be for you to convert your DICOMs into NIFTIs externally and then use them directly in CemrgApp. A good python based alternative for this is [dicom2nitfi](https://pypi.org/project/dicom2nifti), available through CemrgApp, pip, and conda installations.

If the alternative dicom2nifti is not available, then you can try the DICOM dictionary workaround: 
+ Download the file: [dicom.dic](https://raw.githubusercontent.com/InsightSoftwareConsortium/DCMTK/master/dcmdata/data/dicom.dic) 
+ Open a Terminal
+ Type `export DCMDICTPATH=/path/to/dicom.dic` 
+ Start CemrgApp from Terminal: `/Applications/CemrgApp/CemrgApp.app/Contents/MacOS/CemrgApp`

You can also check our more detailed [step by step guide](https://github.com/CemrgAppDevelopers/CemrgApp/wiki/Workaround-for-DICOM-dictionary-problem-(CemrgApp-v2.X-on-macOS)). 
