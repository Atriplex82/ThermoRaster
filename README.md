# ThermoRaster

Analyse thermal images locally in your browser. ThermoRaster calculates temperatures from supported radiometric images, renders the measurement grid with an adjustable colour scale, and exports annotated images or point readings. The entire app is a single HTML file with embedded CSS and JavaScript. No Python, server or internet connection is required to analyse images.

## Quick start

1. Download [`thermoraster.html`](thermoraster.html) and open it in a current version of Firefox, Chrome or Edge.
2. Select **Open image from computer** and choose an image from any folder. You can also drag a file from your file manager into the browser window.
3. Adjust the palette and temperature span, then click the image to add measurement points.
4. Use **Export** to choose which elements to include in a PNG.

## File formats and limits

| Input | Analysis |
| --- | --- |
| Radiometric FLIR JPEG or FLIR FFF | Temperature in °C from a supported 16-bit measurement grid and camera calibration. Tested with radiometric JPEGs from the FLIR B20 PAL. Other models may use different data blocks or calibration parameters. |
| JPEG, PNG, GIF, BMP, WebP and other formats the browser can decode | Brightness values. For animated images, the app uses the first frame. TIFF support depends on the browser. |

ThermoRaster loads one file at a time, up to 64 MiB. Radiometric images retain their native grid up to two million measurement pixels. Standard images decoded by the browser are resized to at most 1600 pixels on the longest side. The built-in decoder preserves 16-bit values in non-interlaced, 16-bit greyscale PNGs up to 2.56 million pixels.

## Using ThermoRaster

### Temperature span and palettes

**Auto range** sets the scale to the image's full range. You can also enter the lower and upper limits manually. Values outside those limits take the nearest end colour. The legend shows both limits and the span. For radiometric images, the limits are in °C and the span is in K. Changing the scale changes the colours while preserving temperatures and point readings.

Available palettes are **Iron**, **Rainbow**, **Rainbow HC**, **Viridis**, **Blue–Red**, **Greyscale** and **Inverted greyscale**. **Rainbow HC** uses the 224 palette entries extracted from a radiometric source image and converted to RGB.

### Measurement points

Move the pointer over the image to see the coordinates and the current reading. Click to add a numbered point. Coordinates refer to the measurement grid and start at `(0, 0)` in its top-left corner.

- **Sample area** offers a single pixel or averaging over **2 × 2**, **4 × 4**, and **8 × 8** pixels. **2 × 2** is the default.
- A single pixel is marked with a cross. Larger areas appear as round markers with the width and height of the sampled area. The fill is the colour assigned to the mean by the active scale. The outline switches between black and white based on the brightness of nearby pixels.
- The sample area is placed around the clicked pixel. An even side length includes one extra pixel to the right and below. Near the edge, the area shifts inward. For very small images, the area shrinks to fit the grid. The mean uses all valid pixels in the area.
- Changing the sample area updates existing points. Use **×** to remove a single point or **Clear all points** to remove them together.

Points and scale settings belong to the currently open image. Export the analysis before switching images or reloading the page.

### Image information and capture settings

**Image information** shows the file name, image format, grid dimensions and value range. For radiometric files it also shows the capture time, lens and original palette when present.

**Capture settings** shows the stored emissivity, object distance, reflected temperature, atmospheric temperature, relative humidity, IR window temperature, IR window transmission and camera measurement range. The temperature calculation uses the saved capture parameters.

### Export

| File | Contents |
| --- | --- |
| `<image-name>-analysis.png` | Rendered image with optional colour scale, measurement points and point labels. Point labels require measurement points to be enabled. |

By default, the PNG includes the colour scale, points and point labels. Turn off all options to export only the colourised image. Keep the radiometric source file if you want to recalculate temperatures later. The exported PNG contains the rendered analysis.

## How it works

### 1. Read the measurement grid and camera data

A supported radiometric JPEG contains a visible JPEG and a separate measurement data package. The visible JPEG can include the camera's colour scale, text and markers. ThermoRaster assembles the separate package from the JPEG's radiometric APP1 segments. An FFF file supplies that package directly. The FFF directory identifies the raw image and camera data blocks.

### 2. Decode raw values and calculate temperature

The raw image contains either a sequence of 16-bit values or an embedded 16-bit PNG. For PNG data, the app inflates the image stream with `DecompressionStream` and reconstructs the scanlines. ThermoRaster uses the known byte order for recognised camera metadata and otherwise estimates it from the stored raw median or from differences between neighbouring pixels.

The raw values represent the camera signal. The conversion accounts for emissivity, reflected radiation, atmospheric transmission and the IR window when applicable. It then uses the Planck calibration constants to convert the corrected signal into temperature. The result depends on the quality of the camera calibration and the saved capture parameters. [Glenn J. Tattersall, Thermimage `raw2temp`](https://github.com/gtatters/Thermimage/blob/master/R/raw2temp.R)

### 3. Render the image, scale and labels

JavaScript maps each temperature between the chosen limits to a palette colour. A canvas draws the result at the measurement grid resolution. The camera's original labels and scale are part of the visible preview. ThermoRaster leaves them out by rebuilding the image from the separate grid, then adds its own scale and point markers. A second canvas draws the selected contents for the PNG download.

For standard image files, ThermoRaster computes brightness from the visible pixels. Any labels or scales baked into those pixels remain visible after recolouring.

### 4. Process files locally

File selection, decoding, calculation and export all happen inside the browser. ThermoRaster loads no external scripts and uploads no images. It reads the source file and creates a separate PNG download.

