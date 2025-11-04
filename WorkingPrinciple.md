# Working of 3dScanner

## Setting the Baseline

To establish the projection baseline, place an object with a known flat surface (e.g., a cube or rectangular box) on the Rotating Plate. Position the object so that the projected laser line spans its entire height. Use the 'Laser On' button on the User Interface (UI) to validate proper alignment. Once alignment is confirmed, click the 'Set Ref Axis' button to define the zero reference axis. This projected line serves as the default reference if the scanner fails to detect the object.

## Initiating a Scan

With the baseline established, the system is ready for scanning. Place the target object on the Rotating Plate, and then click the 'Get Data Points' button on the UI to begin data acquisition.
 
## The Scanning Process 

The camera captures two images:
- one with the laser beam projected and
- one without.

3D data points are extracted by analyzing the difference between these images relative to the expected projection.

## Scanned Samples

Samples of objects scanned during the Proof of Concept (POC) phase are located in the 'Samples' directory.