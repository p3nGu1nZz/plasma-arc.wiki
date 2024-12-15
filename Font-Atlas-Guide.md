## SDF Font Atlas Generation Guide

### Overview

This guide provides detailed instructions on generating a Signed Distance Field (SDF) font atlas using the `msdf-atlas-gen` tool by Chlumsky. This tool is well-suited for generating high-quality, scalable text rendering assets. The guide will cover everything from selecting a font to integrating the generated assets into the WebGPU Plasma-Arc project.

### Tools

- **msdf-atlas-gen by Chlumsky**: A utility for generating multi-channel signed distance field (MSDF) font atlases, supporting various atlas types and exporting in different formats.
  - **GitHub Repository**: [Chlumsky/msdf-atlas-gen](https://github.com/Chlumsky/msdf-atlas-gen?tab=readme-ov-file)

### Steps to Generate SDF Font Atlas

#### 1. Choose a Font
Select the font you want to use for your text rendering. Ensure it is compatible with `msdf-atlas-gen`.

#### 2. Clone the Repository
Clone the `msdf-atlas-gen` repository to your local machine:
```sh
git clone https://github.com/Chlumsky/msdf-atlas-gen.git
```

#### 3. Build the Tool
Navigate to the cloned repository directory and follow the build instructions provided in the README file to compile the tool.

#### 4. Generate the PSDF Texture Atlas
Use the tool to generate the Pseudo-SDF (PSDF) texture atlas. Run the following command, replacing the placeholders with your actual file paths:
```sh
./msdf-atlas-gen -font <path-to-font-file> -type psdf -format png -json <output-json-file> -image <output-image-file>
```
This command will produce:
- A PNG file (`output-image-file`) containing the glyph atlas.
- A JSON file (`output-json-file`) containing metadata describing the glyphs.

#### 5. Move the Generated Assets
Move the generated PNG image and JSON file to your project’s `assets/fonts` directory. This helps maintain an organized structure and easy access for your WebGPU application.
```
project-root/
├── assets/
│   ├── fonts/
│   │   ├── atlas.png
│   │   └── metadata.json
├── src/
│   ├── wgpu-fonts.js
│   └── main.js
```

### Integrating SDF Font Atlas into WebGPU Project

#### 1. Initialization
Initialize WebGPU and set up the device, queue, and context in your `main.js` or equivalent file.

#### 2. Load SDF Font Atlas
Load the pre-generated SDF font atlas texture and create the necessary sampler for the texture in `wgpu-fonts.js`:
```javascript
async function initializeWebGPU() {
    const canvas = document.getElementById('canvas');
    const adapter = await navigator.gpu.requestAdapter();
    const device = await adapter.requestDevice();
    const context = canvas.getContext('webgpu');
    
    const swapChainFormat = 'bgra8unorm';
    context.configure({
        device: device,
        format: swapChainFormat
    });

    const sdfAtlasImage = await fetch('assets/fonts/atlas.png').then(res => res.blob()).then(createImageBitmap);
    const metadata = await fetch('assets/fonts/metadata.json').then(res => res.json());

    const sdfAtlasTexture = device.createTexture({
        size: [sdfAtlasImage.width, sdfAtlasImage.height, 1],
        format: 'rgba8unorm',
        usage: GPUTextureUsage.TEXTURE_BINDING | GPUTextureUsage.COPY_DST,
    });
    device.queue.copyExternalImageToTexture({ source: sdfAtlasImage }, { texture: sdfAtlasTexture }, [sdfAtlasImage.width, sdfAtlasImage.height, 1]);

    const sdfSampler = device.createSampler({
        magFilter: 'linear',
        minFilter: 'linear',
    });

    const vertexShaderModule = device.createShaderModule({
        code: `/* Vertex Shader Code */`
    });
    const fragmentShaderModule = device.createShaderModule({
        code: `/* Fragment Shader Code */`
    });

    const pipeline = device.createRenderPipeline({
        vertex: {
            module: vertexShaderModule,
            entryPoint: 'main',
        },
        fragment: {
            module: fragmentShaderModule,
            entryPoint: 'main',
            targets: [{ format: swapChainFormat }],
        },
        primitive: {
            topology: 'triangle-list',
        },
    });

    return { device, context, pipeline, sdfAtlasTexture, sdfSampler, metadata };
}
```

#### 3. Shader Setup
Write and compile vertex and fragment shaders for SDF text rendering. Ensure the shaders utilize the distance field data correctly to render smooth text.

#### 4. Buffer Creation
Create vertex and index buffers to store the geometry of the text quads.

#### 5. Pipeline Configuration
Configure the render pipeline to use the shaders and handle text rendering:
```javascript
const pipeline = device.createRenderPipeline({
    vertex: {
        module: vertexShaderModule,
        entryPoint: 'main',
    },
    fragment: {
        module: fragmentShaderModule,
        entryPoint: 'main',
        targets: [{ format: swapChainFormat }],
    },
    primitive: {
        topology: 'triangle-list',
    },
});
```

#### 6. Text Rendering Function
Implement a function to render text, taking input parameters for the text string, position, scale, etc. Use the SDF texture and shaders to render the text on the canvas:
```javascript
function renderText(device, context, pipeline, sdfAtlasTexture, sdfSampler, metadata, text, position, scale) {
    // Create and bind buffers, set pipeline, and draw text using SDF
    // ...
}

// Main entry point
async function main() {
    const { device, context, pipeline, sdfAtlasTexture, sdfSampler, metadata } = await initializeWebGPU();
    renderText(device, context, pipeline, sdfAtlasTexture, sdfSampler, metadata, 'Hello, WebGPU!', { x: 100, y: 100 }, 1.0);
}

main();
```

#### 7. Utility Functions
Include utility functions for loading textures, creating buffers, and other common tasks to streamline the rendering process.

### Conclusion

By following these steps, you can efficiently generate and integrate a high-quality PSDF font atlas into your WebGPU Plasma-Arc project. This approach leverages the powerful `msdf-atlas-gen` tool by Chlumsky, ensuring scalable and visually appealing text rendering.

We’re at the forefront of developing this code, marking an exciting milestone for our project.