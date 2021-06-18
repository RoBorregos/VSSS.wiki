## OVERVIEW
### Objective
For the LARC Very Small Size Soccer competition, we use a vision algorithm to give information to the other areas working together. The primary objective is to be able to know the position, orientation, and velocity of every robot on our team as well as the position and velocity of the ball. 
## ACTUAL STATE
Some of the basic functionalities were already made. These are shown below:
### Color filtering
Applying filtering by limiting the HSV parameters for each color helps to identify the ball and the pattern of each of our robots.

![Original Image](https://github.com/RoBorregos/VSSS/blob/vision/media/test.png) 

![Orange filtering](https://github.com/RoBorregos/VSSS/blob/vision/media/Orange.jpeg)
### Contour detection
Contour detection was also developed in order to be able to determine the size of each figure and being able to remove the _noise_ from the original image. This also helps to identify the patterns on the top of each robot. If an area is too big or too small, it gets removed. 

![Contours and areas](https://github.com/RoBorregos/VSSS/blob/vision/media/Contours%20and%20areas.jpeg)

**Note**: The current version of the vision algorithm is not completed since the calibration.py file is still being initialized and the vision.py file is unfinished.
## Additional modifications and improvements
Currently, there are many modifications that need to be made to the code. These are some of them:
* Finish the unterminated functions from the vision.py file.
* Develop a functional calibration file able to help the vision file work better.
* Localize the other team robots' position and velocity (probably the orientation would be too hard).
## References 
### Libraries
[OpenCV 4.5.2](https://opencv.org/releases/) libraries were used for the development of this area.