## OVERVIEW
### Objective
For the LARC Very Small Size Soccer competition, we use a vision algorithm to give information to the other areas working together. The primary objective is to be able to know the position, orientation, and velocity of every robot on our team as well as the position and velocity of the ball. 
### Libraries
[OpenCV 4.5.2](https://opencv.org/releases/) libraries were used for the development of this area.
## ACTUAL STATE
Some of the basic functionalities were already made. These are shown below:
### Color filtering
Applying filtering by limiting the HSV parameters for each color helps to identify the ball and the pattern of each of our robots.
![Original Image](https://drive.google.com/file/d/1h-M35eho1AY0PclAZxO3oulVl9aTDSQ4/view?usp=sharing) ![Red filtering](https://drive.google.com/file/d/1n-g-4XL7mt4lGTr7ZJAx1t8ztVUEll-F/view?usp=sharing)
**Note**: The current version of the vision algorithm is not completed since the calibration.py file is still being initialized and the vision.py file is unfinished.
## Additional modifications and improvements
Currently, there are many modifications that need to be made to the code. These are some of them:
* Finish the unterminated functions from the vision.py file.
* Develop a functional calibration file able to help the vision file work better.
* Localize the other team robots' position and velocity (probably the orientation would be too hard).
## References 
