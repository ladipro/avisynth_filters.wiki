One disadvantage of shooting in "non-raw" video formats is that the in-camera color temperature settings are critical. While some information will always be lost when correcting colors in post, it is still a useful transformation that can salvage messed up footage. I'm bringing you a very simple color temperature shifting AviSynth filter.

### Usage

The filter exports one function `KelvinColorShift()` which takes the clip and two integers between 1000 and 10000. The first integer is the color temperature at which the clip was shot and the second one is the desired color temperature. For example, if a clip was shot on a sunny day but the camera was set to 4000 K by mistake, the script would look something like this.

    LoadPlugin("KelvinColorShift.dll")
    ConvertToRGB()
    KelvinColorShift(4000, 5500)

The function requires the clip to be in one of the RGB color spaces. Use `ConvertToRGB()` if needed.

### Examples

Here are thumbnails of a series of clips of the same scene, taken at different camera settings and processed by the filter. The `FFFF-TTTT.jpg` name format contains the temperature at which the clip was shot (`FFFF`) and the converted/target color temperature (`TTTT`).

[![Color shift test](http://i352.photobucket.com/albums/r341/ladipro/kelvin-test.png)](http://i352.photobucket.com/albums/r341/ladipro/kelvin-test.png)

Ideally all thumbnails in each column would look exactly the same. In my case I got a green tint when converting from higher to lower temps, and a magenta tint when converting from lower to higher temps. This is not unexpected, after all there are always two dimensions to a color and this filter is one dimensional. But it is satisfactory and works fine for my purposes.