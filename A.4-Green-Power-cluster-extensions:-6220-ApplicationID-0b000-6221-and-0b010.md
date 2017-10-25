A dash (-) indicates that there is no default mapping to a ZigBee cluster; N/A indicates that there is no corresponding ZigBee functionality.  

<table>
<tr>
  <th colspan="2">GPD command</th>
  <th colspan="3">Mapping to ZigBee</th>
</tr>
<tr>
<th>CommandID</th>
  <th>Command Name</th>
  <th>Corresponding ClusterID</th>
  <th>CommandID</th>
  <th>Command Payload</th>
</tr>

<tr>
  <td>0x00</td>
  <td>Identify</td>
  <td>Identify</td>
  <td>Identify</td>
  <td>0x003c</td>
</tr>
<tr>
  <td>0x01 – 0x0F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0x10</td>
  <td>Recall Scene 0</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 0</td>
</tr>
<tr>
  <td>0x11</td>
  <td>Recall Scene 1</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 1</td>
</tr>
<tr>
  <td>0x12</td>
  <td>Recall Scene 2</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 2</td>
</tr>
<tr>
  <td>0x13</td>
  <td>Recall Scene 3</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 3</td>
</tr>
<tr>
  <td>0x14</td>
  <td>Recall Scene 4</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 4</td>
</tr>
<tr>
  <td>0x15</td>
  <td>Recall Scene 5</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 5</td>
</tr>
<tr>
  <td>0x16</td>
  <td>Recall Scene 6</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 6</td>
</tr>
<tr>
  <td>0x17</td>
  <td>Recall Scene 7</td>
  <td>Scenes</td>
  <td>Recall Scene</td>
  <td>GroupID, SceneID = 7</td>
</tr>




<tr>
  <td>0x18</td>
  <td>Store Scene 0</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 0</td>
</tr>
<tr>
  <td>0x19</td>
  <td>Store Scene 1</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 1</td>
</tr>
<tr>
  <td>0x1A</td>
  <td>Store Scene 2</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 2</td>
</tr>
<tr>
  <td>0x1B</td>
  <td>Store Scene 3</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 3</td>
</tr>
<tr>
  <td>0x1C</td>
  <td>Store Scene 4</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 4</td>
</tr>
<tr>
  <td>0x1D</td>
  <td>Store Scene 5</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 5</td>
</tr>
<tr>
<td>0x1E</td>
  <td>Store Scene 6</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 6</td>
</tr>
<tr>
  <td>0x1F</td>
  <td>Store Scene 7</td>
  <td>Scenes</td>
  <td>Store Scene</td>
  <td>GroupID, SceneID = 7</td>
</tr>


<tr>
  <td>0x20</td>
  <td>Off</td>
  <td>On/Off</td>
  <td>Off</td>
  <td>N/A</td>
</tr>
<tr>
  <td>0x21</td>
  <td>On</td>
  <td>On/Off</td>
  <td>On</td>
  <td>N/A</td>
</tr>
<tr>
  <td>0x22</td>
  <td>Toggle</td>
  <td>On/Off</td>
  <td>Toggle</td>
  <td>N/A</td>
</tr>

<tr>
  <td>0x23</td>
  <td>Release</td>
  <td colspan="3">-</td>
</tr>


<tr>
  <td>0x24 – 0x2F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0x30</td>
  <td>Move Up</td>
  <td>Level Control</td>
  <td>Move Up</td>
  <td></td>
</tr>
<tr>
  <td>0x31</td>
  <td>Move Down</td>
  <td>Level Control</td>
  <td>Move Down</td>
  <td></td>
</tr>
<tr>
  <td>0x32</td>
  <td>Step Up</td>
  <td>Level Control</td>
  <td>Step Up</td>
  <td></td>
</tr>
<tr>
  <td>0x33</td>
  <td>Step Down</td>
  <td>Level Control</td>
  <td>Step Down</td>
  <td></td>
</tr>
<tr>
  <td>0x34</td>
  <td>Level Control/Stop</td>
  <td>Level Control</td>
  <td>Stop</td>
  <td>N/A</td>
</tr>
<tr>
  <td>0x35</td>
  <td>Move Up (with On/Off)</td>
  <td>Level Control</td>
  <td>Move Up (with On/Off)</td>
  <td></td>
</tr>
<tr>
  <td>0x36</td>
  <td>Move Down (with On/Off)</td>
  <td>Level Control</td>
  <td>Move Down (with On/Off)</td>
  <td></td>
</tr>
<tr>
  <td>0x37</td>
  <td>Step Up (with On/Off)</td>
  <td>Level Control</td>
  <td>Step Up (with On/Off)</td>
  <td></td>
