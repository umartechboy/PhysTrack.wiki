To access the functions inside +PhysTrack directory, one doesn't need to include the folder in current path of Matlab. The "+" sign in the start indicates that PhysTrack is a package which means that all of it's contents can be accessed using a "PhysTrack." prefix. For example, function "VideoReader2" returns a VideoReader2 struct. To access it, following code can be used:

```matlab
`vro = PhysTrack.VideoReader2`
```

Some important functions in this directory, their working and the usual usage scenarios are explained in the following sections.