##### https://www.spigotmc.org/resources/lwc-unofficial-entity-locking.2162/

## Summary
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Conditions
 
### LWC - Is Block Protectable
Checks if a block is protectable.
 
```java
if the clicked block is protectable:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %block% is [LWC] (lockable|protectable)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LWC - Is Block Protected
Checks if a block is protected.
 
```java
if clicked block is protected:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %block% is (locked|protected) [by LWC]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LWC - Player Access
Checks if a player has access to a block.
 
```java
if player has access to the clicked block:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] %player% (has access to|can access) [LWC] [(locked|protected)]] [the] %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### LWC - Remove Protection
Removes protection from a block.
 
```java
remove protection from clicked block
```
<details><summary>Syntaxes</summary><p>
 
```java
(remove|delete) [the] [LWC] (protection|lock) from [the] %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### LWC - Owner
Returns the owner of a block.
 
```java
send "%the owner of the clicked block%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [LWC] owner of [the] %block%
%block%'s [LWC] owner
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
 
### LWC - Prtection Number
Returns the number of protections a player has.
 
```java
send "%the number of protections of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(number|amount) of] [LWC] protections of %player%
%player%'s [(number|amount) of] [LWC] protections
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