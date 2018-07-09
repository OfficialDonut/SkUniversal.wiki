##### https://dev.bukkit.org/projects/combatlog

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Expressions](#expressions)
 
## Events
 
### On CombatLog - Combat Log
Called when a player combat logs.
 
```java
on tag:
	broadcast "%player% has combat logged!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [player] combat[ ]log
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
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
 
### On CombatLog - Tag
Called when a player enters combat.**Event Expressions:**
`[the] [CombatLog] tagged [player]`
`[the] [CombatLog] tagger`

 
```java
on tag:
	broadcast "%player% is now in combat!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [CombatLog] [player] tag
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
  <td>true</td>
</table>
 
---
 
### On CombatLog - Un-tag
Called when a player leaves combat.
 
```java
on tag:
	broadcast "%player% is no longer in combat!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [CombatLog] [player] un[-]tag
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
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
 
### CombatLog - Is Tagged
Checks if a player is combat tagged.
 
```java
if %player% is tagged:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] [CombatLog] tagged
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### CombatLog - Tagged Players
Returns the currently tagged players.
 
```java
send "%the CombatLog tagged players%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current[ly]] [CombatLog] tagged players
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
 
### ComnbatLog - Tagged Player
Returns the tagged player on Tag event.

 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [CombatLog] tagged [player]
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
 
### ComnbatLog - Tagger
Returns the tagger on Tag event.

 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [CombatLog] tagger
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