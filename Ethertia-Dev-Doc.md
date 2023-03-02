Welcome to Ethertia Development Documentation.

1. Project Files Structure
2. Program Structure
3. Rendering (OpenGL)
4. Audio (OpenAL)
5. Entity System
6. Voxel Terrain System
7. Item System
8. GUI


## Project Files Structure

工程文件结构
```
- lib/                 # libraries.
  - bullet3
  - glm
  - fastnoise2
  - ...
- run/
  - assets/            # default assets
  - bin/               # binaries. shared-library, executable.
    - darwin-x64/
    - windows-x64/
    - windows-arm64/ 
  - logs/ 
  - mods/
  - saves/             # worlds / saves
  - screenshots/
  - settings.json      # (client) settings
  - server.json        # dedicated server settings
- src/                 # c++ sources & headers.
- CMakeLists.txt
- README.md
...
```