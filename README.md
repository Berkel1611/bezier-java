# Bezier

Two Java/Swing projects exploring Bézier curves and surfaces, built as an evolution of the same topic: starting with 2D Bézier curves, then extending the same math (Bernstein polynomials) into interactive 3D Bézier surfaces.

## `curves-2d/` — Bezier Initials

The letters **"BK"** drawn entirely out of 2D Bézier curves, with interactive editing.

![curves-2d](docs/curves-2d-screenshot.png)

**Features**
- Custom Bézier curve implementation (Bernstein polynomials computed manually, no library curve-fitting)
- Interactive controls: arrow keys move the letters, `+`/`-` scale them, a button randomizes the color
- Save/restore control point coordinates to/from a text file

**Project structure**
```
curves-2d/
├── src/
│   └── Initials.java
├── coords.txt
└── default.txt
```

**Running it**

Requires a JDK. The app reads/writes control point coordinates from `coords.txt` and `default.txt` in the working directory, so compile/run from the `curves-2d/` root (not from inside `src/`):

```bash
cd curves-2d
javac -d out src/Initials.java
java -cp out Initials
```

## `surfaces-3d/` — Bezier Surfaces 3D

An interactive 3D scene of Bézier surfaces (teapot, cup, spoon) — same underlying Bernstein-polynomial math as `curves-2d`, extended from a 2D curve (u parameter only) to a full 3D surface (u and v parameters, defined by a grid of control points).

![surfaces-3d](docs/surfaces-3d-screenshot.png)

**Features**
- Bézier surface rendering from a grid of 3D control points loaded from a data file
- Multiple objects on the same scene at once, each independently selectable
- Mouse-drag rotation (around X and Y axes) and arrow-key movement for the selected object
- Add/remove objects at runtime through the UI

**Project structure**
```
surfaces-3d/
├── src/
│   ├── BezierSurfaces.java
│   ├── Main.java
│   ├── MainPanel.java
│   └── Rotations3D.java
├── czajnik
├── lyzka
└── filizanka
```

**Running it**

Requires a JDK. The app loads control-point data files named `czajnik`, `lyzka`, `filizanka` from the working directory, so compile/run from the `surfaces-3d/` root (not from inside `src/`).

```bash
cd surfaces-3d
javac -d out src/*.java
java -cp out Main
```

## Tech stack

- Java
- Swing (GUI)
- Java2D (`Graphics2D`, `GeneralPath`)
- Manual 3D rotation math (`Rotations3D` — rotation matrices around X/Y/Z axes) in the 3D version
