###### https://dev.bukkit.org/projects/slimefun

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On Slimefun - Research Unlock
Called when a player unlocks a Slimefun research.
 
```java
on research unlock:
	send "You unlocked research!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Slimefun] research unlock
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-number
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>true</td>
</table>

## Conditions
 
### Slimefun - Has Unlocked Research
Checks if a player has a research unlocked.
 
```java
if the player has unlocked the research with id 2048:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% has [unlocked] [the] [Slimefun] research [with id] %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Slimefun - Add Research
Adds Slimefun research to an item.
 
```java
add the slimefun research with id 2048 to the slimefun item named  "COOL_DIRT"
```
<details><summary>Syntaxes</summary><p>
 
```java
add [the] [Slimefun] research [with id] %integer% to [the] [Slimefun] [item] [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Category
Creates Slimefun category (it will not show up in the guide unless you create at least 1 item for it)
 
```java
create slimefun category named "Cool Stuff" with menu item dirt named "Cool Stuff" with priority 0
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Item
Creates Slimefun item - Categories: https://pastebin.com/HF63gBBj | Recipe Types: https://pastebin.com/G5thupbG
 
```java
set {_recipe::*} to dirt, dirt, dirt, dirt, dirt, dirt, dirt, dirt, and dirt
create slimefun item dirt named "Cool Dirt" with lore "Not your ordinary dirt!" with id "COOL_DIRT" in category "RESOURCES" with recipe {_recipe::*} with recipe type "ENHANCED_CRAFTING_TABLE"
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] item %itemstack% with id %string% in category %string% with recipe %itemstacks% with recipe type %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Locked Category
Creates Slimefun locked category (it will not show up in the guide unless you create at least 1 item for it)
 
```java
create locked slimefun category named "Locked Cool Stuff" with menu item dirt named "Locked Cool Stuff" with priority 0 with required categories "RESOURCES"
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] locked [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer% with required categor(y|ies) %strings%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Research
Creates Slimefun research.
 
```java
create new slimefun research with id 2048 with name "Cool Dirt Research" with level 25
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] research with id %integer% (named|with name) %string% with (cost|level) %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Lock Research
Locks Slimefun research.
 
```java
lock the slimefun research with id 2048 for player
```
<details><summary>Syntaxes</summary><p>
 
```java
lock [the] [Slimefun] research [with id] %integer% for %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Unlock Research
Unlocks Slimefun research.
 
```java
unlock the slimefun research with id 2048 for player
```
<details><summary>Syntaxes</summary><p>
 
```java
unlock [the] [Slimefun] research [with id] %integer% for %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### Slimefun - All Researches
Returns the ids of all Slimefun researches
 
```java
send "%all slimefun researches%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] ids of] [all [of]] [the] [Slimefun] researches
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Number</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Slimefun - Item Names
Returns the names of all Slimefun items
 
```java
send "%the names of all Slimefun items%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [names of] [all] [the] Slimefun items
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Slimefun - Research Cost
Returns the cost of a Slimefun research
 
```java
send "%cost of the slimefun research with id 2048%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (cost|level) of [the] [Slimefun] research [with id] %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Number</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Slimefun - Research Name
Returns the name of a Slimefun research
 
```java
send "%name of the slimefun research with id 2048%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] name of [the] [Slimefun] research [with id] %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Text</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Slimefun - Slimefun Item
Returns a Slimefun item.
 
```java
give slimefun item "CHEESE" to player
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] Slimefun item [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Item / Material</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>