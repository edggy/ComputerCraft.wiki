# Basic Turtles

<table class="sortable">
<col width="265">
<col width="0%">
<col width="0%">
<tr>	<th>Name</th>	<th>Return</th>	<th>Description</th></tr>	</tr>
<tr>	<td>move([<a title = direction href="direction">dir</a>])</td>	<td><a title = vector href="vector">location</a></td>	<td>Try to move the turtle in the given direction</td></tr>	</tr>
<tr>	<td>turn(<a title = integer href="integer">amount</a>)</td>	<td><a title = direction href="direction">dir</a></td>	<td>Turn the turtle left the given amount of times.  e.g. 3 would turn right</td></tr>	</tr>
<tr>	<td>attack([<a title = direction href="direction">dir</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Attacks in the given direction.</td></tr>	</tr>
<tr>	<td>compare([<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Detects if the block in the given direction is the same as the one in the currently selected slot.</td></tr>	</tr>
<tr>	<td>compare(<a title =" integer or item"  href="item">slot1</a>, [<a title =" integer or item"  href="item">slot2</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Compare the current selected slot and the given slot or two given slots to see if the items are the same.</td></tr>	</tr>
<tr>	<td>detect([<a title = direction href="direction">dir</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Detects if there is a block in the given direction.  Does not detect mobs.</td></tr>	</tr>
<tr>	<td>dig([<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Breaks the block in the given direction.  Places the block in the given slot.  With hoe: tills the dirt instead.</td></tr>	</tr>
<tr>	<td>till([<a title = direction href="direction">dir</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Tills the dirt in the given direction.  Only works if hoe is equipped.</td></tr>	</tr>
<tr>	<td>drop([<a title = integer href="integer">amount</a>],[<a title = direction href="direction">dir</a>],[<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Drops the given amount of items in the selected slot to the given direction.</td></tr>	</tr>
<tr>	<td>equip(<a title = side href="side">side</a>, [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Attempts to equip an item in the given slot to the given side, returns false if already equipped.</td></tr>	</tr>
<tr>	<td>unequip(<a title = side href="side">side</a>, [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Attempts to unequip an item to the given slot from the given side, returns false if not equipped.</td></tr>	</tr>
<tr>	<td>inspect()</td>	<td><a title = integer href="integer">slotID</a></td>	<td>Indicates the currently selected inventory slot</td></tr>	</tr>
<tr>	<td>inspect([<a title = direction href="direction">dir</a>])</td>	<td><a title = item href="item">item</a></td>	<td>Get details of a block in the given direction.</td></tr>	</tr>
<tr>	<td>inspect([<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = item href="item">item</a></td>	<td>Get details of an item in a particular slot</td></tr>	</tr>
<tr>	<td>place([<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>], [<a title = string href="string">signText</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Places a block of the selected slot in the given direction. Engrave signText on signs if provided. Collects water or lava if the given slot is an empty bucket.</td></tr>	</tr>
<tr>	<td>suck([<a title = integer href="integer">amount</a>], [<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Picks up an item stack of any number, from the ground or an inventory in the given direction, then places it in the given slot.</td></tr>	</tr>
<tr>	<td>craft([<a title = integer href="integer">amount</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Craft items using ingredients anywhere in the turtle's inventory and place results in the given slot.</td></tr>	</tr>
<tr>	<td>fuel()</td>	<td><a title = fuel href="fuel">fuel</a></td>	<td>Get a table with the current fuel amount, the fuel limit and the refuel function</td></tr>	</tr>
<tr>	<td>fuel().level</td>	<td><a title = integer href="integer">fuel</a></td>	<td>Returns the current fuel level of the turtle, this is the number of blocks the turtle can move.</td></tr>	</tr>
<tr>	<td>fuel().limit</td>	<td><a title = integer href="integer">maxFuel</a></td>	<td>Returns the maximum amount of fuel a turtle can store - by default, 20,000 for regular turtles, 100,000 for advanced.</td></tr>	</tr>
<tr>	<td>fuel().burn([<a title = integer href="integer">amount</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = integer href="integer">fuel</a></td>	<td>If the current selected slot contains a fuel item, it will consume it to give the turtle the ability to move.</td></tr>	</tr>
<tr>	<td>swap(<a title =" integer or item"  href="item">slot1</a>, [<a title =" integer or item"  href="item">slot2</a>], [<a title = boolean href="boolean">drop</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Swaps items from one slot to another.  If drop is true then the turtle will drop an item to swap it.</td></tr>	</tr>
<tr>	<td>transferTo(<a title =" integer or item"  href="item">slot1</a>, [<a title = integer href="integer">amount</a>], [<a title =" integer or item"  href="item">slot2</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Transfers quantity items from one slot to another.</td></tr>	</tr>
<tr>	<td>sort([<a title = function href="function">smaller</a>], [<a title = direction href="direction">dir</a>], [<a title = boolean href="boolean">drop</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>Sorts the items in given direction based on the given function.  If drop is true then the turtle will drop an item to swap it.</td></tr>	</tr>
<tr>	<td>fill([<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>If the slot has a bucket and there is an Ender IO Fluid Tank in the given direction, then fill the bucket if it is empty or visa versa.</td>	</tr>
<tr>	<td>dump([<a title = direction href="direction">dir</a>], [<a title =" integer or item"  href="item">slot</a>])</td>	<td><a title = boolean href="boolean">success</a></td>	<td>If the slot has a full bucket, dump it either on the ground or in an Ender IO Fluid Tank in the given direction</td>	</tr>
</table>

## Defaults
| Name | Value |
|--: |:-- |
|Direction | Forward |
|Slot | Currently selected slot |
|Amount| As many as possible |
|Drop | False |
