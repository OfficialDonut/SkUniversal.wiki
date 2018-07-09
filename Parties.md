##### https://dev.bukkit.org/projects/parties

## Summary
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Conditions
 
### Parties - Is Player in Party
Checks if a player is in a party.
 
```java
if player is in a party:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is in [a] party
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Parties - Party Exists
Checks if a party exists.
 
```java
if party named "cool" exists:
```
<details><summary>Syntaxes</summary><p>
 
```java
party [(named|with name)] %string% exists
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Parties - Add Player to Party
Adds a player to a party.
 
```java
add player to the party named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
add %player% to [the] party [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Parties - Create Party
Creates a party.
 
```java
create party named "cool" with leader player
```
<details><summary>Syntaxes</summary><p>
 
```java
(create|make) [a] party [(named|with name)] %string% with leader %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Parties - Remove Party
Removes a party.
 
```java
remove the party named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
(delete|remove) [the] party [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### Parties - Party Home
Returns the home location of a party.
 
```java
send "%the home of the party named "cool"%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] home [loc[ation]] of [the] party [(named|with name)] %string%
[the] party [(named|with name)] %string%'s home [loc[ation]]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Location</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set</td>
</table>
 
---
 
### Parties - Party Kills
Returns the amount of kills of a party.
 
```java
send "%the kills of the party named "cool"%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(number|amount of)] kills of [the] party [(named|with name)] %string%
[the] party [(named|with name)] %string%'s [(number|amount of)] kills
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
 
### Parties - Party Leader
Returns the leader of a party.
 
```java
send "%the leader of the party named "cool"%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] leader of [the] party [(named|with name)] %string%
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
  <td>set</td>
</table>
 
---
 
### Parties - Party Members
Returns the members of a party.
 
```java
send "%the members of the party named "cool"%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] members of [the] party [(named|with name)] %string%
[the] party [(named|with name)] %string%'s members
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
 
### Parties - Party Online Members
Returns the online members of a party.
 
```java
send "%the online members of the party named "cool"%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] online members of [the] party [(named|with name)] %string%
[the] party [(named|with name)] %string%'s online members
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
 
### Parties - Party of Player
Returns the party of a player.
 
```java
send "%the party of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] party [name] of %offlineplayer%
%offlineplayer%'s party [name]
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