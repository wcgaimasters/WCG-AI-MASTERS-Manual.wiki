[Previous Page - Section 3 - Development Guide (Python) (1/3)](WCG-AI-Masters-Development-Guide-Python-P1)
***

## Section 3 - Player Program Development Guide (Python)

> **In WCG AI Masters, the data provided by the simulation program are pre-modified in a way that you do not need to consider whether you are Team A or Team B. All coordinates and images are rotated by π and the robot marker colors are swapped to make your team Red and located on the left side of the field. You can always assume that your team is Red and located on the left side whether you are Team A or Team B, or whether it is first half or second half.**

### 3) Data Provided by the Simulation Program
In WCG AI Masters, two different dictionaries are sent from the simulation program to provide information of the game. The keys are shown in Table 18 Dictionary ‘info’ and Table 19 Dictionary ‘f’. You can check ‘general_check-variables.py’ and ‘general_image-fetch.py’ to see how these data are accessible in the player program. You can check [general_check-variables.py](https://github.com/wcgaimasters/examples/blob/master/general_check-variables_py/general_check-variables.py) and [general_image-fetch.py](https://github.com/wcgaimasters/examples/blob/master/general_image-fetch_py/general_image-fetch.py) to see how these data are accessible in the player program.

**3-1. Basic Information Dictionary ‘info’**

The first dictionary is ‘info’ dictionary that contains basic information about the game. **The information held in this dictionary are the values that don’t change throughout the game such as field dimensions and robot specifications. This dictionary is accessible through variable ‘info’ by the player program in the method ‘init_variables()’ (i.e. ‘info[‘game_time’]’ contains the game duration). You should save the information you wish to use in the callback method ‘on_event()’ as class variables.** Note that the information contained in this dictionary will be identical to those shown in [Section 1 – SPECIFICATIONS](WCG-AI-Masters-Specifications-P1) in this document.

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in Dictionary 'info'</b></td>
  </tr>
  <tr>
    <td align="center"><b>Member Variable</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>field</b></td>
    <td>list of floats (length 2)</td>
    <td>Soccer field dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>goal</b></td>
    <td>list of floats (length 2)</td>
    <td>Goal dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>penalty_area</b></td>
    <td>list of floats (length 2)</td>
    <td>Penalty area dimensions [x, y] in m</td>
  </tr>
  <tr>
    <td align="center"><b>goal_area</b></td>
    <td>list of floats (length 2)</td>
    <td>Goal area dimensions [x, y] in m<br>※ Note that none of rules is rulated to this region.</td>
  </tr>
  <tr>
    <td align="center"><b>ball_radius</b></td>
    <td>float</td>
    <td>Soccer ball radius in m</td>
  </tr>
  <tr>
    <td align="center"><b>ball_mass</b></td>
    <td>float</td>
    <td>Soccer ball mass in kg</td>
  </tr>
  <tr>
    <td align="center"><b>robot_size</b></td>
    <td>list of floats (length 5)</td>
    <td>Robot sizes of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>robot_height</b></td>
    <td>list of floats (length 5)</td>
    <td>Robot heights of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>axle_length</b></td>
    <td>list of floats (length 5)</td>
    <td>Axle lengths of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>robot_body_mass</b></td>
    <td>list of floats (length 5)</td>
    <td>Robot body masses of [GK, D1, D2, F1, F2] in kg</td>
  </tr>
  <tr>
    <td align="center"><b>wheel_radius</b></td>
    <td>list of floats (length 5)</td>
    <td>Wheel radii of [GK, D1, D2, F1, F2] in m</td>
  </tr>
  <tr>
    <td align="center"><b>wheel_mass</b></td>
    <td>list of floats (length 5)</td>
    <td>Wheel masses of [GK, D1, D2, F1, F2] in kg</td>
  </tr>
  <tr>
    <td align="center"><b>max_linear_velocity</b></td>
    <td>list of floats (length 5)</td>
    <td>Maximum linear velocity available on each wheel of [GK, D1, D2, F1, F2] in m/s</td>
  </tr>
  <tr>
    <td align="center"><b>max_torque</b></td>
    <td>list of floats (length 5)</td>
    <td>Maximum torque available on each wheel of [GK, D1, D2, F1, F2] in N*m</td>
  </tr>
  <tr>
    <td align="center"><b>resolution</b></td>
    <td>list of ints (length 2)</td>
    <td>Image size [width, height] in pixel dimensions</td>
  </tr>
  <tr>
    <td align="center"><b>number_of_robots</b></td>
    <td>int</td>
    <td>Number of robots</td>
  </tr>
  <tr>
    <td align="center"><b>codewords</b></td>
    <td>list of ints (length 5)</td>
    <td>The hamming codes in decimal values attached as the robot identifier in the image sent to the players. The order is [GK, D1, D2, F1, F2].<br>※ Details are explained in <b>3-3. Image Data</b>.</td>
  </tr>
  <tr>
    <td align="center"><b>game_time</b></td>
    <td>float</td>
    <td>Game duration in s</td>
  </tr>
</table>

**3-2. Frame Dictionary ‘f’**

The second dictionary is ‘f’ dictionary that contains each game frame’s information. **The information held in this dictionary are the values that change throughout the game such as the robot and ball coordinates. Therefore, new ‘f’ is introduced as the input data structure whenever ‘on_event()’ is called (i.e. f[‘coordinates’][0][0][0] contains your team’s GK robot’s x-position).**

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in Dictionary 'f'</b></td>
  </tr>
  <tr>
    <td align="center"><b>Member Variable</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>time</b></td>
    <td>float</td>
    <td>Current game time in s</td>
  </tr>
  <tr>
    <td align="center"><b>score</b></td>
    <td>list of ints (length 2)</td>
    <td>Current scores of [your team, opponent's team]</td>
  </tr>
  <tr>
    <td align="center"><b>reset_reason</b></td>
    <td>int (enumeration)</td>
    <td>Reason for the game pause before current frame<br>The value can be one of following enumerations:
<br>0. NONE – No pause happened.
<br>1. GAME_START – Game just began and the game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">a kick-off</a>.
<br>2. SCORE_MYTEAM – Your team scored and the game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">a kick-off</a>.
<br>3. SCORE_OPPONENT – Opponent’s team scored and the game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">a kick-off</a>.
<br>4. GAME_END – Game just ended.
<br>5. DEADLOCK – <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P9#11-ball-relocation">A ball relocation</a> happened.
<br>6. GOALKICK – Game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P8#10-goal-kick">a goal kick</a>.
<br>7. CORNERKICK – Game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P6#8-corner-kick">a corner kick</a>.
<br>8. PENALTYKICK – Game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P7#9-penalty-kick">a penalty kick</a>.
<br>9. HALFTIME – Second half just began and game is going into <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">a kick-off</a>. 
<br>10. EPISODE_END – Game just ended (replaces GAME_END when ‘repeat’ is true).
<br>※ About ‘repeat’, please refer to the online system documentation.
    </td>
  </tr>
  <tr>
    <td align="center"><b>game_state</b></td>
    <td>int (enumeration)</td>
    <td>Current game state<br>The value can be one of following enumerations:
<br>0. STATE_DEFAULT – Default state
<br>1. STATE_KICKOFF – <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">Kick-off</a> state
<br>2. STATE_GOALKICK – <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P8#10-goal-kick">Goal kick</a> state
<br>3. STATE_CORNERKICK – <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P6#8-corner-kick">Corner kick</a> state
<br>4. STATE_PENALTYKICK – <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P7#9-penalty-kick">Penalty kick</a> state
    </td>
  </tr>
  <tr>
    <td align="center"><b>ball_ownership</b></td>
    <td>bool</td>
    <td>Indicator for whether your team owns the ball (true) or not (false) in special states such as <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">kick-off</a>, <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P6#8-corner-kick">corner kick</a>, <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P7#9-penalty-kick">penalty kick</a>, and <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P8#10-goal-kick">goal kick</a><br>※ This value does not mean anything in default state.</td>
  </tr>
  <tr>
    <td align="center"><b>half_passed</b></td>
    <td>bool</td>
    <td>Indicator for whether the game is currently in first half (false) or in second half (true).</td>
  </tr>
  <tr>
    <td align="center"><b>subimages</b></td>
    <td>list of items</td>
    <td>Image fragments need to be merged with previous image frame to obtain the new frame.<br>※ Details are explained in <b>3-3. Image Data</b>.</td>
  </tr>
  <tr>
    <td align="center"><b>coordinates</b></td>
    <td>list of [your team coordinates list, opponent team coordinates list, ball coordinate list]</td>
    <td>Current robots and ball states<br>※ Although it says optional, coordinates will always be provided in this competition.<br>※ Details are explained in Tables below
    </td>
  </tr>
  <tr>
    <td align="center"><b>EOF</b></td>
    <td>bool</td>
    <td>Marker for the end of frame</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in List 'your team coordinates' or 'opponent team coordinates'</b></td>
  </tr>.
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>robot coordinate list</td>
    <td>GK robot's coordinate</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>robot coordinate list</td>
    <td>D1 robot's coordinate</td>
  </tr>
  <tr>
    <td align="center"><b>[2]</b></td>
    <td>robot coordinate list</td>
    <td>D2 robot's coordinate</td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>robot coordinate list</td>
    <td>F1 robot's coordinate</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>robot coordinate list</td>
    <td>F2 robot's coordinate</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in List 'robot_coordinate'</b></td>
  </tr>
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>float</td>
    <td>x-position of the robot in m</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>float</td>
    <td>y-position of the robot in m</td>
  </tr>
  <tr>
    <td align="center"><b>[2]</b></td>
    <td>float</td>
    <td>Orientation of the robot in rad
<br><b>※ The value is not necessarily in range [-π, π]. Check the actual value and convert it to the range you wish to use.</b></td>
  </tr>
  <tr>
    <td align="center"><b>[3]</b></td>
    <td>bool</td>
    <td>Indicator for whether the robot can currently move or not. Some robots cannot move in special states such as <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P5#7-kick-off">kick-off</a>, <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P6#8-corner-kick">corner kick</a>, <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P7#9-penalty-kick">penalty kick</a>, and <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P8#10-goal-kick">goal kick</a>. Also, a robot cannot move when it is <a href="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/wiki/WCG-AI-Masters-Rules-P9#12-robot-send-out">sent out</a> from the field.</td>
  </tr>
  <tr>
    <td align="center"><b>[4]</b></td>
    <td>bool</td>
    <td>Indicator for whether the robot touched the soccer ball within last time frame. This value is provided since it is hard to find whether the ball and the robot are in contact through coordinates or image.</td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" colspan="3"><b>Information Stored in List 'ball_coordinate'</b></td>
  </tr>
  <tr>
    <td align="center"><b>Index</b></td>
    <td align="center"><b>Data Type</b></td>
    <td align="center"><b>Description</b></td>
  </tr>
  <tr>
    <td align="center"><b>[0]</b></td>
    <td>float</td>
    <td>x-position of the soccer ball in m</td>
  </tr>
  <tr>
    <td align="center"><b>[1]</b></td>
    <td>float</td>
    <td>y-position of the soccer ball in m</td>
  </tr>
</table>

**3-3. Image Data**

In WCG AI Masters, the images sent to the players are not the raw images but a modified image containing same field status. **The image size is 640 x 480.**

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/robot_view.png" width="800"></img><br><b>WCG AI Masters with Player Views Shown</b></p>

In the figure above, the modified images sent to the player programs are shown with a game frame (a full-game sample can be seen [here](https://youtu.be/wYn5Bgq-6go)). **The green field is replaced with a black field, the soccer ball is replaced with an orange ball, and the robot role markers are replaced with special markers.** The image on upper-left corner is sent to Team A and the image on upper-right corner is sent to Team B. Note that Team B’s image is rotated by π and the team colors are swapped.

<table>
  <tr>
    <td></td>
    <td align="center"><b>Your Team</b></td>
    <td align="center"><b>Opponent's Team</b></td>
  </tr>
  <tr>
    <td align="center"><b>Team Marker</b></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red.png" width="80"></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue.png" width="80"></td>
  </tr>
</table>

<table>
  <tr>
    <td></td>
    <td align="center"><b>GK</b></td>
    <td align="center"><b>D1</b></td>
    <td align="center"><b>D2</b></td>
    <td align="center"><b>F1</b></td>
    <td align="center"><b>F2</b></td>
  </tr>
  <tr>
    <td align="center"><b>Role Marker</b></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/GK.png" width="80"></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/D1.png" width="80"></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/D2.png" width="80"></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/F1.png" width="80"></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/F2.png" width="80"></td>
  </tr>
  <tr>
    <td align="center"><b>Hamming Code</b></td>
    <td align="center">000000000</td>
    <td align="center">000011111</td>
    <td align="center">011100011</td>
    <td align="center">101101100</td>
    <td align="center">110110101</td>
  </tr>
  <tr>
    <td align="center"><b>Decimal Value</b></td>
    <td align="center">0</td>
    <td align="center">31</td>
    <td align="center">227</td>
    <td align="center">364</td>
    <td align="center">437</td>
  </tr>
</table>

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/marker_construction.png" width="400"></img><br><b>Marker Construction</b></p>

As can be seen in the table above, the player view marker is an additive color mixture of a red-colored or blue-colored team marker and a green-colored role marker. **Thus, by putting a mask on each of RGB channels, the player view marker can be separated back to a team marker and a role marker.**

From the ∏–shaped team marker, you can determine whether the robot is your robot (red) or opponent’s robot (blue). Also, you can determine the robot’s position and orientation by how the shape is positioned and oriented in the frame image.

From the green-colored role marker, you can identify which robot it is. 9-bit Hamming code schema was used to generate the five distinguishable patterns. For example, the binary Hamming code for F2 robot is ‘110110101’. The square role marker is sliced into 9 small squares. From the highest bit to the lowest bit, the bits are assigned to the small squares located on upper row’s left to right, middle row’s left to right, and lower row’s left to right. Each small square is colored green if the corresponding bit is 1 and colored black if the corresponding bit is 0.

**In WCG AI Masters, image frames are sent in fragments in order to save the communication bandwidth. To use images, please check ‘update()’ implementation in [general_image-fetch.py](https://github.com/wcgaimasters/examples/blob/master/general_image-fetch_py/general_image-fetch.py) example to adopt the recombination method.**

***
[Next Page - Section 3 - Development Guide (Python) (3/3)](WCG-AI-Masters-Development-Guide-Python-P3)