# The Legacy Hardware
Though the physical hardware is unavailable, [Figure 2](#fig2) displays the exact architectural design of the original configuration. The image processing is executed on a host machine, such as a desktop or laptop, while the object to be scanned is positioned on the rotating plate. The subsequent section will focus exclusively on the hardware's operational mechanics.

## Hardware description
Controlling components:
- Laser
- Camera
- Stepper Motor
- Rotating Plate
- Arduino
- Linux based system(The host system)

Static components:
- Base plate
- Camera stand/holder
- Laser stand/holder

### The role of Arduino
The Arduino microcontroller provides direct control over the laser and the stepper motor responsible for rotating the plate. Precise timing and coordinated movement are essential, achieved through serial communication with the host machine. Note that the host machine handles all camera operations; these functions are separate from the tasks assigned to the Arduino.

The arduino source code can be found under [ScannerFirmware repository](https://github.com/akshay-c/ScannerFirmware). The code is pretty basic and gets the job done.

### The Camera
Specialized cameras with native 3D support are not required. The system can successfully extract 3D data using a conventional webcam connected to the host machine.

### The Laser
The system employs a line-generating red laser module for structured light projection. The laser is mounted at a 45&deg; angle. The angled laser pointer's placement is clearly illustrated in [Figure 1](#fig1).

### The Stepper motor and the Rotating plate
The object platform is rotated by a simple stepper motor. While the motor showed a slight rotational offset per 360&deg; turn, its main objective was to ensure a full view of the object for scanning.

# Reference Images

<figure id="fig1">
  <img src="images/IsometricViewv1.png" alt="Isometric view of 3dScanner" style="width:100%">
  <figcaption>Figure 1: Isometric view of 3dScanner.</figcaption>
</figure>

<figure id="fig2">
  <img src="images/CompleteSetupV1.jpg" alt="The Complete Setup v1" style="width:100%">
  <figcaption>Figure 2: Complete hardware Setup of version1.</figcaption>
</figure>
