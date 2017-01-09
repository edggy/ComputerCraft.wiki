#Direction

Represents a relative or absolute direction

## Functions

<table class="sortable" width="100%">
<col width="250*">
<col width="1%">
<col width="*%">
<tr>	<th>	Name	</th>	<th>	Return	</th>	<th>	Description	</th>	</tr>
<tr>	<td>	direction(<a title = string href="string">str</a>)	</td>	<td>	<a title = direction href="direction">Direction</a>	</td>	<td>	Accepts the case-insensitive strings    	</td>	</tr>
<tr>	<td>	direction(<a title = vector href="vector">vec</a>, [<a title = boolean href="boolean">absolute</a>])	</td>	<td>	<a title = direction href="direction">Direction</a>	</td>	<td>	Accepts vectors    	</td>	</tr>
<tr>	<td>	direction.opposite(<a title = direction href="direction">self</a>)	</td>	<td>	<a title = direction href="direction">Direction</a>	</td>	<td>	Returns the opposite direction.	</td>	</tr>
<tr>	<td>	direction.absolute(<a title = direction href="direction">self</a>)	</td>	<td>	<a title = direction href="direction">Direction</a>	</td>	<td>	Returns the absolute direction.	</td>	</tr>
<tr>	<td>	direction.relative(<a title = direction href="direction">self</a>)	</td>	<td>	<a title = direction href="direction">Direction</a>	</td>	<td>	Returns the relative direction.	</td>	</tr>
<tr>	<td>	direction.vector(<a title = direction href="direction">self</a>, [<a title = boolean href="boolean">absolute</a>])	</td>	<td>	<a title = vector href="vector">Vector</a>	</td>	<td>	Returns a vector representing the direction.	</td>	</tr>
</table>

## Values
The table below assumes the turtle is facing east

|	Input	|	Relative	|	Absolute	|	Opposite	|	Vector	|
|---		|---		|---		|---		|---		|
|	`Forward`	|	`Forward`	|	`East`	|	`Back`	|	(1,0,0)	|
|	`Back`	|	`Back`	|	`West`	|	`Forward`	|	(-1,0,0)	|
|	`Right`	|	`Right`	|	`South`	|	`Left`	|	(0,0,1)	|
|	`Left`	|	`Left`	|	`North`	|	`Right`	|	(0,0,-1)	|
|	`Top`	|	`Top`	|	`Up`	|	`Bottom`	|	(0,1,0)	|
|	`Bottom`	|	`Bottom`	|	`Down`	|	`Top`	|	(0,-1,0)	|
|	`East`	|	`Forward`	|	`East`	|	`West`	|	(1,0,0)	|
|	`West`	|	`Back`	|	`West`	|	`East`	|	(-1,0,0)	|
|	`South`	|	`Right`	|	`South`	|	`North`	|	(0,0,1)	|
|	`North`	|	`Left`	|	`North`	|	`South`	|	(0,0,-1)	|
|	`Up`	|	`Top`	|	`Up`	|	`Down`	|	(0,1,0)	|
|	`Down`	|	`Bottom`	|	`Down`	|	`Up`	|	(0,-1,0)	|
|	`Here`	|	`Here`	|	`Here`	|	`Here`	|	(0,0,0)	|
|	`There`	|	`Forward`	|	`East`	|	`Back`	|	(1,0,0)	|