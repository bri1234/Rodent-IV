# Rodent IV

Rodent IV is a UCI chess engine with configurable playing personalities, based
on Sungorus. [License](LICENSE)

## Build and install

On Linux, including Raspberry Pi OS, run these commands from the source directory.
You need CMake 3.24 or newer and a C++14 compiler.

```sh
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF
cmake --build build/release --parallel 1
sudo cmake --install build/release --prefix /usr/local
```

The install command copies the engine to `/usr/local/bin/rodentIV` and
its books and personalities to `/usr/local/share/rodentIV/`.

## Run

Select `/usr/local/bin/rodentIV` in your UCI chess GUI. From the source
directory, you can also run `./build/release/bin/rodentIV` directly.

[Manual](docs/FinalRodent.pdf) · [Personality editor](docs/personality-editor.html) ·
[Opening books](books/README.md)
