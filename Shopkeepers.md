###### https://dev.bukkit.org/projects/shopkeepers

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On Shopkeepers - Create
Called when a shopkeeper is created.
 
```java
on shopkeeper creation:
	send "%player% created a shopkeeper at %event-location%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper creat(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-location
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Shopkeepers - Delete
Called when a shopkeeper is deleted.
 
```java
on shopkeeper deletion:
	send "%player% deleted the shopkeeper at %event-location%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper (delet(e|ion)|remov(e|al))
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-string
event-location
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>
 
---
 
### On Shopkeepers - Trade Complete
Called when a shopkeeper trade is completed.
 
```java
on shopkeeper trade completion:
	send "%player% traded the shopkeeper named %event-string% for %event-item%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper trad(e|ing) complet(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-itemstack
event-player
event-string
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="It means if you can cancel this event from happening or not."><a href ="http://bensku.github.io/Skript/effects.html#EffCancelEvent">Cancellable</a></div></th>
  <td>false</td>
</table>

## Conditions
 
### Shopkeepers - Does Shopkeeper Exist
Checks if a shopkeeper with a certain name exists.
 
```java
if a shopkeeper named "cool" exists:
```
<details><summary>Syntaxes</summary><p>
 
```java
[a] [shop]keeper [(named|with name)] %string% exists
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Shopkeepers - Is Shopkeeper
Checks if an entity is a shopkeeper.
 
```java
if event-entity is a shopkeeper:
```
<details><summary>Syntaxes</summary><p>
 
```java
%entity% is [a] [shop]keeper
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Shopkeepers - Delete Shopkeeper
Delete a shopkeeper.
 
```java
delete the shopkeeper named {shopkeepers::%player%}
```
<details><summary>Syntaxes</summary><p>
 
```java
(delete|remove) [the] [shop]keeper [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### Shopkeepers - All Shopkeepers
Returns the names of all shopkeepers.
 
```java
send "%the names of all shopkeepers"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the ]names of] [all] [the] [existing] [shop]keepers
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
 
### Shopkeepers - Shopkeeper Amount
Returns the amount of shopkeepers a player has.
 
```java
send "%the amount of shopkeepers of player"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (amount|number) of [shop]keepers of %player%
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
 
### Shopkeepers - Shopkeeper Location
Returns the location of a shopkeeper
 
```java
send "%the location of the shopkeeper named {shopkeepers::%player%}"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] loc[ation] of [the] [shop]keeper [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Location</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set</td>
</table>
 
---
 
### Shopkeepers - Shopkeeper Name of Entity
Returns the shopkeeper name of an entity.
 
```java
send "%the shopkeeper name of event-entity"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [shop]keeper name of [the] %entity%
%entity%'s [shop]keeper name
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
  <td>set</td>
</table>