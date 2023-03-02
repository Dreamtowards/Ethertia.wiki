Welcome to Ethertia Development Documentation.

- [Getting Started & Build](.)
1. Project Files Structure
2. Program Structure
3. Rendering (OpenGL)
4. Audio (OpenAL)
5. Entity System
6. Voxel Terrain System
7. Item System
8. GUI


# Project Files Structure

> - `lib/` _libraries._
> - `run/` _runtime working directory_
>   - `assets/` _default assets_
>   - `bin/` _binaries. shared-library, executable._
>     - `darwin-x64/`
>     - `windows-x64/`
>     - `windows-arm64/` 
>   - `logs/` 
>   - `mods/`
>   - `saves/` _worlds / saves_
>   - `screenshots/`
>   - `settings.json` _(client) settings_
>   - `server.json` _dedicated server settings_
> - `src/` _c++ sources & headers._
> - `CMakeLists.txt`
> - `README.md`
> ...

Basically there are 3 directories here: `lib/`, `run/` and `src/`, which are external libraries, runtime working directory, and source code.

# Program Structure

The program enterance is in the `ethertia/Ethertia.cpp`'s main() function, as you can see, the top (highest) level flow is:

```cpp
void Ethertia::run() 
{
    start();

    while (m_Running)
    {
        runMainLoop();
    }

    destroy();
}
```

`start()` _Initializes_ the system, `runMainLoop()` keep updating every frame (main thread), at the end `destroy()` is called for system clean up (when system shotdown).