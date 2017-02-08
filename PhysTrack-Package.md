To access the functions inside +PhysTrack directory, one doesn't need to include the folder in current path of Matlab. The "+" sign in the start indicates that PhysTrack is a package which means that all of it's contents can be accessed using a "PhysTrack." prefix. For example, function "VideoReader2" returns a VideoReader2 struct. To access it, following code can be used:

```matlab
`vro = PhysTrack.VideoReader2`
```

Some important functions in this directory, their working and the usual usage scenarios are explained in the following sections.

The PhysTrack package includes all of the user level functions to be used for processing videos, extracting positional data and performing analysis.

All the functions are further divided into four major groups:

<a href="https://github.com/umartechboy/PhysTrack/wiki/Preparing-the-Video-for-Analysis">Preparing the video for analysis</a>

<a href="https://github.com/umartechboy/PhysTrack/wiki/Extracting-the-Positional-Data">Extracting the Positional Data</a>

<a href="https://github.com/umartechboy/PhysTrack/wiki/Analyzing-the-Positional-Data">Analyzing the Positional Data</a>

<a href="https://github.com/umartechboy/PhysTrack/wiki/Auxiliary-Functions-in-the-PhysTrack-Package">Auxiliary Functions</a>