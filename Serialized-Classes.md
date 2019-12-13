Data in the game is stored via serialized data. These serialized classes allow you to save data to the save file. When data is loaded it is always put within the serialized classes. You can identify these classes by their `Ser` prefix. For example: `SerLevel`.

These classes are used in the DataManager. You can transform the non serialized version of each class into the serialized version by using the static methods provided the the Serializer class. All Ser Classes have a non serialized version except for the `SerPlayer` class. That class's values are represented in the `DataManager` class.

# Serializer Class
The static methods responsible for converting serializable classes into their normal classes are located in the Serializer class.   
  
__Location__: `scripts > Save System > Serializer.cs`
## Important Static Methods
<body>
<table>
<tr>
<th>Method</th>
<th>Return Type</th>
<th>Description</th>
</tr>
<tr>
<td>LevelToSerLevel(Level lvl)</td>
<td>SerLevel</td>
<td>Convert a level to SerLevel</td>
</tr>
<tr>
<td>CoinsToSerCoins(List(Coin) coins)</td>
<td>List(SerCoin)</td>
<td><b>DEPRECATED</b> Covert a list of coins to a list of SerCoins</td>
</tr>
<tr>
<td>CheckPointToSerCheckPoints(List(CheckPoint) cp)</td>
<td>List(SerCheckPoint)</td>
<td><b>DEPRECATED:<br> See Serializer.CheckPointToSerCheckPoint()<br></b> Covert a list of CheckPoints to a list of SerCheckPoints</td>
</tr>
<tr>
<td>CheckPointToSerCheckPoint(CheckPoint checkPoint)</td>
<td>SerCheckPoint</td>
<td>Convert a CheckPoint to SerCheckPoint</td>
</tr>
<tr>
<td>CoinToSerCoin(Coin c)</td>
<td>SerCoin</td>
<td>Convert a Coin to SerCoin.</td>
</tr>
<tr>
<td>LoadLevel(SerLevel sl, Level lvl)</td>
<td>void</td>
<td>Load a level class from a SerLevel. This method is considered LAPI and should not be called.</td>
</tr>
</table>
</body>