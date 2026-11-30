# Animator

Animator is a browser-based drawing tool where you write Gleam functions that describe paths, then watch them animate on a canvas. Drawings can use lines, circles, polygons, Bézier curves, and moving-circle markers.

## Run locally

```sh
gleam dev
```

Open on localhost

## Example drawing

```gleam
fn draw(shape_slider: Int) -> List(Path) {
  [
    Path(Line(Point(-150, 0), Point(150, 0)), 0, 20, 3),
    Path(Circle(Point(0, 0), 80), 10, 35, 3),
    Path(
      MovingCircle(
        QuadraticBezier(
          Point(-250, 180),
          Point(0, -180),
          Point(250, 180),
        ),
        12,
      ),
      20,
      55,
      4,
    ),
  ]
}
```

Use the drawing selector to switch between examples or create a drawing. Changes are saved automatically. The controls adjust the shape slider, animation speed, and stroke color.
