## Welcome to the Plasma-Arc Wiki!

### Overview

Welcome to the **Plasma-Arc** project wiki! This repository contains all the information you need to get started with our exciting WebGPU-based project. Plasma-Arc aims to leverage the power of WebGPU for high-performance graphics and compute tasks, pushing the boundaries of what's possible in web-based graphics applications. Here, you'll find details about our goals, architecture, how to contribute, and much more.

### Sections

- [Introduction](#introduction)
- [Getting Started](#getting-started)
- [Project Setup](#project-setup)
- [Generating SDF Font Atlas](#generating-sdf-font-atlas)
- [Integrating SDF Font Atlas into WebGPU](#integrating-sdf-font-atlas-into-webgpu)
- [Recent Developments](#recent-developments)
- [Contributing](#contributing)
- [Resources](#resources)
- [Contact](#contact)

---

### Introduction

The Plasma-Arc project utilizes WebGPU, a cutting-edge technology for GPU-based computation and rendering on the web. WebGPU provides a modern, low-level API that allows developers to harness the full power of the GPU, enabling high-performance graphics and compute operations directly from the browser.

---

### Getting Started

To get started with the Plasma-Arc project, follow these steps:

1. **Clone the Repository**:
   ```sh
   git clone https://github.com/<user>/<repo>.git
   ```
2. **Install Dependencies**:
   ```sh
   cd <repo>
   npm install
   ```
3. **Run the Project**:
   ```sh
   npm start
   ```

---

### Project Setup

Setting up the Plasma-Arc project involves initializing WebGPU and configuring the necessary components. Detailed instructions can be found in the [Project Setup](project-setup.md) page.

---

### Generating SDF Font Atlas

We use **msdf-atlas-gen by Chlumsky** to generate the SDF font atlas for our project. This tool supports various atlas types and ensures high-quality text rendering. 

#### Steps to Generate SDF Font Atlas

1. **Choose a Font**: Select the font you want to use.
2. **Run msdf-atlas-gen Tool**:
   - Clone the repository: `git clone https://github.com/Chlumsky/msdf-atlas-gen.git`
   - Build the tool following the instructions in the repository.
   - Generate the PSDF texture atlas:
     ```sh
     ./msdf-atlas-gen -font <path-to-font-file> -type psdf -format png -json <output-json-file> -image <output-image-file>
     ```
   - Move the generated assets to your project’s `assets/fonts` directory.

Detailed instructions can be found in the [Font Atlas Guide](font-atlas-guide.md) page.

---

### Integrating SDF Font Atlas into WebGPU

To integrate the SDF font atlas into our WebGPU setup:

1. **Initialization**: Initialize WebGPU and set up the device, queue, and context.
2. **Load SDF Font Atlas**: Load the atlas texture and metadata.
3. **Shader Setup**: Write and compile vertex and fragment shaders.
4. **Buffer Creation**: Create vertex and index buffers.
5. **Pipeline Configuration**: Configure the render pipeline.
6. **Text Rendering Function**: Implement the function to render text.

For more details, refer to the [Font Atlas Guide](font-atlas-guide.md) page.

---

### Recent Developments

Over the past four days, we've made several exciting additions to the Plasma-Arc project:

1. **New Shader Implementations**:
   - Added advanced shaders for improved rendering quality and performance.
   - Optimized existing shaders to reduce computational overhead.

2. **Enhanced Geometry Handling**:
   - Implemented new functions to handle complex geometric shapes more efficiently.
   - Improved buffer creation and management for dynamic geometry rendering.

3. **Text Rendering Improvements**:
   - Enhanced text rendering functionality to support multiple fonts and sizes.
   - Integrated new PSDF font atlas for high-quality text rendering.

4. **Debugging and Testing Tools**:
   - Added new tools for debugging and testing WebGPU applications.
   - Implemented comprehensive logging for easier troubleshooting.

For detailed information and code examples, please refer to the [Recent Developments](recent-developments.md) page.

---

### Contributing

We welcome contributions to the Plasma-Arc project! Here’s how you can get involved:
- **Report Issues**: Found a bug? Open an issue and help us squash it.
- **Suggest Features**: Have an idea for a new feature? Let us know by opening a feature request.
- **Submit Pull Requests**: Want to contribute code? Fork the repository, make your changes, and submit a pull request.

Please read our [Contributing Guidelines](contributing.md) for more information on how to get involved.

---

### Resources

- **WebGPU Documentation**: [WebGPU](https://gpuweb.github.io/)
- **msdf-atlas-gen by Chlumsky**: [msdf-atlas-gen GitHub](https://github.com/Chlumsky/msdf-atlas-gen?tab=readme-ov-file)
- **Additional Reading**: [Efficient 2D Signed Distance Field Generation on GPU](https://astiopin.github.io/2019/01/06/sdf-on-gpu.html)

---

### Contact

For any questions or further discussion, feel free to reach out via our [contact page](link-to-contact-page).

Thank you for being part of the Plasma-Arc community! Let's build something amazing together.