</tr>
<tr>
  <td>0x38</td>
  <td>Step Down (with On/Off)</td>
  <td>Level Control</td>
  <td>Step Down (with On/Off)</td>
  <td></td>
</tr>

<tr>
  <td>0x39 – 0x3F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0x40</td>
  <td>Move Hue Stop</td>
  <td>Color Control</td>
  <td>Move Hue</td>
  <td>Stop</td>
</tr>
<tr>
  <td>0x41</td>
  <td>Move Hue Up</td>
  <td>Color Control</td>
  <td>Move Hue Up</td>
  <td></td>
</tr>
<tr>
  <td>0x42</td>
  <td>Move Hue Down</td>
  <td>Color Control</td>
  <td>Move Hue Down</td>
  <td></td>
</tr>
<tr>
  <td>0x43</td>
  <td>Step Hue Up</td>
  <td>Color Control</td>
  <td>Step Hue Up</td>
  <td></td>
</tr>
<tr>
  <td>0x44</td>
  <td>Step Hue Down</td>
  <td>Color Control</td>
  <td>Step Hue Down</td>
  <td></td>
</tr>
<tr>
  <td>0x45</td>
  <td>Move Saturation Stop</td>
  <td>Color Control</td>
  <td>Move Saturation</td>
  <td>Stop</td>
</tr>
<tr>
  <td>0x46</td>
  <td>Move Saturation Up</td>
  <td>Color Control</td>
  <td>Move Saturation Up</td>
  <td></td>
</tr>
<tr>
  <td>0x47</td>
  <td>Move Saturation Down</td>
  <td>Color Control</td>
  <td>Move Saturation Down</td>
  <td></td>
</tr>
<tr>
  <td>0x48</td>
  <td>Step Saturation Up</td>
  <td>Color Control</td>
  <td>Step Saturation Up</td>
  <td></td>
</tr>
<tr>
  <td>0x49</td>
  <td>Step Saturation Down</td>
  <td>Color Control</td>
  <td>Step Saturation Down</td>
  <td></td>
</tr>
<tr>
  <td>0x4A</td>
  <td>Move Color</td>
  <td>Color Control</td>
  <td>Move Color</td>
  <td></td>
</tr>
<tr>
  <td>0x4B</td>
  <td>StepColor</td>
  <td>Color Control</td>
  <td>StepColor</td>
  <td></td>
</tr>

<tr>
  <td>0x4C – 0x4F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0x50</td>
  <td>Lock Door</td>
  <td>Door Lock</td>
  <td>Lock Door</td>
  <td>N/A</td>
</tr>
<tr>
  <td>0x51</td>
  <td>Unlock Door</td>
  <td>Door Lock</td>
  <td>Unlock Door</td>
  <td>N/A</td>
</tr>

<tr>
  <td>0x52 – 0x5F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0x60</td>
  <td>Press 1 of 1</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x61</td>
  <td>Release 1 of 1</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x62</td>
  <td>Press 1 of 2</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x63</td>
  <td>Release 1 of 2</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x64</td>
  <td>Press 2 of 2</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x65</td>
  <td>Release 2 of 2</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x66</td>
  <td>Short press 1 of 1</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x67</td>
  <td>Short press 1 of 2</td>
  <td colspan="3">N/A</td>
</tr>
<tr>
  <td>0x67</td>
  <td>Short press 2 of 2</td>
  <td colspan="3">N/A</td>
</tr>

<tr>
  <td>0x69 - 0x6F</td>
  <td colspan="4">Reserved</td>
</tr>
<tr>
  <td>0x70 - 0x9F</td>
  <td colspan="4">Reserved</td>
</tr>

<tr>
  <td>0xA0</td>
  <td>Attribute reporting</td>
  <td>Copied from the triggering GPD command</td>
  <td>ZCL Report attributes command</td>
  <td>Copied from the triggering GPD command</td>
</tr>
<tr>
  <td>0xA1</td>
  <td>Manufacturer-specific attribute reporting</td>
  <td>Copied from the triggering GPD command</td>
  <td>ZCL Report attributes command</td>
  <td>Copied from the triggering GPD command</td>
</tr>
<tr>
  <td>0xA2</td>
  <td>Multi-cluster reporting</td>
  <td>Copied from the triggering GPD command</td>
  <td>ZCL Report attributes command</td>
  <td>Copied from the triggering GPD command</td>
</tr>
<tr>
  <td>0xA3</td>
  <td>Manufacturer-specific multicluster reporting</td>
  <td>Copied from the triggering GPD command</td>
  <td>ZCL Report attributes command</td>
  <td>Copied from the triggering GPD command</td>
</tr>
</table>