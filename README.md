# Blazemaps

Onboard wildfire detection for a small satellite. Built at **Space Challenges
2022** and flown on the **Platform-1** satellite, where it ran on the
payload computer (a Raspberry Pi 4).

The idea: don't downlink pictures. Downlink is the scarcest resource on a
small satellite, so the payload looks at every image itself and sends to the
ground only the coordinates of what it thinks are fires, a few bytes per hit
instead of a whole frame.

## How it works

`main.py` runs one loop on the satellite:

1. **Capture.** Ask the payload camera for a frame (`es_rpiMgrClient camera --capture`).
2. **Broad phase.** Run a cheap fire test on the whole image
   (`fire_detection.py`): a chain of denoising filters (box, median,
   Gaussian, bilateral), a conversion to HSV, and a threshold that keeps only
   bright, strongly saturated orange-red pixels. If nothing passes, the image
   is dropped right there.
3. **Narrow phase.** Only if the broad phase fires, cut the frame into
   240×180-pixel windows and run the same test on each one.
4. **Locate.** For each window that scores above 0.5, work out where it is on
   Earth (`telemetry_main.py`): propagate the orbit from the two-line element
   set in `SAT.TLE` with SGP4, convert the satellite position to latitude and
   longitude, and map the window onto a grid of 7.2 × 5.4 km ground cells
   around the point under the satellite. Assumes a nadir-pointing camera.
5. **Downlink.** Append `lat long score` to `fires.txt`, copy it to the
   transfer directory, delete the image.

## Results

On a set of satellite test images the final version reached **94.5%**
overall accuracy, finding 89.6% of fires and correctly rejecting **99.5%** of
fire-free images. An earlier version found more fires (98.2%) but raised far
more false alarms; the final one trades a little recall for almost no false
positives, which is the right trade when every downlinked byte counts.

| Final version | Earlier version |
| --- | --- |
| ![Accuracy of the final algorithm](docs/accuracy-new.jpg) | ![Accuracy of the earlier algorithm](docs/accuracy-old.jpg) |

CNN classifiers (InceptionV3, MobileNetV3) were tried as well. A simple,
predictable colour rule won on speed and reliability on the Pi.

## Repository layout

| Path | What |
| --- | --- |
| `main.py` | The capture → detect → locate → downlink loop |
| `fire_detection.py` | The filter chain and HSV fire test |
| `telemetry_main.py` | Orbit propagation and window-to-ground mapping |
| `telemetry_*.py` | SGP4 implementation, adapted from [python-sgp4](https://github.com/brandon-rhodes/python-sgp4) (see `NOTICE.md`) |
| `file_io.py` | Downlink file handling |
| `test.py` | Replays stored images through the pipeline |
| `research/` | The exploration notebooks (outputs stripped): Landsat fire masks, colour-space experiments, the pixel mask |
| `docs/` | Accuracy charts |

## Running it

```bash
pip install opencv-python numpy
python3 main.py
```

On the ground there is no `es_rpiMgrClient`, so use `test.py` to push images
from a local `test_images2/` folder through the same pipeline.

## Known shortcuts

This was written in a few days for a real flight slot, and it shows:

- The window score is a heuristic, not a probability. Once any pixel passes the
  colour mask, it is the average hue, saturation and value of the window, each
  scaled to its threshold range.
- Geolocation assumes the camera points straight down; any attitude offset
  shifts every coordinate.

## Credits

A team project. The code was written by:

- **Vassilen Alexandrov**: fire detection (filter chain, HSV mask, two-pass
  search), the downlink path, the test tooling and the capture changes
  required by the satellite operator; the CNN experiments.
- **Alex Gichamba**: project set-up, SGP4 orbit propagation and geolocation,
  cloud detection and the window scoring.

The full commit history is kept, so who wrote what is visible line by line.
