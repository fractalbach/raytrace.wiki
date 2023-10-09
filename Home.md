Welcome to the raytrace wiki!

# Showcase

![output](https://github.com/fractalbach/raytrace/assets/32124562/68a61d64-b81e-47ce-bdc2-1a593ae4f493)

Same scene as found in the tutorial, rendered with 16 samples per pixel, and 8 maximum depth. The program is run by passing a `--frame INT` argument to, and the position of the camera is defined based on the frame number,
```cpp
double period = 60.0;
double t      = 2.0 * pi * frame / period;
double x      = 13.0 * cos(t) + 0.1;
double z      = 13.0 * sin(t) + 0.1;
cam.lookfrom  = point3(x, 2, z);
```
I used ffmpeg to convert all of the png images into a gif, by running the command,
```
ffmpeg -r 24 -i 'out/second/png/%d.png' out/second/output.gif
```