PhysTrack contains numerous functions and scripts which may not be of interest in video tracking process. Still, there are a couple of functions which can be sued to minimize amount of work and effort required for the whole process.

## cascade

This function arranges all the open figures in a uniform manner, making it very easy to view all the data at once.

## StructToArr(struct), ArrToStr(array)

The trajectories returned by the automatic trackers are in form of structs. Most of the functions included in PhysTrack can actually work very well with these structs but still, some users like to have their data in arrays. These two simple functions can easily perform this conversion between structs to arrays.

## StructOp(struct, operand, operator)

Matlab doesn't allow to operate a scalar quantity directly with a struct. However, PhysTrack contains a workaround to operate structs with simple mathematical operators like "*", "/", "+", "-", ">" etc.

```matlab
twoTimesTheTrajectory = StructOp(trajectory, 2, '*');
ValueIsGreaterThan4 = StructOp(trajectory, 4, '>');
```

## GetColor(RequiredColor, GetName, GetInverseColor)

In plotting, we often need a color, the RGB values of which are unknown. For example, we need to display a line in Rosy Brown, we can use the following code to get the RGB values of Rosy Brown
```matlab
rgb = PhysTrack.GetColor('Rosybrown');
ColorName = PhysTrack.GetColor([176, 23, 31], true);
% this will return 'Indian Red'
```