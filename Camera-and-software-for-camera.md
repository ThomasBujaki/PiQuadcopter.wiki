Camera:
   currently using the oxmcam package. It can output ,rgba files which are raw bitmap video files.

   If we use only the rgba file output as the image viewer then we can get a sence for how the images are saved. oxmcam does not use the alpha channel so it is set to a constant of 255 (ff), this ff can be used to separate pixels easily. the .rgba output is a data file of raw pixel readings 672*480*4*framenumber bytes long.