[Previous Page - Section 2 - Rules / Penalty Kick](AI-Soccer-Rules-P7)
***

## Section 2 - RULES
### 11) Ball Relocation

A ball relocation can happen after a deadlock in other regions. In the ball relocation, there are four designated relocation positions. **The ball will be relocated to the relocation position closest to the current ball position. The robots are not relocated in the ball relocation.** After the ball relocation, the game resumes and all robots can move immediately.

### 12) Robot Send Out

Sometimes, a robot can fall down and cannot stand up by itself. If a robot falls down and cannot recover from the fall for **3 seconds**, the robot will be moved out of the soccer field (to the ball out area) and stay inactive there for **5 seconds**. Also, in very rare cases the robot can accidently leave the soccer field. The robot leaving the soccer field is immediately moved to the ball out area and stay inactive there for 5 seconds.

**After 5 seconds have passed, the robot will be moved back to the soccer field to the designated position and orientation.** In case another robot or the ball is blocking the return position, the robot will stay out of the field until the position becomes available.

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
[Next Page - Section 2 - Rules / Ball Relocation](AI-Soccer-Rules-P9)