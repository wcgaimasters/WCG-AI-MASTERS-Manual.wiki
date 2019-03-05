[Previous Page - Section 3 - Development Guide (C++) (1/3)](AI-Soccer-Development-Guide-Cpp-P1)
***

## Section 3 - Player Program Development Guide (C++)

> **In AI Soccer, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 3) Data Provided by the Simulation Program
In AI Soccer, two different data structures are sent from the simulation program to provide information of the game. These two data structures are defined in [common/ai_base.hpp](https://github.com/wcgaimasters/examples/blob/master/common/ai_base.hpp). You can check [general_check-variables.cpp](https://github.com/wcgaimasters/examples/blob/master/general_check-variables_cpp/general_check-variables.cpp) and [general_image-fetch.cpp](https://github.com/wcgaimasters/examples/blob/master/general_image-fetch_cpp/general_image-fetch.cpp) to see how these data are accessible in the player program.

**3-1. Basic Information Data Structure ‘game_info’**

The first structure is ‘game_info’ structure that contains basic information about the game. **The information held in this structure are the values that don’t change throughout the game such as field dimensions and robot specifications. This structure is accessible through variable ‘info’ by the player program from when the virtual method ‘init()’ is called (i.e. ‘info.game_time’ contains the game duration).** Note that the information contained in this structure will be identical to those shown in [Section 1 – SPECIFICATIONS](AI-Soccer-Specifications-P1) in this document.


***
[Next Page - Section 3 - Development Guide (C++) (3/3)](AI-Soccer-Development-Guide-Cpp-P3)