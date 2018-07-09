##### https://dev.bukkit.org/projects/bedwars

## Summary
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Conditions
 
### Bedwars - Game Exists
Checks if a Bedwars game with given name exists.
 
```java
if bedwars game text-argument exists:
```
<details><summary>Syntaxes</summary><p>
 
```java
[a] Bedwars game [(named|with name)] %string% exists
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Game Running
Checks if a Bedwars game is running.
 
```java
if bedwars game text-argument running:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] Bedwars game [(named|with name)] %string% is (running|active)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Game Startable
Checks if a game is able to start.
 
```java
if bedwars game "Game1" is startable:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] Bedwars game [(named|with name)] %string% is (startable|able to start)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Playing
Checks if a player is in a Bedwars game.
 
```java
if {_player} is playing in a Bedwars game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [playing] in [a] Bedwars game
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Spectating
Checks if a player is spectating a Bedwars game.
 
```java
if loop-player is spectating a Bedwars game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is spectating [a] Bedwars game
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Bedwars - Join Game
Forces a player to join a Bedwars game.
 
```java
make player join bedwars game text-argument
```
<details><summary>Syntaxes</summary><p>
 
```java
(make|force) %player% [to] join [the] Bedwars game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Leave Game
Forces a player to leave a Bedwars game.
 
```java
force player to leave bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
(make|force) %player% [to] leave [the] Bedwars game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Start Game
Starts a Bedwars game.
 
```java
start bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
start [the] Bedwars game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Stop Game
Stops a Bedwars game.
 
```java
stop bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
(end|stop) [the] Bedwars game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### Bedwars - Existing Games
Returns a list of all Bedwars games.
 
```java
loop all existing bedwars games:
	stop bedwars game loop-value
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] names of] [all] [the] [existing] Bedwars games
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
 
### Bedwars - Game of Player
Returns the current game of a player.
 
```java
send "Your current game is %player's bedwars game%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] name of] [the] Bedwars game of %player%
[[the] name of] %player%'s Bedwars game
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
 
### Bedwars - Players in Game
Returns a list of all players in a Bedwars game.
 
```java
loop players in bedwars game {_game}:
	force loop-player to leave bedwars game {_game}
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] players in [the] Bedwars game [(named|with name)] %string%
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