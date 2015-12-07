To build on Windows using the MinGW toolchain, use the `build-win.sh` script. It takes the architecture (`x86` for 32-bit, `x64` for 64-bit) as an argument.

# Prerequisites
* Clone the repository, or download the zip and extract it.
* Install a MinGW environment. [Git Bash](https://git-scm.com/downloads) + [TDM-GCC](http://tdm-gcc.tdragon.net/download) (5.x) suffices for this purpose.
* [7-Zip](http://www.7-zip.org/), for automatically creating a zip of builds.

## Libraries
- [**SDL2**](https://www.libsdl.org/projects/SDL_image/) (2.0.3)
  * DLLs ([x86](https://www.libsdl.org/release/SDL2-2.0.3-win32-x86.zip),
          [x64](https://www.libsdl.org/release/SDL2-2.0.3-win32-x64.zip))
  * [Development libraries](https://www.libsdl.org/release/SDL2-devel-2.0.3-mingw.tar.gz)
- [**SDL2_image**](https://www.libsdl.org/projects/SDL_image/) (2.0.0)
  * DLLs ([x86](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.0-win32-x86.zip),
          [x64](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-2.0.0-win32-x64.zip))
  * [Development libraries](https://www.libsdl.org/projects/SDL_image/release/SDL2_image-devel-2.0.0-mingw.tar.gz)
- [**SDL2_mixer**](https://www.libsdl.org/projects/SDL_mixer/) (2.0.0)
  * DLLs ([x86](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.0-win32-x86.zip),
          [x64](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-2.0.0-win32-x64.zip))
  * [Development libraries](https://www.libsdl.org/projects/SDL_mixer/release/SDL2_mixer-devel-2.0.0-mingw.tar.gz)
- [**SDL2_ttf**](https://www.libsdl.org/projects/SDL_ttf/) (2.0.12)
  * DLLs ([x86](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.12-win32-x86.zip),
          [x64](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-2.0.12-win32-x64.zip))
  * [Development libraries](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-devel-2.0.12-mingw.tar.gz)
- [**Boost**](http://www.boost.org/) (1.59.0; requires at least 1.58.0)
  * [Development libraries](http://sourceforge.net/projects/boost/files/boost/1.59.0/boost_1_59_0.7z/download)
  

## Files
The script assumes the existence of the following out-of-tree files (in the parent directory of the repository):

* `licenses/`
  * Contains licenses for the external libraries, as we are distributing the DLLs, so we need to include these.
    * `LICENSE.freetype.txt`
    * `LICENSE.ogg-vorbis.txt`
    * `LICENSE.png.txt`
    * `LICENSE.zlib.txt`
* Architecture libraries (`x86/` or `x64/`)
  * `boost_1_59_0`
  * `SDL2/`
    * This contains the files from the `include` directory from the `SDL2-2.0.3` source release, plus `SDL_{image,mixer,ttf}.h` from their respective source distributions.
* DLLs (not a subdirectory):
  * `libfreetype-6.dll`
  * `libogg-0.dll`
  * `libpng16-16.dll`
  * `libvorbis-0.dll`
  * `libvorbisfile-3.dll`
  * `SDL2.dll`
  * `SDL2_image.dll`
  * `SDL2_mixer.dll`
  * `SDL2_ttf.dll`
  * `zlib1.dll`