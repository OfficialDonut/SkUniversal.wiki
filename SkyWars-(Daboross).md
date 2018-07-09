##### https://dev.bukkit.org/projects/skywars

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On SkyWars (Daboross) - Game End
Called when a game ends.

**Event Expressions:**
`[the] (last|alive|remaining) players [in [the] [SkyWars] game]`
 
```java
on skywars game end:
	broadcast "Arena %event-string% has ended!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars game (end|stop)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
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
 
---
 
### On SkyWars (Daboross) - Game Start
Called when a game starts.

**Event Expressions:**
`[the] start[ing] players [in [the] [SkyWars] game]`
 
```java
on skywars game start:
	broadcast "Arena %event-string% is starting!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars game (start|begin)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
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
 
### On SkyWars (Daboross) - Leave Queue
Called when a player leaves a game queue.
 
```java
on skywars leave queue:
	broadcast "%player% left the queue!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [game] leave queue
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
none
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
 
### SkyWars (Daboross) - Is Player in Queue
Checks if a player is in the game queue.
 
```java
if player is in the skywars game queue:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is in [a] SkyWars [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Is Queue Full
Checks if the game queue is full.
 
```java
if the skywars game queue is full:
```
<details><summary>Syntaxes</summary><p>
 
```java
SkyWars [game] queue is full
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### SkyWars (Daboross) - Add Player to Queue
Adds a player to the game queue.
 
```java
add player to the skywars game queue
```
<details><summary>Syntaxes</summary><p>
 
```java
add %player% to [the] SkyWars [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Remove Player from Queue
Removes a player from the game queue.
 
```java
remove player from the skywars game queue
```
<details><summary>Syntaxes</summary><p>
 
```java
remove %player% from [the] SkyWars [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### SkyWars (Daboross) - Next Arena
Returns the name of the next arena.
 
```java
send "%next skywars arena%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] next SkyWars [game] arena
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
 
### SkyWars (Daboross) - Players in Queue
Returns the players in the game queue.
 
```java
send "%the players in the skywars game queue%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] players in [the] SkyWars [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Player</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, remove and remove all</td>
</table>
 
---
 
### SkyWars (Daboross) - Remaining Players
Returns the remaining players on SkyWars Game End event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] (last|alive|remaining) players [in [the] [SkyWars] game]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Player</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, remove and remove all</td>
</table>
 
---
 
### SkyWars (Daboross) - Starting Players
Returns the stating players on SkyWars Game Start event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] start[ing] players [in [the] [SkyWars] game]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Player</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, remove and remove all</td>
</table>