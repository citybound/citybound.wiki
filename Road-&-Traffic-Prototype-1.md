# Roads & Traffic Prototype 1

# Downloading

Go to [Releases](https://github.com/aeickhoff/citybound/releases) and get the binary for your platform!

# Minimum Requirements

* x86_64 Windows/MacOS/Linux Platform
* OpenGL 3.2 compliant GPU
* Good luck

# Running

* You might need to explicitly allow running untrusted applications on Windows & MacOS
* You need to mark the file as executable under linux

# Controls

## Camera

* Pan Camera: `Space` + `Move Mouse` **or** `Multitouch Scroll`
* Zoom/Rotate Camera: `Space` + `Shift` + `Move Mouse`

## Drawing Road Strokes

* Create new stroke: `Click` for each control point, `Double Click` last control point to finish stroke.
* Undo: `Ctrl` + `Z` / `Cmd` + `Z`
* Redo: `Ctrl` + `Shift` + `Z` / `Cmd` + `Shift` + `Z`
* Set number of lanes for next stroke: `1`, `2`, ..., `9`
* Toggle one-way road: `0`

## Manipulating Road Strokes

Depending on the zoom level, you either manipulate a whole road, one side of a road or a single lane.

* Select road/side/lane stretch: `Click & Drag` along road/side/lane
* Deselect all: `Click` into nowhere
* Delete selected road/side/lane stretch: `Backspace`
* Move selected road/side/lane stretch: `Click & Drag` blue selection
* Create parallel lane: `Hover + Click` immediately right of selection
* Continue road/side/lane: `Click` road/side/lane close to its start or end

## Implementing Plan

* Implement plan: `Return`

## Spawning Cars

* Spawn cars: `C` (you can see the number of cars in the small debug text in the top left corner as "batch 8000")

## Creating a grid

* Create 10x10 grid plan: `G`
* Create 15x15 grid plan: `Shift` + `G`

# Reporting Bugs / Known Issues

If the game stops working, it usually displays a red `SIMULATION PANIC` message.
More details should be visible in the secondary terminal window that opens with the game.

First [look if an issue has already been reported](https://github.com/aeickhoff/citybound/issues?q=is%3Aopen+is%3Aissue+label%3A%22P+Bug%22+label%3A%22P+Annoyance%22+label%3A%22P+Not+Fun%22) and if not, [create a new issue](https://github.com/aeickhoff/citybound/issues/new).

* Please provide details
    * what platform you're on
    * what you were trying to do or what you expected to happen
    * what actually happened
* Ideally: If the game is still running, take one or several screenshots (camera controls continue to work in many cases)
* Perfect: Provide precise instructions on how to reproduce the problem (if possible)

# Other Feedback

The best way to provide all kinds of feedback and discuss it with other people from the community is by creating a post on [reddit.com/r/Citybound](https://www.reddit.com/r/Citybound/)