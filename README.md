something I made in 2021 for school I think, I added a crt mode for fun

# **📺 ASCII Video Processor**

A lightweight, high-performance vanilla JavaScript engine that transforms standard video files into dynamic text-based art in real-time. This script utilizes a hidden HTML5 Canvas to sample pixel data and maps brightness levels to customizable character sets.

## **🚀 Features**

* **Real-Time Processing**: Converts video frames to ASCII at a stable 10 FPS.  
* **Multiple Character Sets**:  
  * High: Detailed 70-character density string.  
  * Simple: Basic punctuation for a minimalist look.  
  * Binary: Digital "Matrix" style (0s and 1s).  
  * Blocks: Solid Unicode block elements.  
* **CRT Mode**: A progressive "typing" effect that simulates retro terminal screen refreshes.  
* **Dynamic Viewport**:  
  * **Resolution Control**: Adjust the character width (default 160 chars).  
  * **Contrast Enhancement**: Hardware-accelerated brightness remapping.  
  * **Zoom & Pan**: Smooth X/Y navigation across the video frame.  
* **Clipboard Export**: Instant "Snapshot" feature to copy the current ASCII frame.

## **🛠 Required HTML Structure**

To function correctly, your HTML must contain the following element IDs:

| ID | Element | Purpose |
| :---- | :---- | :---- |
| sourceVideo | \<video\> | The hidden video source. |
| processingCanvas | \<canvas\> | The internal buffer for pixel sampling. |
| ascii-container | \<pre\> | The main output display for the text string. |
| ascii-wrapper | \<div\> | Container used for auto-scaling and fit-to-screen logic. |
| opt-resolution | \<input\> | Range slider for width. |
| opt-contrast | \<input\> | Range slider for contrast factor. |
| opt-crt | \<input\> | Checkbox to toggle CRT typing mode. |

## **🎮 How to Use**

1. **Initialization**: The script looks for a default video at assets/intro.mp4. If not found, it enters "Static Noise" mode automatically.  
2. **Loading Video**: Use the file input to upload any .mp4 or compatible video (Max: 50MB).  
3. **Adjusting Visuals**:  
   * Use **Contrast** to make the characters pop against the background.  
   * Use **Zoom** and **Pan** to focus on specific details.  
4. **CRT Mode**: Enable this to slow down the refresh to a "scanned" terminal look, updating roughly 2.5% of the screen per tick.  
5. **Copying**: Click the "Copy" button to grab the current frame as raw text.

## **🧪 Technical Logic**

### **Pixel-to-ASCII Mapping**

The script calculates brightness by averaging the RGB channels of each sampled pixel and applying a contrast correction formula:  
$$avg \= (avg \- 128\) \\times \\text{contrastFactor} \+ 128$$  
The resulting value is then mapped to the index of the active character set string:  
index \= Math.floor(map(avg, 0, 255, 0, charSetLength))

### **Performance Optimization**

* **willReadFrequently: true**: Enabled on the 2D context to optimize the getImageData calls.  
* **Debounced Settings**: UI updates are debounced by 100ms to prevent layout thrashing during slider movement.  
* **RequestAnimationFrame**: Synchronizes the rendering loop with the browser's refresh rate.

## **⚠️ Requirements**

* **Local Server**: Must be run via http:// or https:// (e.g., Live Server) to allow the Canvas to read pixel data from the video (CORS).  
* **ES6 Support**: Uses let/const, arrow functions, and template literals.

*Generated for the ASCII Video Processor Script*
