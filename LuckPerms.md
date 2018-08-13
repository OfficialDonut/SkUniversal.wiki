###### https://www.spigotmc.org/resources/luckperms-an-advanced-permissions-plugin.28140/

## Summary
  * [Events](#events)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On LuckPerms - Demote Event
Called when a player is demoted.
 
```java
on luckperms demote:
	broadcast "%event-offlineplayer% was demoted from %event-string% to %luckperms group of player%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [LuckPerm[s]] [player] demot(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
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
 
### On LuckPerms - Group Change
Called when a player's group changes.
 
```java
on luckperms group change:
	broadcast "group of %event-offlineplayer% changed from %old group% to %new group%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [LuckPerm[s]] [player] group change
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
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
 
### On LuckPerms - Promote Event
Called when a player is promoted.
 
```java
on luckperms promote:
	broadcast "%event-offlineplayer% was promoted from %event-string% to %luckperms group of player%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [LuckPerm[s]] [player] promot(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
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

## Effects
 
### LuckPerms - Add Prefix
Adds prefix to player.
 
```java
add "[Owner]" with priority 100 to the prefixes of player
```
<details><summary>Syntaxes</summary><p>
 
```java
add %string% with priority [of] %number% to [the] [LuckPerm[s]] prefixes of %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LuckPerms - Add Suffix
Adds suffix to player.
 
```java
add "[Owner]" with priority 100 to the suffixes of player
```
<details><summary>Syntaxes</summary><p>
 
```java
add %string% with priority [of] %number% to [the] [LuckPerm[s]] suffixes of %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LuckPerms - Remove Prefix
Removes prefix to player.
 
```java
remove "[Owner]" with priority 100 from the prefixes of player
```
<details><summary>Syntaxes</summary><p>
 
```java
remove %string% with priority [of] %number% from [the] [LuckPerm[s]] prefixes of %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LuckPerms - Remove Suffix
Removes suffix from player.
 
```java
remove "[Owner]" with priority 100 from the suffixes of player
```
<details><summary>Syntaxes</summary><p>
 
```java
remove %string% with priority [of] %number% from [the] [LuckPerm[s]] suffixes of %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### LuckPerms - All Groups
Returns the names of all groups.
 
```java
send "%the luckperms groups%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [names of] [all [of]] [the] [LuckPerm[s]] groups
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
 
### LuckPerms - Group of Player
Returns the group of a player.
 
```java
send "%the luckperms group of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [LuckPerm[s]] [primary] group of %player%
%player%'s [primary] [LuckPerm[s]] group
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
  <td>set</td>
</table>
 
---
 
### LuckPerms - New Group
Returns the new group of a player in the group change event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] new [LuckPerm[s]] group [of player]
player's new [LuckPerm[s]] group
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
 
### LuckPerms - Old Group
Returns the old group of a player in the group change event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] old [LuckPerm[s]] group [of player]
player's old [LuckPerm[s]] group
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
 
### LuckPerms - Permissions of Group
Returns the permissions of a group.
 
```java
set {default::perms::*} to the permissions of the luckperms group "default"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] perm[ission][s] of [the] [LuckPerm[s]] group [(named|with name)] %string%
[the] [LuckPerm[s]] group [(named|with name)] %string%'s perm[ission][s]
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
  <td>add, remove, delete and reset</td>
</table>
 
---
 
### LuckPerms - Permissions of Player
Returns the permissions of a player.
 
```java
send "%the luckperms permissions of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [LuckPerm[s]] perm[ission][s] of [player] %player%
[player] %player%'s [LuckPerm[s]] perm[ission][s]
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
  <td>add, remove, delete and reset</td>
</table>
 
---
 
### LuckPerms - Prefix of Player
Returns the prefix of a player.
 
```java
send "%the luckperms prefix of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [active] [LuckPerm[s]] prefix of %player%
%player%'s [active] [LuckPerm[s]] prefix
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
 
### LuckPerms - Suffix of Player
Returns the suffix of a player.
 
```java
send "%the luckperms suffix of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [active] [LuckPerm[s]] suffix of %player%
%player%'s [active] [LuckPerm[s]] suffix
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
 
### LuckPerms - Weight of Group
Returns the weight of a group.
 
```java
set {default::weight} to the weight of the luckperms group "default"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (priority|weight) of [the] [LuckPerm[s]] group [(named|with name)] %string%
[the] [LuckPerm[s]] group [(named|with name)] %string%'s (priority|weight)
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
  <td>set</td>
</table>