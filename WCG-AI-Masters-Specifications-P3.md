[Previous Page - Section 1 - Specifications (2/3)](WCG-AI-Masters-Specifications-P2)
***

## Section 1 - SPECIFICATIONS
### 3. Soccer Ball
**3-1. Soccer Ball Dimensions**
<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-Manual/blob/master/images/ball_dimensions.png" width="300"></img></p>

The soccer ball is a simple sphere with diameter of 10.0 cm and mass of 18.4 g.

### 4. Contact Properties

In WCG AI Masters, the contacts between objects in the simulation are dealt with contact properties that are defined between two materials contacting. In the simulation, there are seven types of materials.

1. Floor
2. Wall - includes the goalposts(the goalposts are covered by virtual walls)
3. Goalkeeper Body
4. Defender Body
5. Forward Body
6. Wheel
7. Ball

Based on which material is in contact with another material, the coefficient of friction (COF) and the coefficient of restitution (COR) are defined differently.

<table>
  <tr>
    <td><b>COF / COR</b></td>
    <td><b>Body (any role)</b></td>
    <td><b>Wheel</b></td>
    <td><b>Ball</b></td>
  </tr>
  <tr>
    <td><b>Floor</b></td>
    <td>0 / 0</td>
    <td>3 / 0</td>
    <td>0.1 / 0</td>
  </tr>
 <tr>
    <td><b>Wall</b></td>
    <td>1 / 0</td>
    <td>1 / 0</td>
    <td>1 / 0.75</td>
  </tr>
 <tr>
    <td><b>GK-body</b></td>
    <td rowspan="3">1 / 0.25</td>
    <td rowspan="3">1 / 0</td>
    <td>1 / 0.5</td>
  </tr>
  <tr>
    <td><b>D-body</b></td>
    <td>1 / 0.8</td>
  </tr>
  <tr>
    <td><b>F-body</b></td>
    <td>1 / 0.8</td>
  </tr>
 <tr>
    <td><b>Wheel</b></td>
    <td>1 / 0</td>
    <td>1 / 0</td>
    <td>1 / 0</td>
  </tr>
</table>

***
[Next Page - Section 2 - Rules (1/9)](WCG-AI-Masters-Rules-P1)