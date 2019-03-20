[Previous Page - Section 2 - Rules (7/9)](WCG-AI-Masters-Rules-P7)
***

## Section 2 - RULES
### 10) Goal Kick

A penalty kick can happen after either [a deadlock in penalty area](WCG-AI-Masters-Rules-P3#4-deadlock), [penalty area fouls](WCG-AI-Masters-Rules-P4#5-penalty-area-fouls), or [a ball out](WCG-AI-Masters-Rules-P4#6-ball-out). In the goal kick, one team gets the ball ownership and initiates the game by the owner team’s GK robot kicking the ball. Within a penalty kick, **no robots except the ball owner team’s GK robot can move** until one of following happens:

① The ball owner team’s GK robot kicks the ball.

② 3 seconds have been passed without the ball touched by the robot.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/goalkick.png" width="800"></img><br><b>Goal Kick Formation (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Goal Kick Formation Positions and Orientations</b></td>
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
    <td align="center">(-2.5, 0.45)</td>
    <td align="center">0</td>
    <td align="center">(0.5, -0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(-2.5, -0.45)</td>
    <td align="center">0</td>
    <td align="center">(0.5, 0.8)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(-1.5, 0.8)</td>
    <td align="center">0</td>
    <td align="center">(-0.5, -0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(-1.5, -0.8)</td>
    <td align="center">0</td>
    <td align="center">(-0.5, 0.45)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(-3.25, 0)</td>
  <tr>
</table>

**In case when Team B is the ball owner, the positions and orientations will be rotated by π with two team’s roles swapped.**

***
[Next Page - Section 2 - Rules (9/9)](WCG-AI-Masters-Rules-P9)