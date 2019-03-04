[Previous Page - Section 1 - Specifications](AI-Soccer-Specifications-P1)
***
## Section 1 - SPECIFICATIONS
### 2. Soccer Robot
**2-1. Soccer Robot Roles**

In AI Soccer, there are three roles: Goalkeeper (GK), Defender (D1 and D2), and Forward (F1 and F2). These labels will be used throughout this document to mention each robot.

<table>
  <tr>
    <td></td>
    <td><b>Goalkeeper (GK)</b></td>
    <td><b>Defender (D1, D2)</b></td>
    <td><b>Forward (F1, F2)</b></td>
  </tr>
  <tr>
    <td align="center"><b>Team A Role Marker</b></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red_GK.png" width="50"></img></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red_D1.png" width="50"> <img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red_D2.png" width="50"></img></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red_F1.png" width="50"> <img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/red_F2.png" width="50"></img></td>
  </tr>
  <tr>
    <td align="center"><b>Team B Role Marker</b></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue_GK.png" width="50"></img></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue_D1.png" width="50"> <img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue_D2.png" width="50"></img></td>
    <td align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue_F1.png" width="50"> <img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/markers/blue_F2.png" width="50"></img></td>
  </tr>
</table>


**2-2. Soccer Robot Dimensions**
<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/robot_dimensions.png" width="600"></img><br><b>Robot Dimensions</b></p>

Note that two small hemi-spherical supports (not wheels) are attached at the bottom of the body to prevent the robot from learning. The support’s mass is negligibly small.

**2-3. Soccer Robot Specifications**

<table>
  <tr>
    <td></td>
    <td><b>Goalkeeper (GK)</b></td>
    <td><b>Defender (D1, D2)</b></td>
    <td><b>Forward (F1, F2)</b></td>
  </tr>
  <tr>
    <td align="center"><b>Robot Length/Width</b></td>
    <td align="center" colspan="3">15 cm</td>
  </tr>
  <tr>
    <td align="center"><b>Robot Height</b></td>
    <td align="center" colspan="3">9 cm</td>
  </tr>
  <tr>
    <td align="center"><b>Wheel Radius</b></td>
    <td align="center" colspan="3">4 cm</td>
  </tr>
  <tr>
    <td align="center"><b>Axle Length</b></td>
    <td align="center" colspan="3">14 cm</td>
  </tr>
  <tr>
    <td align="center"><b>Robot Body Mass</b></td>
    <td align="center">2.5 kg</td>
    <td align="center">2.0 kg</td>
    <td align="center">1.5 kg</td>
  </tr>
  <tr>
    <td align="center"><b>Robot Body Center of Mass</b></td>
    <td align="center" colspan="3">1.5 cm above the ground</td>
  </tr>
  <tr>
    <td align="center"><b>Wheel Mass</b></td>
    <td align="center" colspan="3">0.15 kg per wheel</td>
  </tr>
  <tr>
    <td align="center"><b>Wheel Center of Mass</b></td>
    <td align="center" colspan="3">Center of the wheel</td>
  </tr>
  <tr>
    <td align="center"><b>Max Linear Velocity Available</b></td>
    <td align="center">1.8 m/s</td>
    <td align="center">2.1 m/s</td>
    <td align="center">2.55 m/s</td>
  </tr>
  <tr>
    <td align="center"><b>Max Torque Available</b></td>
    <td align="center">0.8 N*m</td>
    <td align="center">1.2 N*m</td>
    <td align="center">0.4 N*m</td>
  </tr>
</table>

The robot specifications are summarized in the table above. Although all five robots in a team share the same dimensions, some of their other properties such as mass, maximum available velocity, etc. differ by designated roles.

***
[Next Page - Section 1 - Specifications / Soccer Ball](AI-Soccer-Specifications-P3)