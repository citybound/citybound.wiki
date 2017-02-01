**WORK IN PROGRESS, DOESN'T EXIST YET**

(Citybound v0.1.1)

## Downloading

Go to [the release](https://github.com/aeickhoff/citybound/releases) and get the binary for your platform!

You can also find the full change log there

## Minimum Requirements

* x86_64 Windows/MacOS/Linux Platform
* OpenGL 3.2 compliant GPU
* Good luck

## Running

* You might need to explicitly allow running untrusted applications on Windows & MacOS
* You need to mark the file as executable under linux

## Controls **(NEW!)**

### Camera

* Pan Camera: `Shift` + `Move Mouse` *or* `W`/`A`/`S`/`D` *or* `↑`/`↓`/`←`/`→` **(NEW)**
* Zoom Camera: `Scroll Up/Down` **(NEW)**
* Rotate/Pitch Camera: `Alt` + `Move Mouse` **(NEW)**

### Drawing Road Strokes

* Create new stroke: `Click` for each control point
* **`Double Click` last control point to finish stroke.**
* Undo: `Ctrl` + `Z` / `Cmd` + `Z`
* Redo: `Ctrl` + `Shift` + `Z` / `Cmd` + `Shift` + `Z`
* Set number of lanes for next stroke: `1`, `2`, ..., `9`
* Toggle one-way road: `0`

### Manipulating Road Strokes

Depending on the zoom level, you either manipulate a whole road, one side of a road or a single lane.

* Select road/side/lane stretch: `Click & Drag` along road/side/lane
* Deselect all: `Click` into nowhere
* Delete selected road/side/lane stretch: `Backspace`
* Move selected road/side/lane stretch: `Click & Drag` blue selection
* Create parallel lane: `Hover + Click` immediately right of selection
* Continue road/side/lane: `Click` road/side/lane close to its start or end

### Building Roads

* Implement plan: `Return`

### Spawning Cars

* Spawn cars: `C` (you can see the number of cars in the small debug text in the top left corner as "batch 8000")
  * **Make sure you actually built roads, not just drew a plan!**

### Creating a grid

* Create 10x10 grid plan: `G`
* Create 15x15 grid plan: `Shift` + `G`

## [How to report bugs](https://github.com/citybound/citybound/wiki/How-to-report-bugs)

## Other Feedback

The best way to provide all kinds of feedback and discuss it with other people from the community is by creating a post on [reddit.com/r/Citybound](https://www.reddit.com/r/Citybound/)