For reading video files, Matlab provides two main video reading systems. One is the _"VideoReader"_, included in _Image Acquisition Toolbox_ and the other one is _"VideoFileReader"_ system, included in the _Computer Vision Toolbox_. The former is used with function _"read(VideoReaderObject, FrameIndex)"_ and the later is a system, thus is used with _"step"_ function.

Both of these methods are not easy to be used in video tracking. In video tracking, we usually need to trim the ends of a video file and crop a specific region of interest out of each frame so that we only process the data which is significant. Additionally, we also sometimes need to resize the whole frame to a suitable resolution for best results. These three simple steps introduce a lot of complexity in handling the video file because to for reading every frame, we would need to keep account of "in-frame index", "out-frame index", "crop rectangle" and "resizing factor". To encapsulate this process, we have created a _"VideoReader2"_ object which combines a simple VideoReader with cropping, trimming and resizing information. With this object, we give a "read2" function for reading the video. 

VideoReader2 object can be created using the following code:

```matlab
vro = VideoReader2;
% to modify an existing video reader, 
% vro = VideoReader2(vro)
```

### Trimming

In video tracking, we often use a high speed camera for capturing video. High speed implies that only a couple of seconds in real life will create hundreds of frames in the video file. So, just before and after the actual object motion, it becomes inevitable for the expreimenter to avoid the extra frames. We don't want to process those frames because it would impart a lot of load on the processor and more importantly, because in most cases, the data we need to analyze won't be useful if those extra frames are also included. So, in the VideoReader2, there are 3 variables called ifi, ofi and TotalNumberOfFrames. ifi is the In-Frame, at which the video actually should have started, Out-Frame is the last desirable frame and TotalNumberofFrames just gives the number of frames included in the trimmed section. So now after trimming, ifi will serve as the first frame of the whole video.
 
### Cropping

In video processing, to avoid processing extra pixels of a video frame, we often desire to define a region of interest. To incorporate this cropping, there is a CropRect variable in the video reader 2 which contains the cropping rectangle's coordinates and dimensions. So, now, the (1,1) pixel of a video frame is actually the top left pixel of the crop rectangle instead.
 
### Pre-magnification

Matlab imresize function not just increases the number of pixels in an image, it also interpolates to create new information. This process actually enhances the image quality artificially. To maintain a balance between quality and the memory requirements to handle big images, there is this variable PreMag, in video reader 2 objects which magnify the finally cropped frames.
 
### BinrayThreshold

To convert a grayscale to binary logical image, the practice is to define a gray level above or below which pixels are converted to white or black. Usually, the same threshoold is used for the whole video but in PhysTrack, we can assign different thresholds for different frames of the video. In this way, the system interpolates in between these KeyFrames to obtain another threshold. This is useful for processing those videos where lighting conditions don't remain the same throughout the video. 

Normally, this variable is empty but if a Nx2 array is defined, PhysTrack will consider (:,1) entries to be the frame numbers and (:, 2) there respective threshold. For interpolation, PhysTrack fits the points on polynomial functions of maximum possible degrees and fits the threshold into it.