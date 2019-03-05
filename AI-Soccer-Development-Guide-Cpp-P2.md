[Previous Page - Section 3 - Development Guide (C++) (1/3)](AI-Soccer-Development-Guide-Cpp-P1)
***

## Section 3 - Player Program Development Guide (C++)

> **In AI Soccer, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 3) Data Provided by the Simulation Program
In AI Soccer, two different data structures are sent from the simulation program to provide information of the game. These two data structures are defined in [common/ai_base.hpp](https://github.com/wcgaimasters/examples/blob/master/common/ai_base.hpp). You can check [general_check-variables.cpp](https://github.com/wcgaimasters/examples/blob/master/general_check-variables_cpp/general_check-variables.cpp) and [general_image-fetch.cpp](https://github.com/wcgaimasters/examples/blob/master/general_image-fetch_cpp/general_image-fetch.cpp) to see how these data are accessible in the player program.

**3-1. Basic Information Data Structure ‘game_info’**

The first structure is ‘game_info’ structure that contains basic information about the game. **The information held in this structure are the values that don’t change throughout the game such as field dimensions and robot specifications. This structure is accessible through variable ‘info’ by the player program from when the virtual method ‘init()’ is called (i.e. ‘info.game_time’ contains the game duration).** Note that the information contained in this structure will be identical to those shown in [Section 1 – SPECIFICATIONS](AI-Soccer-Specifications-P1) in this document.

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in Data Structure 'game_info'</b></td>
  </tr>
  <tr>
    <td align="center"><b>Member Variable</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>field</b></td>
    <td>std::array&lt;double, 2&gt;</td>
    <td>Soccer field dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>goal</b></td>
    <td>std::array&lt;double, 2&gt;</td>
    <td>Goal dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>penalty_area</b></td>
    <td>std::array&lt;double, 2&gt;</td>
    <td>Penalty area dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>goal_area</b></td>
    <td>std::array&lt;double, 2&gt;</td>
    <td>Goal area dimensions [x, y] in m<br>※ Note that none of rules is rulated to this region.</td>
  </tr>
  <tr>
    <td align="center"><b>ball_radius</b></td>
    <td>double</td>
    <td>Soccer ball radius in m</td>
  </tr>
  <tr>
    <td align="center"><b>ball_mass</b></td>
    <td>double</td>
    <td>Soccer ball mass in kg</td>
  </tr>
  <tr>
    <td align="center"><b>robot_size</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Robot sizes of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>robot_height</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Robot heights of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>axle_length</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Axle lengths of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>robot_body_mass</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Robot body masses of [GK, D1, D2, F1, F2] in kg</td>
  </tr>
  <tr>
    <td align="center"><b>wheel_radius</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Wheel radii of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>wheel_mass</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Wheel masses of [GK, D1, D2, F1, F2] in kg</td>
  </tr>
  <tr>
    <td align="center"><b>max_linear_velocity</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Maximum linear velocity available on each wheel of [GK, D1, D2, F1, F2] in m/s</td>
  </tr>
  <tr>
    <td align="center"><b>max_torque</b></td>
    <td>std::array&lt;double, 5&gt;</td>
    <td>Maximum torque available on each wheel of [GK, D1, D2, F1, F2] in N*m</td>
  </tr>
  <tr>
    <td align="center"><b>resolution</b></td>
    <td>std::array&lt;std::size_t, 2&gt;</td>
    <td>Image size [width, height] in pixel dimensions</td>
  </tr>
  <tr>
    <td align="center"><b>number_of_robots</b></td>
    <td>std::size_t</td>
    <td>Number of robots</td>
  </tr>
  <tr>
    <td align="center"><b>codewords</b></td>
    <td>std::vector&lt;std::size_t, 5&gt;</td>
    <td>The hamming codes in decimal values attached as the robot identifier in the image sent to the players. The order is [GK, D1, D2, F1, F2].<br>※ Details are explained in 3-3. Image Data.</td>
  </tr>
  <tr>
    <td align="center"><b>game_time</b></td>
    <td>double</td>
    <td>Game duration in s</td>
  </tr>
</table>

***
[Next Page - Section 3 - Development Guide (C++) (3/3)](AI-Soccer-Development-Guide-Cpp-P3)