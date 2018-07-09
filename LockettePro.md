##### https://www.spigotmc.org/resources/lockettepro-uuid-support.20427/

## Summary
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Conditions
 
### LockettePro - Is Block Lockable
Checks if a block is lockable.
 
```java
if the clicked block is lockable:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %block% is (lockable|able to be locked) [by LockettePro]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LockettePro - Is Block Locked
Checks if a block is locked.
 
```java
if the clicked block is locked:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %block% is (locked|protected) [by LockettePro]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LockettePro - Is User
Checks if a player can use a locked block.
 
```java
if player is user of clicked block:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [a] [LockettePro] user of [the] %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### LockettePro - Lock Block
Locks a block by placing a sign on it.
 
```java
place a LockettePro sign on the north face of the clicked block with player as the owner
```
<details><summary>Syntaxes</summary><p>
 
```java
(put|place) [a] [LockettePro] sign on [the] %string% [block]face of [the] %block% with %player% as [the] owner
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### LockettePro - Block Owner
Returns the owner of a block.
 
```java
send "%the owner of the clicked block%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[LockettePro] owner of [the] %block%
[the] %block%'s [LockettePro] owner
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