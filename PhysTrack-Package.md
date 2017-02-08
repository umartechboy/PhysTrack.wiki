To access the functions inside +PhysTrack directory, one doesn't need to include the folder in current path of Matlab. The "+" sign in the start indicates that PhysTrack is a package which means that all of it's contents can be accessed using a "PhysTrack." prefix. For example, function "VideoReader2" returns a VideoReader2 struct. To access it, following code can be used:

```matlab
`vro = PhysTrack.VideoReader2`
```

Some important functions in this directory, their working and the usual usage scenarios are explained in the following sections.
The PhysTrack package includes all of the user level functions to be used for processing videos, extracting positional data and performing analysis.

Following is a list of some important functions included in this package:

## Extracting Data From the Video

### AdjustBrightnessContrast(image, brightnessCorrectionFactor, contrastCorrectionFactor)

AdjustBrightnessContrast Adjusts brightness and contrast of an image. Correction factors' domain is [-1,+1]. This function can also be used with _SetPreProcessingFunction_ to hook with the _read2_ function. This way, just after applying the cropping and trimming, read2 will run the specified function on the final frame. The processed frame will be used in further analysis.

AdjustBrightnessContrast(I, 0, 0), AdjustBrightnessContrast(I) returns the original image

AdjustBrightnessContrast(I, 1, 1) returns an image with maximum contrast and brightness

AdjustBrightnessContrast(I, -1, -1) returns an image with minimum contrast and brightness

### ConvertVideoToBinary (videoReader2Object)

This function is a helper for using the binary video conversion GUI. 
To convert an existing RGB video reader object to binary use this function to call the convertToBin GUI. The GUI provides necessary tools to specify different thresholds at different indices and color of background of the frame

### CorrectHSV (image, hue, saturation, vibrance)

Similar to AdjustBrightnessContrast, this function Applies correction factors on the Hue, Saturation and Vibrance of the given image I. Domain for each factor is [-1,+1]. 

### GetObjects(videoReader2Object)

Gets objects in the first frame of the video reader object. It will show a GUI tool to manually define objects. The tool can also detect object on the basis of binary threshold and movement detection.

### read2(vro, frameNumber, indIsAbsolute, forceRGB)

This function has mnay working modes and depending upon the kind and types of arguments, can give differnet result. Basically, it is used to read an image frame from a PHYSTRACK.VIDEOREADER2 object. It will use the trimming, cropping, rescaling and binary conversion information embedded in the video reader object and return a final frame after all operations. If a pre-processing function is assigned, it will then apply that function on the final frame and return the image.
 

```matlab
I = PhysTrack.read2(vro, 1);
%    returns the first frame of the video reader after
%    performing all operations. It will return a binary image if the video
%    reader contains binary conversion data.
% 
I = PhysTrack.read2(vro, 1, 1);
%    returns the first image of the video sequence
%    regardless of the trimming ifformation.
%
I = PhysTrack.read2(vro, 1, false, true);
%    returns the first frame of the trimmed
%    video in RGB, regardless of the binary conversion data which may be
%    embedded in the video reader object.
```

### SetPreProcessingFunction

This function assigns another function which will be used to pre-process each video frame before further processing by the library. The function must take NxM wide uint8 RGB array and return back an image of the same dimensions and bit depth.


### TrimVideo

interacts with the user using a GUI tool to obtain the trimming information for a given videoreader2 object. The usage of  the GUI is extremely simple and self explanatory.

### VideoDecodder

This function simply converts a compressed video to raw AVI. When using a compressed video, the whole process is slowed down because of the way video reading functino works. To fetch any frame N in a video sequence, the video reader function has to convert all the preceding frames first because in a compressed video, no frame is independent of its previous frames. This is resolved by converting the whole video into raw AVI which stores a BitmapImage for every frame, independent of the history. This could have been done on the RAM but for bigger vidfeo, the memory requirements are so enormous that its better to wait for the video conversion than to fill the whole RAM space with giant Bitmap data arrays.

### VideoReader2

VideoReader2 Gets a new video reader 2 object. In contrast to a usual video reader object from the image acquisition toolbox, the video reader2 object embeds the cropping, trimming, pre-magnification and binary conversion information in a single object. This is necessary to reduce the repetitive process to be done to fetch every frame from the video file. 
 
There are separate GUIs avaiable for each step of conversion, but PhysTrack.VideoReader2 presents all these tools in sequence to allow the user to go through all the steps interactively. Finally, it returns a video reader 2 object.
 
Trimming:

In video tracking, we often use a high speed camera for capturing video. High speed implies that only a couple of seconds in real life will create hundreds of frames in the video file. So, just before and after the actual object motion, it becomes inevitable for the expreimenter to avoid the extra frames. We don't want to process those frames because it would impart a lot of load on the processor and more importantly, because in most cases, the data we need to analyze won't be useful if those extra frames are also included. So, in the VideoReader2, there are 3 variables called ifi, ofi and TotalNumberOfFrames. ifi is the In-Frame, at which the video actually should have started, Out-Frame is the last desirable frame and TotalNumberofFrames just gives the number of frames included in the trimmed section. So now after trimming, ifi will serve as the first frame of the whole video.
 
Cropping:

In video processing, to avoid processing extra pixels of a video frame, we often desire to define a region of interest. To incorporate this cropping, there is a CropRect variable in the video reader 2 which contains the cropping rectangle's coordinates and dimensions. So, now, the (1,1) pixel of a video frame is actually the top left pixel of the crop rectangle instead.
 
Pre-magnification

Matlab imresize function not just increases the number of pixels in an image, it also interpolates to create new information. This process actually enhances the image quality artificially. To maintain a balance between quality and the memory requirements to handle big images, there is this variable PreMag, in video reader 2 objects which magnify the finally cropped frames.
 
BinrayThreshold

To convert a grayscale to binary logical image, the practice is to define a gray level above or below which pixels are converted to white or black. Usually, the same threshoold is used for the whole video but in PhysTrack, we can assign different thresholds for different frames of the video. In this way, the system interpolates in between these KeyFrames to obtain another threshold. This is useful for processing those videos where lighting conditions don't remain the same throughout the video. 

Normally, this variable is empty but if a Nx2 array is defined, PhysTrack will consider (:,1) entries to be the frame numbers and (:, 2) there respective threshold. For interpolation, PhysTrack fits the points on polynomial functions of maximum possible degrees and fits the threshold into it.
