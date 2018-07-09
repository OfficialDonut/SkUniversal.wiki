##### https://www.spigotmc.org/resources/prisonmines.4046/

## Summary
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Conditions
 
### PrisonMines - Has Teleport Location
Checks if a mine has a teleport location.
 
```java
if the mine with name "cool" has a teleport location:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [PrisonMines] mine [(named|with name)] %string% has [a] (teleport|tp) loc[ation]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### PrisonMines - Is Resetting
Checks if a mine is currently resetting.
 
```java
if the mine with name "cool" is resetting:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [PrisonMines] mine [(named|with name)] %string% is (resetting|being reset)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### PrisonMines - Reset Mine
Resets a mine.
 
```java
reset the mine named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
reset [the] [PrisonMines] mine [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### PrisonMines - All Mines
Returns the names of all mines.
 
```java
send "%the names of all mines%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [names of] [all [the]] [PrisonMines] mines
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
 
### PrisonMines - Mine at Location
Returns the name of a mine at a location.
 
```java
send "%the mine at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [name of [the]] [PrisonMines] mine at %location%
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