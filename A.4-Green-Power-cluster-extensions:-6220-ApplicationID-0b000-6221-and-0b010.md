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

</table>