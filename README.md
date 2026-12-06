# text_map_vk

`text_map` reveals a PNG image or video through scrolling text and can record the
rendered result to a video file. It started as an MXVK example and builds here as a
standalone C++ application using the installed MXVK and MXWrite libraries.

## Requirements

- CMake 3.21 or newer and a C++20 compiler with `std::format` support
- The Vulkan SDK or equivalent development packages with the `glslc` shader
  compiler, plus a Vulkan-capable graphics driver for running the program
- Installed MXVK 0.36 or newer and MXWrite CMake packages, plus their development
  dependencies, including SDL3, SDL3_ttf, GLM, libpng, zlib, and FFmpeg

For video input and recording, build MXVK with `-DWITH_MXWRITE=ON`. MXVK's
CMake install can install both libraries together. Follow the upstream build
instructions for your platform. [MXVK](https://github.com/lostjared/MXVK)
[MXWrite](https://github.com/lostjared/MXWrite)

With the upstream prerequisites installed, you can install the two libraries
from an MXVK checkout with these commands. On Windows, pass your vcpkg toolchain
and triplet to the configure command as in the example below.

```sh
cmake -S /path/to/MXVK -B build-mxvk -DEXAMPLES=OFF -DWITH_MXWRITE=ON -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="/path/to/mxvk-install"
cmake --build build-mxvk --config Release --parallel
cmake --install build-mxvk --config Release
```

## Build

From this repository's root, point CMake at the prefix where MXVK and MXWrite
were installed. Omit `CMAKE_PREFIX_PATH` if CMake already finds both packages.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="/path/to/mxvk-install"
cmake --build build --config Release --parallel
```

If the packages use separate prefixes, pass both in a quoted, semicolon-separated
`CMAKE_PREFIX_PATH`. You can also set `mxvk_DIR` and `MXWrite_DIR` to the
directories containing `mxvkConfig.cmake` and `MXWriteConfig.cmake`.

### Windows with MSVC and vcpkg

Run these commands from a Visual Studio Developer PowerShell. Use the same
architecture, vcpkg triplet, and build configuration as your installed libraries.
Adjust the paths to match your installation.

```powershell
$mxvkPrefix = "C:/path/to/mxvk-install"
$vcpkgRoot = "C:/vcpkg"
$triplet = "x64-windows"
$vcpkgPackages = "$vcpkgRoot/installed/$triplet"

cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release `
    "-DCMAKE_PREFIX_PATH=$mxvkPrefix" `
    "-DCMAKE_TOOLCHAIN_FILE=$vcpkgRoot/scripts/buildsystems/vcpkg.cmake" `
    "-DVCPKG_TARGET_TRIPLET=$triplet"
cmake --build build --parallel
```

If you are building MXVK itself on Windows, its FFmpeg detection uses
`pkg-config`. Set `PKG_CONFIG_PATH` to `$vcpkgPackages/lib/pkgconfig` and pass
`-DPKG_CONFIG_EXECUTABLE` with the path to the vcpkg `pkgconf.exe` when
configuring MXVK.

If Windows reports a missing DLL at launch, add the relevant dependency
`bin` directories to `PATH`, including the vcpkg triplet's `bin` directory
for a Release build with shared dependencies.

## Run

The build compiles the text-map shaders and stages them alongside the installed
MXVK sprite and text shaders, the bundled font, and the default image in a
`data/` directory beside the executable. If MXVK was installed with a custom
data directory, set `MXVK_SHADER_DIR` to the directory containing
`sprite.vert.spv`.

With Ninja or Makefiles the executable is in `build/`. With a multi-config
generator it is typically in `build/Release/`. On Windows, run
`.\build\text_map.exe` for the Ninja build above.

```sh
./build/text_map --help
./build/text_map --text words.txt
./build/text_map --text words.txt --as-is --image background.png
./build/text_map --text words.txt --input input.mp4 --stop --output mapped.mp4
```

The program uses the bundled image when you omit `--image` and `--input`.
`--as-is` preserves text order, case, punctuation, and line breaks.
`--delay` sets the time between text chunks in microseconds and defaults to
`50000`. Video input loops by default. Use `--stop` to exit at the end of the
input video and finalize any recording, or press Escape to exit interactively.

## License

BSD 2-Clause. See [LICENSE](LICENSE).
