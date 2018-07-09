###### https://dev.bukkit.org/projects/playerpoints

## Summary
  * [Events](#events)
  * [Expressions](#expressions)
 
## Events
 
### On PlayerPoints - Points Change
Called when the points of a player changes.
 
```java
on player points change:
	broadcast "%event-player%'s points have changed by %event-number%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Player][ ]Point[s] [bal[ance]] chang(e|ing)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
event-offlineplayer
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
 
---
 
### On PlayerPoints - Points Reset
Called when the points of a player resets.
 
```java
on player points reset:
	broadcast "%event-player%'s points have been reset!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Player][ ]Point[s] [bal[ance]] reset[ting]
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
event-offlineplayer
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

## Expressions
 
### PlayerPoints - Balance
Returns the PlayerPoints balance of a player.
 
```java
send "%the player points balance of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Player][ ]Point[s] [bal[ance]] of %offlineplayer%
%offlineplayer%'s [Player][ ]Point[s] [bal[ance]]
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
  <td>add, set, remove and reset</td>
</table>