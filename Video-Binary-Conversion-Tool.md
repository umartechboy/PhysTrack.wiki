A binary image is an image in which the pixels are either true or false, meaning, either they are white or black. An RGB can be converted to binary using many methods one of them being grayscale thersholding. What this technique does is that it converts the image to grayscale first, and then operate each pixel with a binary "Greater than" operator. The value used with this operator is called the binary threshold. As a result, the algorithm traverses through all the pixels, comparing their grayscale level to the threshold value. If the threshold is smaller or equal, the pixel is converted to black or to white if it is greater. This can also be done  with inverted color output.

Now, for video tracking, we usually need to convert the RGB frames to binary in such a way that the desired moving objects are distinguished clearly from the background in the final image. i.e. if the grayscale level of object clearly remains different than the background's extreme levels, after thresholding, both parts will be converted to opposite colors, making the objects detectable by the machine. This way, the algorithm can track the position of the object just by estimating it's new position in coming frames.

For each image, defining an accurate threshold can be a challenging job without a proper tool. One very useful tool to determine threshold is the image histogram. A histogram is an intensity-frequency plot of the image. It contains intensity levels from 0 to maximum possible (255 in an uint8 image) on the horizontal axis and the number of pixels sharing that level from 0 to a scaled maximum on the vertical axis. I the following screen shot, tiny dark particles can be seen floating on a uniform background. A sharp peek can be seen in the histogram indicating that most of the pixels of the image share a similar grayscale level which is the background color. The peek for the particles is so small that it cannot be seen in comparison to the background's peek. But, it is very obvious to mark a threshold just before (or after, in some cases) the peek.

![Video Binary Conversion Tool](http://i.imgur.com/rPoVeEB.png)

Now, for a video, sometimes, a single threshold isn't suitable for the whole video. So, we need to specify a trend in the change of this threshold. The video binary conversion tool provides the facility of insert "Key-Frames" on any frame of the video. When the user inserts a key frame at a specific index, the GUI associates the currently previewing threshold with that index. The user can insert as many key frames as required. If no, or a single key frame is inserted, the same threshold is used for the whole video. When more than 1 thresholds are specified, PhysTrack will create a polynomial function with the maximum possible degree and fit the indices-threshold data to that function, thus interpolating a value for any frame that comes in between these frames.

To handle these key frames, the GUI gives some useful controls. Seek bar can be used to seek different frames of the video. The inserted key frames are previewed beneath the seek bar in a horizontal bar as seen in the above screenshot. Seek controls contain different buttons to scroll through specific frames of the video.

* |<<, >>| Start/end of video

* P, N Previous/Next Key Frame

* <, > Previous/Next Frame

* Preview, play through all frames

Pressing the "Insert keyframe" button inserts the currently set threshold level to the current frame of the video.
A intensity-frequency plot of all the image. The vertical red line is the threshold. Similarly, "remove current" will remove any keyframe present on the current index. "Reset Threshold lets the user click on the histogram to visually set a threshold level.

Following Code should be used to convert a video into binary:

```matlab
% vro = PhysTrack.VideoReader; % create a video reader object if absent
% vroBinary = PhysTrack.ConvertVideoToBinary(vro);
```
