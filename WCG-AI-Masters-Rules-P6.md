[Previous Page - Section 2 - Rules (5/9)](WCG-AI-Masters-Rules-P5)
***

## Section 2 - RULES
### 8) Corner Kick

A corner kick can happen after either [a deadlock in corner area](WCG-AI-Masters-Rules-P3#4-deadlock) or [a ball out](WCG-AI-Masters-Rules-P9#12-robot-send-out). In the corner kick, one team gets the ball ownership and initiates the game by the owner team’s F2 robot kicking the ball. Within a corner kick, **no robots except the ball owner team’s F2 robot can move** until one of following happens:

① The ball owner team’s F2 robot kicks the ball.

② 3 seconds have been passed without the ball touched by the robot.

**Based on where the corner of interest is located and which team has the ball ownership, different corner kick formations are used.**

**8-1. Corner Kick by Defense**

If the corner of interest is located closer to the ball owner team’s goal, a defensive corner kick formation is used.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/corner_defense_1.png" width="800"></img><br><b>Corner Kick by Defense Formation 1 (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Corner Kick by Defense Formation 1 Positions and Orientations</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A<br>Ball Owner</b></td>
    <td align="center" colspan="2"><b>Team B<br>Not Ball Owner</b></td>
  </tr>
  <tr>
    <td align="center"><b>GK</b></td>
    <td align="center">(-3.8, 0.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.8, 0.0)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D1</b></td>
    <td align="center">(-2.25, 1.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(1.5, -0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(-3.25, 1.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(1.5, 0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(-3.25, 0)</td>
    <td align="center">0</td>
    <td align="center">(0.5, -0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(-2.75, 2.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(0.5, 0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(-2.75, 1.5)</td>
  <tr>
</table>

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/corner_defense_2.png" width="800"></img><br><b>Corner Kick by Defense Formation 2 (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Corner Kick by Defense Formation 2 Positions and Orientations</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A<br>Ball Owner</b></td>
    <td align="center" colspan="2"><b>Team B<br>Not Ball Owner</b></td>
  </tr>
  <tr>
    <td align="center"><b>GK</b></td>
    <td align="center">(-3.8, 0.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.8, 0.0)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D1</b></td>
    <td align="center">(-3.25, 1.0)</td>
    <td align="center">π/2</td>
    <td align="center">(1.5, -0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(-2.25, 1.0)</td>
    <td align="center">π/2</td>
    <td align="center">(1.5, 0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(-3.25, 0)</td>
    <td align="center">0</td>
    <td align="center">(0.5, -0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(-2.75, -2.0)</td>
    <td align="center">π/2</td>
    <td align="center">(0.5, 0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(-2.75, -1.5)</td>
  <tr>
</table>

**Note that positions of some robots in two defensive corner kick formations are not vertically flipped versions of each other (all defenders and Team B’s forwards positions are switched). In case when Team B is the ball owner, the positions and orientations will be rotated by π with two team’s roles swapped.**

**8-2. Corner Kick by Offense**

If the corner of interest is located farther from the ball owner team’s goal, an offensive corner kick formation is used.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/corner_offense_1.png" width="800"></img><br><b>Corner Kick by Offense Formation 1 (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Corner Kick by Offense Formation 1 Positions and Orientations</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A<br>Ball Owner</b></td>
    <td align="center" colspan="2"><b>Team B<br>Not Ball Owner</b></td>
  </tr>
  <tr>
    <td align="center"><b>GK</b></td>
    <td align="center">(-3.8, 0.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.8, 0.0)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D1</b></td>
    <td align="center">(3.25, 1.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(3.25, -0.5)</td>
    <td align="center">π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(2.25, 1.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(3.25, 0.5)</td>
    <td align="center">π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(2.25, 0)</td>
    <td align="center">0</td>
    <td align="center">(2.25, -0.5)</td>
    <td align="center">π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(2.75, 2.0)</td>
    <td align="center">-π/2</td>
    <td align="center">(2.25, 0.5)</td>
    <td align="center">π/2</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(2.75, 1.5)</td>
  <tr>
</table>

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/corner_offense_2.png" width="800"></img><br><b>Corner Kick by Offense Formation 2 (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Corner Kick by Offense Formation 2 Positions and Orientations</b></td>
  </tr>
  <tr>
    <td></td>
    <td align="center" colspan="2"><b>Team A<br>Ball Owner</b></td>
    <td align="center" colspan="2"><b>Team B<br>Not Ball Owner</b></td>
  </tr>
  <tr>
    <td align="center"><b>GK</b></td>
    <td align="center">(-3.8, 0.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.8, 0.0)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D1</b></td>
    <td align="center">(2.25, -1.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.25, -0.5)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(3.25, -1.0)</td>
    <td align="center">π/2</td>
    <td align="center">(3.25, 0.5)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(2.25, 0)</td>
    <td align="center">0</td>
    <td align="center">(2.25, -0.5)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(2.75, -2.0)</td>
    <td align="center">π/2</td>
    <td align="center">(2.25, 0.5)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(2.75, -1.5)</td>
  <tr>
</table>

**Note that positions of some robots in two offensive corner kick formations are not vertically flipped versions of each other (all defenders and Team A’s forwards positions are switched). In case when Team B is the ball owner, the positions and orientations will be rotated by π with two team’s roles swapped.**

***
[Next Page - Section 2 - Rules (7/9)](WCG-AI-Masters-Rules-P7)