# Overview

This project is a geometric acoustics simulation tool that:

- Imports multiple mono WAV sources
- Places them in a 3D room
- Simulates stereo reverb using convolution by generating impulse responses with raycasting

It models:

- Distance attenuation
- Frequency-dependent absorption
- Surface scattering
- Air absorption
- Multi-band energy propagation

## Still to implement:
- Stereo rendering (currently mono)
- Stereo simulation
- Multiple sources 
- Frequency reconstruction (frequency bands currently collapse)
- In-app convolution (right now, all that has been implemented are the impulse responses)
- An audio player
### **GUI features:**
- Moving sources in the room
- Changing room size

This uses cglm, FFMPEG and raylib.
