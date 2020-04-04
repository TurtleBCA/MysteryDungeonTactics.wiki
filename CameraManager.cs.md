Gives functionality to camera, providing methods to control the camera by setting orientation, following a character etc.
```c# 
public void Awake()
```
Sets main camera

```c# 
public static void SetCamera(Vector3 newTargetPos, float newAngleOfElevation, float newRadius, float newYRotation)
```
**Vector3 newTargetPos** - position in 3D space to center camera around

**float newAngleOfElevation** - angle of elevation to set camera (determines y position of camera)

**float newRadius** - distance from center (hypotenuse)

**float newYRotation** - y rotation (euler angle) of camera to point at

Sets camera to the orientation based on the 4 given parameters.