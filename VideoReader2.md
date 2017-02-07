For reading video files, Matlab provides two main video reading systems. One is the _"VideoReader"_, included in _Image Acquisition Toolbox_ and the other one is _"VideoFileReader"_ system, included in the _Computer Vision Toolbox_. The former is used with function _"read(VideoReaderObject, FrameIndex)"_ and the later is a system, thus is used with _"step"_ function.

Both of these methods are not easy to be used in video tracking. In video tracking, we usually need to trim the ends of a video file and crop a specific region of interest out of each frame so that we only process the data which is significant. Additionally, we also sometimes need to resize the whole frame to a suitable resolution for best results. These three simple steps introduce a lot of complexity in handling the video file because to for reading every frame, we would need to keep account of "in-frame index", "out-frame index", "crop rectangle" and "resizing factor". To encapsulate this process, we have created a _"VideoReader2"_ object which combines a simple VideoReader with cropping, trimming and resizing information. With this object, we give a "read2" function for reading the video. 

VideoReader2 object can be created using the following code:

```matlab
vro = VideoReader2;
% to modify an existing video reader, 
% vro = VideoReader2(vro)
```
So, the read2 function acquires a video frame after