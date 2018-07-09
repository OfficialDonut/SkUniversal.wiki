##### https://www.spigotmc.org/resources/skywars-33-off.6525/

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Expressions](#expressions)
 
## Events
 
### On SkyWars (CookLoco) - Player Death
Called when a player dies while playing skywars.

**Event Expressions:**
`[the] skywars (attacker|killer)`
`[the] skywars victim`
 
```java
on skywars death:
	broadcast "%the skywars killer% killed %the skywars victim%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [player] death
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
 
### On SkyWars (CookLoco) - Player Join
Called when a player joins an arena.
 
```java
on skywars arena join:
	broadcast "%player% joined arena %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [arena] join
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-string
event-player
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
 
### On SkyWars (CookLoco) - Player Leave
Called when a player leaves an arena.
 
```java
on skywars arena leave:
	broadcast "%player% left arena %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [arena] leave
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-string
event-player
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
 
### SkyWars (CookLoco) - Has Kit
Checks if a player has a kit.
 
```java
if player has a skywars kit:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% [currently] has [a] SkyWars kit
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (CookLoco) - Is Player in Arena
Checks if a player is in an arena.
 
```java
if player is in a skywars arena:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] in [a] SkyWars arena
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (CookLoco) - Is Spectating
Checks if a player is spectating.
 
```java
if player is spectating a skywars game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] spectating [a] SkyWars [game]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### SkyWars (CookLoco) - All arenas
Returns the names of all skywars arenas.
 
```java
set {arenas::*} to all skywars arenas
```
<details><summary>Syntaxes</summary><p>
 
```java
[all of] [the] SkyWars arenas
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
 
### SkyWars (CookLoco) - Arena State
Returns the state of a skywars arena.
 
```java
set {state} to the state of the skywars arena named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] [game] state of [the] SkyWars arena [(named|with name)] %string%
[the] SkyWars arena [(named|with name)] %string%'s [current] [game] state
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
 
### SkyWars (CookLoco) - Arena of Player
Returns the skywars arena of a player.
 
```java
set {arena::%player%} to the skywars arena of player
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] SkyWars arena of %player%
%player%'s [current] SkyWars arena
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
 
### SkyWars (CookLoco) - Attacker
Returns the attacker on SkyWars Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] SkyWars (attacker|killer)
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
 
### SkyWars (CookLoco) - Player Coins
Returns the amount of skywars coins of a player.
 
```java
send "%the skywars coins of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] SkyWars coins of %player%
%player%'s [(amount|number) of] SkyWars coins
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
  <td>add, set and remove</td>
</table>
 
---
 
### SkyWars (CookLoco) - Player Deaths
Returns the amount of skywars deaths of a player.
 
```java
send "%the skywars deaths of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] SkyWars deaths of %player%
%player%'s [(amount|number) of] SkyWars deaths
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
  <td>add, set and remove</td>
</table>
 
---
 
### SkyWars (CookLoco) - Player Kills
Returns the amount of skywars kills of a player.
 
```java
send "%the skywars kills of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] SkyWars kills of %player%
%player%'s [(amount|number) of] SkyWars kills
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
  <td>add, set and remove</td>
</table>
 
---
 
### SkyWars (CookLoco) - Player Kit
Returns the skywars kit of a player.
 
```java
send "%the skywars kit of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] SkyWars kit of %player%
%player%'s [current] SkyWars kit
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
 
### SkyWars (CookLoco) - Player Wins
Returns the amount of skywars wins of a player.
 
```java
send "%the skywars wins of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] SkyWars wins of %player%
%player%'s [(amount|number) of] SkyWars wins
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
  <td>add, set and remove</td>
</table>
 
---
 
### SkyWars (CookLoco) - Players in Arena
Returns the alive players in a skywars arena.
 
```java
set {players::*} to the alive players in the skywars arena named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
[all of] [the] [alive] players in [the] SkyWars arena [(named|with name)] %string%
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
 
### SkyWars (CookLoco) - Victim
Returns the victim on SkyWars Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] SkyWars victim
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