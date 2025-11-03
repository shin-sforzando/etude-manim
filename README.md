# Etude for Manim (Community Edition)

A learning repository for Manim Community Edition, a mathematical animation library.

## Prerequisites

- Python 3.14 (specified in `.python-version`)
- uv (Python package and project manager)
- Manim Community Edition
- MacTeX (for LaTeX formula rendering, recommended)
- FFmpeg (for video rendering)

## Setup

### 1. Install uv (macOS)

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Install MacTeX

```bash
# Using Homebrew
brew install --cask mactex

# Or download from official site
# https://www.tug.org/mactex/mactex-download.html
```

### 3. Install Manim

```bash
# Install dependencies
uv sync

# Or, for new projects
uv add manim
```

### 4. Verify Installation

```bash
uv run manim checkhealth
```

## Quick Start

### Creating a Scene

Create a scene by inheriting from the `Scene` class:

```python
from manim import *

class MyScene(Scene):
    def construct(self):
        text = Text("Hello, Manim!")
        self.play(Write(text))
        self.wait()
```

### Rendering

```bash
# Preview with low quality
uv run manim -pql scene.py MyScene

# Render with high quality
uv run manim -pqh scene.py MyScene
```

### Rendering Options

- `-p`: Automatically play the video after rendering
- `-ql`: Low quality (480p 15fps) for quick rendering
- `-qm`: Medium quality (720p 30fps)
- `-qh`: High quality (1080p 60fps)
- `-qk`: 4K quality (2160p 60fps)
- `--save_last_frame`: Save only the last frame

## Project Structure

```plain
.
├── .python-version  # Python version (3.14)
├── pyproject.toml   # uv project configuration
├── uv.lock          # Dependency lock file
├── scenes/          # Scene files
├── media/           # Rendered output (auto-generated)
│   ├── videos/
│   └── images/
└── assets/          # Images, audio, and other assets
```

## Commonly Used Manim Components

### Basic Objects

- `Text()`: Text
- `MathTex()`: LaTeX formulas (MacTeX required)
- `Tex()`: LaTeX text
- `Circle()`, `Square()`, `Rectangle()`: Basic shapes
- `Arrow()`, `Line()`: Arrows and lines
- `VGroup()`: Group objects
- `Axes()`, `NumberPlane()`: Coordinate systems

### Animations

- `Create()`: Create objects
- `Write()`: Write text or formulas
- `FadeIn()`, `FadeOut()`: Fade in/out
- `Transform()`, `ReplacementTransform()`: Transform
- `Rotate()`, `Scale()`, `Shift()`: Rotate, scale, and move
- `self.play()`: Play animations
- `self.wait()`: Wait

## Troubleshooting

### Common Errors

1. **uv command not found**: Reinstall uv and restart your shell
2. **FFmpeg not found**: Install with `brew install ffmpeg`
3. **LaTeX errors**: Install MacTeX and verify `/Library/TeX/texbin` is in PATH
4. **Module not found**: Reinstall dependencies with `uv sync`

### LaTeX Troubleshooting

```bash
# Verify LaTeX installation
which latex

# Check Manim health
uv run manim checkhealth
```

## uv Command Reference

```bash
# Install dependencies
uv sync

# Add a package
uv add <package-name>

# Remove a package
uv remove <package-name>

# Run Python scripts
uv run python script.py

# Run Manim
uv run manim [options] scene.py SceneName

# Update dependencies
uv lock --upgrade
```

## Resources

- [Manim Community Edition Documentation](https://docs.manim.community/)
- [Installation Guide with uv](https://docs.manim.community/en/stable/installation/uv.html)
- [Example Gallery](https://docs.manim.community/en/stable/examples.html)
- [Reference Manual](https://docs.manim.community/en/stable/reference.html)
- [Discord Community](https://www.manim.community/discord/)

## License

See [LICENSE](./LICENSE) file for details.
