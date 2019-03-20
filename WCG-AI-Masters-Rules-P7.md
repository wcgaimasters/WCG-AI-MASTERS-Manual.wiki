[Previous Page - Section 2 - Rules (6/9)](WCG-AI-Masters-Rules-P6)
***

## Section 2 - RULES
### 9) Penalty Kick

A penalty kick can happen after either [a deadlock in penalty area](WCG-AI-Masters-Rules-P3#4-deadlock) or [penalty area fouls](WCG-AI-Masters-Rules-P4#5-penalty-area-fouls). In the penalty kick, one team gets the ball ownership and initiates the game by the owner team’s F2 robot kicking the ball. Within a penalty kick, **no robots except the ball owner team’s F2 robot can move** until one of following happens:

① The ball owner team’s F2 robot kicks the ball.

② 3 seconds have been passed without the ball touched by the robot.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/penaltykick.png" width="800"></img><br><b>Penalty Kick Formation (Ball Owner: Team A)</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Penalty Kick Formation Positions and Orientations</b></td>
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
    <td align="center">(0.5, -0.8)</td>
    <td align="center">0</td>
    <td align="center">(1.5, 0.8)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(1.0, -0.8)</td>
    <td align="center">0</td>
    <td align="center">(1.5, 1.05)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(1.5, -0.8)</td>
    <td align="center">0</td>
    <td align="center">(1.25, 0.8)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(2.0, 0)</td>
    <td align="center">0</td>
    <td align="center">(1.25, 1.05)</td>
    <td align="center">-π/2</td>
  </tr>
  <tr>
    <td align="center"><b>Soccer Ball</b></td>
    <td align="center" colspan="4">(2.95, 0)</td>
  <tr>
</table>

**In case when Team B is the ball owner, the positions and orientations will be rotated by π with two team’s roles swapped.**

***
[Next Page - Section 2 - Rules (8/9)](WCG-AI-Masters-Rules-P8)