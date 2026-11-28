# Circle Accuracy Challenge

Draw a loop around the red dot. The game scores how evenly your hand keeps the stroke from the centre, then lets you try again or download the result.

![A completed drawing around the red dot with a score of 90.53](docs/images/overview.webp)

[Play in your browser](https://manojkumar0013.github.io/Circle-Accuracy-Challenge/)

## Play a round

1. Select **Start** on the welcome screen.
2. Hold the mouse button or touch the canvas, draw around the centre dot and release.
3. **Reset** clears the current drawing. **Screenshot** saves the canvas and score as `circle_score.png`.

## How scoring works

The game records points along the stroke. A stroke with five or fewer points resets. For longer strokes, the game closes the path and checks whether the red dot falls inside it. Missing the dot gives a zero. Otherwise the score is `max(0, 100 − standard deviation of the radii)`, where each radius is the distance from one recorded point to the dot. A more consistent radius gives a higher score.

The best score is stored in `sessionStorage` for the current browser tab. Resetting a round keeps that record.

## Run locally

From the repository root, run `python -m http.server 8000` and open `http://localhost:8000`. The page runs as static HTML, CSS and JavaScript.

| File | What to explore |
| --- | --- |
| [index.html](index.html) | Welcome screen and Start link |
| [game.html](game.html) | Canvas, score and controls |
| [script.js](script.js) | Mouse and touch input, geometry, session record and PNG export |
| [styles.css](styles.css) | Game layout and button styles |

The HTML references optional sound effects. The audio files are absent from this checkout, so expect silent play.
