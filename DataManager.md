The purpose of this class is to handle the data saving.
## Values stored.
The follow fields are stored here: (The following fields must be set and retrieved using the provided getters and setters.)
<body>
<table>
<tr>
<th>Field</th>
<th>Data Type</th>
<th>Description</th>
</tr>
<tr>
<td>coinsCollected</td>
<td>int</td>
<td>The total coins collected. This value is only added to after the completion to every level.</td>
</tr>
<tr>
<td>health</td>
<td>int</td>
<td>The health of the player. The max value is 6 and min is 0. (Although the game usually resets the health when it hits zero.)</td>
</tr>
<tr>
<td>baas</td>
<td>List(string)</td>
<td>A list of the collected baas so far.</td>
</tr>
<tr>
<td>lvls</td>
<td>List(SerLevel)</td>
<td>Levels that have save data saved.</td>
</tr>
</table>
</body>

## Important Methods
Important methods (That are not getters and setters).
<body>
<table>
<tr>
<th>Method</th>
<th>Return Type</th>
<th>Description</th>
</tr>
<tr>
<td>LoadDataManager(SerPlayer)</td>
<td>void</td>
<td>Load data from the save file into the data manager class. This is considered LAPI and should not be called.</td>
</tr>
<tr>
<td>containsLevelWithId(int id)</td>
<td>bool</td>
<td>If a level with the specified id has save data.</td>
</tr>
<tr>
<td>replaceLevelWithId(SerLevel replacement, int id)</td>
<td>void</td>
<td>Replace the save data of a completed level with a new version of it.</td>
</tr>
<tr>
<td>Setup()</td>
<td>void</td>
<td>Setup the DataManager with default value. This is considered LAPI and should not be called.</td>
</tr>
<tr>
<td>discard()</td>
<td>void</td>
<td>Discard the current data and reload the values from the save file.</td>
</tr>
</table>
</body>