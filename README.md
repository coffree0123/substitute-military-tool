# substitute-military-tool

A small Qt desktop app made during substitute military service. It puts a few everyday tools in one window:

- **Countdown** – time left until the discharge date
- **Notebook** – write, save, load and clear notes
- **Image viewer** – open images by drag and drop, zoom with the mouse, scroll large images
- **Video viewer** – play video files

## Build

Requires CMake 3.16+, a C++17 compiler and Qt 6 (Widgets, Multimedia, MultimediaWidgets).

```bash
cmake -B build
cmake --build build
```

The discharge date is set in `main.cpp`.
