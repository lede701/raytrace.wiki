## What is ray tracing?

Ray tracing is the process of following rays from the camera or virtual eye in a virtual 3D world.  The process typically will result in very life like images that the computer generates from very complex math algorithms.  If you wonder how life like these images can be just watch a major motion picture these days, or have a look at Pixar.

## Current Limitations of Ray Tracing

The biggest limitation of ray tracing is sending out thousands of rays into the virtual world to calculate the value for each pixel in a virtual scene.  The engine doesn't have any optimizations yet so each pixel in an image will increase the render time significantly.  Based on the anti-aliasing algorithms each pass has to check every object in the virtual world to check for a collision.  For example an image that is 1920 pixels by 1080 pixels will currently take 10,368,000,000 calculations.  Here is the equation to figure out the number of calculations:

width x height x passes x world objects

For our example this is 1920 x 1080 x 100 x 50 which is 10 billion 268 million calculations.  Optimization is really needed so every ray that is cast from the camera isn't check with every object.
