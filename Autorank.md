##### https://www.spigotmc.org/resources/autorank.3239/

## Summary
  * [Events](#events)
  * [Expressions](#expressions)
 
## Events
 
### On Autorank - Requirement Completion
Called when a player completes a requirement.
 
```java
on requirement complete:
broadcast "%player% has completed %event-string% requirement!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Autorank] requirement complet(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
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
  <td>true</td>
</table>

## Expressions
 
### Autorank - All Requirements
Returns list of all requirements of player.
 
```java
send "All of your requirements: %requirements of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Autorank] (requirements|reqs) of %player%
%player%'s [Autorank] (requirements|reqs)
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
 
### Autorank - Completed Paths
Returns list of the completed paths of a player.
 
```java
send "You have completed these paths: %completed paths of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (completed|finished) [Autorank] paths of %player%
%player%'s (completed|finished) [Autorank] paths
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
 
### Autorank - Completed Requirements
Returns list of completed requirements of player.
 
```java
send "Requirements you have completed: %completed requirements of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] completed [Autorank] (requirements|reqs) of %player%
%player%'s completed [Autorank] (requirements|reqs)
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
 
### Autorank - Current Path
Returns the current path of a player.
 
```java
send "Your current path: %current path of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(current|active)] [Autorank] path of %player%
%player%'s [(current|active)] [Autorank] path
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
 
### Autorank - Eligible Paths
Returns list of the eligible paths of a player.
 
```java
send "Your eligible paths: %eligible paths of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] eligible [Autorank] paths of %player%
%player%'s eligible [Autorank] paths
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
 
### Autorank - Failed Requirements
Returns list of the failed requirements of a player.
 
```java
send "Your failed requirements: %failed requirements of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] failed [Autorank] (requirements|reqs) of %player%
%player%'s failed [Autorank] (requirements|reqs)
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
 
### Autorank - Global Play Time
Returns the global play time of a player in minutes.
 
```java
send "Your global play time: %global play time of player% minutes"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] global [Autorank] [play[ ]]time of %player%
%player%'s global [Autorank] [play[ ]]time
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
 
### Autorank - Local Play Time
Returns the local play time of a player in minutes.
 
```java
send "Your local play time: %local play time of player% minutes"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] local [Autorank] [play[ ]]time of %player%
%player%'s local [Autorank] [play[ ]]time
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