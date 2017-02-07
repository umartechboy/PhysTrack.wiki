To access the functions inside +PhysTrack directory, one doesn't need to include the folder in current path of Matlab. The "+" sign in the start indicates that PhysTrack is a package which means that all of it's contents can be accessed using a "PhysTrack." prefix. For example, function "VideoReader2" returns a VideoReader2 struct. To access it, following code can be used:

```matlab
`vro = PhysTrack.VideoReader2`
```

Some important functions in this directory, their working and the usual usage scenarios are explained in the following sections.
The PhysTrack package includes all of the user level functions to be used for processing videos, extracting positional data and performing analysis.

Following is a list of some important functions included in this package:

## Extracting Data From the Video

### AdjustBrightnessContrast

AdjustBrightnessContrast Adjusts brightness and contrast of an image. Correction factors' domain is [-1,+1]. This function can also be used with _SetPreProcessingFunction_ to hook with the _read2_ function. This way, just after applying the cropping and trimming, read2 will run the specified function on the final frame. The processed frame will be used in further analysis.

AdjustBrightnessContrast(I, 0, 0), AdjustBrightnessContrast(I) returns the original image

AdjustBrightnessContrast(I, 1, 1) returns an image with maximum contrast and brightness

AdjustBrightnessContrast(I, -1, -1) returns an image with minimum contrast and brightness

### ConvertVideoToBinary


CorrectHSV
GetObjects
read2
SetPreProcessingFunction
TrimVideo
VideoDecodder
<a href="https://github.com/umartechboy/PhysTrack/tree/master/GUIs">3.1.1 VideoReader2</a>