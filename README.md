# Psychic UI

A cross-platform C++/OpenGL UI library.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

> [!WARNING]
> Development is paused. The author believes the project still has potential but has no plan to restart it in the near future. Thanks to everyone who has starred, used or contributed to it.

Psychic UI is a cross-platform (Mac/Linux initially) C++/OpenGL UI library.

![Screenshot](/docs/screenshot.png)

The roadmap is on Trello: https://trello.com/b/XYz6BS9v

### Why it exists

While looking at the available options, the author found many projects with little attention to detail and very few customization possibilities. Most of the libraries focused on creating windows inside of windows and offered few widget or component options beyond the bare minimum. Being able to create complex layouts with constraints was also a requirement, which is why this project was started.

### The name

Psychic UI is intended to be part of a larger future project and is named after it. The author intends to make the sources of all that project's parts available, as far as possible, as libraries like this one.

### Architecture

The library uses:

* either [GLFW](http://www.glfw.org/) or [SDL2](https://www.libsdl.org/) for window and context creation
* [Skia](https://skia.org/) for drawing shapes and text
* [Yoga](https://facebook.github.io/yoga/) for layout

## Installation

### Dependencies

#### Linux

```
sudo apt install xorg-dev libjpeg-dev libturbojpeg libpng12-dev libgl1-mesa-dev libfreetype6-dev fontconfig
```

#### Mac

```
brew install cmake sdl2 libpng jpeg jpeg-turbo icu4c freetype
```

### Building

```
mkdir build
cd build
cmake ..
make -j"$(nproc)"
```

## Usage

A sample app used for development and demonstration is in the `example` directory. It is built together with the rest of the library when the CMake option `PSYCHIC_UI_BUILD_EXAMPLE` is on, which is the default.

## License

MIT. See [LICENSE](LICENSE).
