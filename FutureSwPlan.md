# Software Roadmap

## Objectives of the Restructuring

1. Obsolescence of Existing Codebase
    <p>The current code hasn't been touched in about seven years. When I recently tried to recompile the libraries, many of the dependencies (like GTK, GtkGL, and LibSerial) had changed their syntax so much that they broke compatibility. I need to update this foundation.
2. Transitioning to a Stable UI Framework
    <p>I originally picked GTK because big Linux apps use it, but backward compatibility has been a nightmare. I have much more confidence in Qt's stability and maintainability, so we're moving the UI to a Qt-based framework for the next release.
3. Re-evaluating OpenCV and Rendering Technologies
    <p>OpenCV has been highly unstable for our use case, and the PoC didn't even use its complex features. I'm exploring leaner alternatives for matrix manipulation and capture libraries (like ccap or OpenPnp-capture) to improve reliability. I've had issues with latency causing corrupted captures in the past, and changing the software stack is the first step to figuring out where that problem lies. Also, I'm not a fan of using OpenGL just to render the video feed and will look for better options there as well.