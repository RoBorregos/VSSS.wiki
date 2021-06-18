## OVERVIEW
### Objective
For the LARC Very Small Size Soccer competition, we use a vision algorithm to give information to the other areas working together. The primary objective is to be able to know the position, orientation, and velocity of every robot on our team as well as the position and velocity of the ball. 

Before, our team developed a functional c++ algorythm, which included a vision class, a calibration class, and a main algorithm file. Now, we want to translate the previous files to python and also adapt them to work with ROS2.
## ACTUAL STATE
Some of the basic functionalities were already translated. These are shown below:
### Color filtering
Applying filtering by limiting the HSV parameters for each color helps to identify the ball and the pattern of each of our robots.

![Original Image](https://github.com/RoBorregos/VSSS/blob/vision/media/test.png) 

![Orange filtering](https://github.com/RoBorregos/VSSS/blob/vision/media/Orange.jpeg)
### Contour detection
Contour detection was also developed to be able to determine the size of each figure and being able to remove the _noise_ from the original image. This also helps to identify the patterns on the top of each robot. If an area is too big or too small, it gets removed. 

![Contours and areas](https://github.com/RoBorregos/VSSS/blob/vision/media/Contours%20and%20areas.jpeg)

**Note**: The current version of the vision algorithm is not completed since the calibration.py file is still being initialized and the vision.py file is unfinished.
## ADDITIONAL MODIFICATIONS AND IMPROVEMENTS
Currently, many modifications need to be made to the code. These are some of them:
* Finish the unterminated functions from the vision.py file: Some of the functions need to be terminated and then used on the main algorithm to localize each robot's position, velocity, and orientation.
* Develop a functional calibration file able to help the vision file work better: The previous calibration file is still needed to translate from c++ to python.
* Localize the other team robots' position and velocity: The c++ version did not have this feature, but it would be really nice to be able to do that.
## REFERENCES
### Libraries
[OpenCV 4.5.2](https://opencv.org/releases/) libraries were used for the development of this area.