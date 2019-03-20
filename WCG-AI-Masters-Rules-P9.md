[Previous Page - Section 2 - Rules (8/9)](WCG-AI-Masters-Rules-P8)
***

## Section 2 - RULES
### 11) Ball Relocation

A ball relocation can happen after [a deadlock in other regions](WCG-AI-Masters-Rules-P3#4-deadlock). In the ball relocation, there are four designated relocation positions. **The ball will be relocated to the relocation position closest to the current ball position. The robots are not relocated in the ball relocation.** After the ball relocation, the game resumes and all robots can move immediately.

<table>
  <tr>
    <td align="center" colspan="4"><b>Ball Relocation Positions</b></td>
  </tr>
  <tr>
    <td align="center"><b>Position A</b></td>
    <td align="center"><b>Position B</b></td>
    <td align="center"><b>Position C</b></td>
    <td align="center"><b>Position D</b></td>
  </tr>
  <tr>
    <td align="center">(-1.5, 1.0)</td>
    <td align="center">(-1.5, -1.0)</td>
    <td align="center">(1.5, 1.0)</td>
    <td align="center">(1.5, -1.0)</td>
  </tr>
</table>

### 12) Robot Send Out

Sometimes, a robot can fall down and cannot stand up by itself. If a robot falls down and cannot recover from the fall for **3 seconds**, the robot will be moved out of the soccer field (to [the ball out area](WCG-AI-Masters-Rules-P1)) and stay inactive there for **5 seconds**. Also, in very rare cases the robot can accidently leave the soccer field. The robot leaving the soccer field is immediately moved to the ball out area and stay inactive there for 5 seconds.

**After 5 seconds have passed, the robot will be moved back to the soccer field to the designated position and orientation.** In case another robot or the ball is blocking the return position, the robot will stay out of the field until the position becomes available.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/default.png" width="800"></img><br><b>Robot Return Positions and Orientations</b></p>

<table>
  <tr>
    <td align="center" colspan="5"><b>Robot Return Coordinates</b></td>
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
    <td align="center">0</td>
    <td align="center">(2.25, -1.0)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>D2</b></td>
    <td align="center">(-2.25, -1.0)</td>
    <td align="center">0</td>
    <td align="center">(2.25, 1.0)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F1</b></td>
    <td align="center">(-0.65, 0.3)</td>
    <td align="center">0</td>
    <td align="center">(0.65, -0.3)</td>
    <td align="center">π</td>
  </tr>
  <tr>
    <td align="center"><b>F2</b></td>
    <td align="center">(-0.65, -0.3)</td>
    <td align="center">0</td>
    <td align="center">(0.65, 0.3)</td>
    <td align="center">π</td>
  </tr>
</table>

***
[Next Page - Section 3 - Development Guide](WCG-AI-Masters-Development-Guide)