This repo contains filters for the AviSynth video processing tool.

## HealDeadPixels

My camera sensor has dead pixels. I have used the [PixelPatcher Vegas filter](http://www.playtool.com/pages/pixelpatcher/pixelpatcher.html) for quite some time but I really want to move this to my import flow, which is based on AviSynth. This filter is an attempt to recreate the PixelPatcher functionality in the form of an AviSynth filter.

### Examples

This is what I get when I record a video with the lens cap on.

[![Cap on](http://i352.photobucket.com/albums/r341/ladipro/cap_on.png)](http://i352.photobucket.com/albums/r341/ladipro/cap_on.png)

Going monochrome and applying a very steep luminosity curve yields this.

[![Heal mask](http://i352.photobucket.com/albums/r341/ladipro/hot_pixels_new.png)](http://i352.photobucket.com/albums/r341/ladipro/hot_pixels_new.png)

Using this image as a dead pixel mask with the HealDeadPixels filter heals the original video.

    LoadPlugin("HealDeadPixels.dll")
    HealDeadPixels("pixel_mask.png")

Here's a frame from an an actual real world video, before and after. Can you spot the bad pixels?

[![Video frame](http://i352.photobucket.com/albums/r341/ladipro/real_world.png)](http://i352.photobucket.com/albums/r341/ladipro/real_world.png)

[![Healed video frame](http://i352.photobucket.com/albums/r341/ladipro/real_world_after.png)](http://i352.photobucket.com/albums/r341/ladipro/real_world_after.png)

Just for fun, let's try an extreme dead pixel mask with a test video to see how the pixel interpolation works. Here's the mask.

[![Test heal mask](http://i352.photobucket.com/albums/r341/ladipro/shapes_test.png)](http://i352.photobucket.com/albums/r341/ladipro/shapes_test.png)

Before and after test video frames.

[![Test frame](http://i352.photobucket.com/albums/r341/ladipro/grid.png)](http://i352.photobucket.com/albums/r341/ladipro/grid.png)

[![Healed test frames](http://i352.photobucket.com/albums/r341/ladipro/grid_after.png)](http://i352.photobucket.com/albums/r341/ladipro/grid_after.png)