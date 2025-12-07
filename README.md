# VoxelEngine1 🎮

A 3D voxel-based game engine built with Python, OpenGL, and ModernGL. Features a chunk-based world system, real-time ray casting for voxel interaction, and first-person camera controls.

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![OpenGL](https://img.shields.io/badge/OpenGL-3.3+-green.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

## ✨ Features

- **Chunk-Based World Generation**: Efficient voxel world divided into optimized chunks
- **Real-Time Ray Casting**: DDA (Digital Differential Analyzer) algorithm for precise voxel selection
- **OpenGL Rendering**: Hardware-accelerated 3D graphics using ModernGL
- **First-Person Controls**: WASD movement with mouse-look camera
- **Voxel Interaction**: Add and remove voxels by clicking
- **Optimized Mesh Building**: Dynamic mesh generation with face culling
- **Shader-Based Rendering**: Custom GLSL shaders for chunk rendering

## 🎮 Controls

| Input | Action |
|-------|--------|
| **W/A/S/D** | Move forward/left/backward/right |
| **Q/E** | Move up/down |
| **Mouse** | Look around |
| **Left Click** | Remove voxel / Add voxel (based on mode) |
| **Right Click** | Switch between add/remove mode |
| **ESC** | Exit application |

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher
- OpenGL 3.3+ compatible graphics card

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/VoxelEngine1.git
cd VoxelEngine1
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

### Running

```bash
python main.py
```

## 🏗️ Project Structure

```
VoxelEngine1/
├── main.py                    # Entry point and main game loop
├── settings.py                # Global configuration and constants
├── camera.py                  # Camera system with view/projection matrices
├── player.py                  # Player controller extending Camera
├── scene.py                   # Scene management
├── world.py                   # World generation and chunk management
├── voxel_handler.py          # Ray casting and voxel interaction logic
├── shader_program.py         # Shader loading and management
├── textures.py               # Texture loading and management
├── meshes/
│   ├── base_mesh.py          # Base mesh class
│   ├── chunk_mesh.py         # Chunk mesh wrapper
│   ├── chunk_mesh_builder.py # Optimized mesh generation with Numba
│   └── quad_mesh.py          # Quad mesh for UI elements
├── shaders/
│   ├── chunk.vert            # Vertex shader for chunks
│   ├── chunk.frag            # Fragment shader for chunks
│   ├── quad.vert             # Vertex shader for quads
│   └── quad.frag             # Fragment shader for quads
├── world_objects/
│   └── chunk.py              # Chunk class with voxel data
└── assets/
    ├── frame.png             # UI textures
    └── test.png              # Voxel textures
```

## 🔧 Technical Details

### World System
- **Chunk Size**: 32×32×32 voxels per chunk
- **World Size**: Configurable via `WORLD_W`, `WORLD_H`, `WORLD_D` in `settings.py`
- **Default World**: 10×3×10 chunks (320×96×320 voxels)

### Rendering Pipeline
1. **Mesh Generation**: Only visible faces are generated (greedy meshing with face culling)
2. **Vertex Data**: Compressed vertex format with position, texture coordinates, and shading
3. **Instanced Rendering**: Efficient batch rendering of chunk meshes
4. **Frustum Culling**: Future optimization point

### Ray Casting
Implements DDA (Digital Differential Analyzer) algorithm for precise voxel selection:
- Cast ray from camera position along view direction
- Step through voxel grid efficiently
- Return hit voxel position, normal, and chunk reference

### Performance Optimizations
- **Numba JIT Compilation**: Critical mesh building code compiled for native performance
- **NumPy Arrays**: Efficient voxel data storage
- **Face Culling**: Only render visible voxel faces
- **Chunk-Based Updates**: Only rebuild modified chunks

## 🎨 Customization

### Changing World Size
Edit `settings.py`:
```python
WORLD_W, WORLD_H = 10, 3  # Width and Height in chunks
WORLD_D = WORLD_W         # Depth (matches width)
```

### Adjusting Player Speed
```python
PLAYER_SPEED = 0.005      # Movement speed
MOUSE_SENSITIVITY = 0.002 # Look sensitivity
```

### Modifying Render Distance
```python
MAX_RAY_DIST = 6  # Ray casting distance
FAR = 2000.0      # Camera far plane
```

## 📦 Dependencies

- **pygame**: Window management and input handling
- **moderngl**: Modern OpenGL bindings
- **PyGLM**: OpenGL mathematics library (vectors, matrices)
- **numpy**: Numerical arrays for voxel data
- **numba**: JIT compilation for performance-critical code

## 🛠️ Future Enhancements

- [ ] Terrain generation (Perlin noise, simplex noise)
- [ ] Multiple voxel types with different textures
- [ ] Saving and loading worlds
- [ ] Infinite world generation
- [ ] Lighting system (ambient occlusion, sunlight)
- [ ] Physics simulation
- [ ] Multiplayer support
- [ ] Advanced texturing (texture atlas)

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by Minecraft and similar voxel engines
- ModernGL community for excellent OpenGL bindings
- Ray casting algorithm based on "A Fast Voxel Traversal Algorithm"

## 👤 Author

Created by Andrej

## 🐛 Known Issues

- No world persistence yet
- Limited world size (not infinite)
- No advanced lighting

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

---

**Note**: This is a learning project demonstrating 3D graphics programming, voxel rendering techniques, and game engine architecture.
