## How to debug your application ?
You should now know how to compile and have basic understanding of how this framework works and probably want to create more complex plugin. But first let's have a look of what could go wrong, and how to prevent it.

Visual studio allows you to attach itself to a process. It will then be able to trigger breakpoint and have a nice variable explorer (that you can find in the bottom left windows of VS named `Autos`). If your shader fails to compile, an error message describing why will be displayed in the `Output` windows in the bottom right of VS.

It is a good idea to put a breakpoint at the line 43 of `Plugin.cpp` 
```
if( !shader.Compile( vertexShaderCode, fragmentShaderCode ) )
```
so that you will always be warned if your shader doesn't compile.

## Default uniform provided
The Plugin class will always take care to send the following uniform to your shader :
```
uniform vec2 resolution;   // The screen resolution in pixel
uniform float time;        // The time in second since the application started
uniform float deltaTime;   // The time elapsed since the last render call
uniform int frame;         // The number of frame rendered since the begining
uniform float audioVolume; // The global audio volume
uniform float audioBass;   // The bass audio volume (20-200Hz)
uniform float audioMed;    // The medium audio volume (200-2000Hz)
uniform float audioHigh;   // The high audio volume (2000-20000Hz)
uniform float bpm;         // The current bpm set in resolume
uniform float phase;       // The current phase position in a 4 beat represented as a float from 0 to 1 (0 is the first beat, 0.25 the second one, ect...)
```