##### https://www.spigotmc.org/resources/advancedsurvivalgames-teams-solo-games.5715/

## Summary
  * [Conditions](#conditions)
  * [Expressions](#expressions)
 
## Conditions
 
### AdvancedSurvivalGames - Has Teammate
Checks if a player has a teammate.
 
```java
if the player has a survival games team:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% has [a[n]] [advanced] (survival games|sg) team[mate]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### AdvancedSurvivalGames - Is Spectating
Checks if a player is spectating a game.
 
```java
if the player spectating a survival games game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is spectating [a[n]] [advanced] (survival games|sg) [game]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### AdvancedSurvivalGames - Alive Players
Returns list of the alive players.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) alive players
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
 
### AdvancedSurvivalGames - Attacker
Returns the attacker on SG Player Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) (attacker|killer)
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
 
### AdvancedSurvivalGames - Bounty
Returns the bounty of a player.
 
```java
send "Your bounty: %survival games bounty of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) bounty of %offlineplayer%
%offlineplayer%'s [advanced] (survival games|sg) bounty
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
 
### AdvancedSurvivalGames - Current Arena
Returns the current playing arena name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) current arena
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
 
### AdvancedSurvivalGames - Current Stage
Returns the current stage name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) [current] stage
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
 
### AdvancedSurvivalGames - Current World
Returns the current playing arena world name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) current world
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>World</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### AdvancedSurvivalGames - Spectators
Returns list of all game spectators.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) spectators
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
 
### AdvancedSurvivalGames - Teammate
Returns the teammate of a player.
 
```java
send "Your teammate is %survival games teammate of player%"!
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) teammate of %offlineplayer%
%offlineplayer%'s [advanced] (survival games|sg) teammate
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
  <td>set</td>
</table>
 
---
 
### AdvancedSurvivalGames - Top Players
Returns names of the top players.
 
```java
loop survival games top players:
add 1 to {_number}
send "%{_number}% - %loop-value%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) top players
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Offlineplayer</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### AdvancedSurvivalGames - Victim
Returns the victim on SG Player Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [advanced] (survival games|sg) victim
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