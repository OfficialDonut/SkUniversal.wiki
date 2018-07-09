##### https://www.spigotmc.org/resources/griefprevention.1884/

## Summary
  * [Events](#events)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On GriefPrevention - Claim Deletion
Called when a claim is deleted.
 
```java
on claim deletion:
	broadcast "Claim %event-number% was deleted!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] claim delet(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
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
 
### On GriefPrevention - Claim Expiration
Called when a claim expires.
 
```java
on claim expiration:
	broadcast "Claim %event-number% has expired!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] claim expir(e|ation)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-number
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
 
### On GriefPrevention - Prevent Block Break
Called when a player tries to break a block.
 
```java
on prevent block from breaking:
	broadcast "%player% tried to grief!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] prevent block [from] break[ing]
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
 
### On GriefPrevention - Prevent PvP
Called when PvP is prevented.
 
```java
on prevent pvp:
	broadcast "No PvP allowed!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] prevent pvp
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
 
### On GriefPrevention - Protect Drops
Called when death drops are protected.
 
```java
on protect drops:
	broadcast "These drops are protected!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] protect [death] drops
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
 
### On GriefPrevention - Save Trapped Player
Called when a trapped player is saved.
 
```java
on save trapped player:
	broadcast "A player was saved from claim %event-number%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [G[rief]P[revention]] save trapped player
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-location
event-number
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

## Effects
 
### GriefPrevention - Delete Claim
Deletes claim(s).
 
```java
delete claims with ids (ids of the claims at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
(delete|remove) [the] [G[rief]P[revention]] claim[s] [with id[s]] %numbers%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### GriefPrevention - Accrued Claim Blocks
Returns the accrued claim blocks of a player.
 
```java
send "%the accrued claim blocks of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [G[rief]P[revention]] accrued claim blocks of %offlineplayer%
%offlineplayer%'s [G[rief]P[revention]] accrued claim blocks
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
 
### GriefPrevention - Bonus Claim Blocks
Returns the bonus claim blocks of a player.
 
```java
send "%the bonus claim blocks of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] bonus [G[rief]P[revention]] claim blocks of %offlineplayer%
%offlineplayer%'s bonus [G[rief]P[revention]] claim blocks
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
 
### GriefPrevention - Claim Block Limit
Returns the claim block limit of a player.
 
```java
send "%the claim block limit of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [G[rief]P[revention]] claim block limit of %offlineplayer%
%offlineplayer%'s [G[rief]P[revention]] claim block limit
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
 
### GriefPrevention - Claim Height
Returns the height of a claim.
 
```java
send "%the height of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] height of [the] [G[rief]P[revention]] claim [with id] %number%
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
 
### GriefPrevention - Claim IDs
Returns the claim IDs of claims.
 
```java
send "%the ids of the basic claims of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] ID[s] of] [all [of]] [the] [G[rief]P[revention]] (0¦(basic|normal) |1¦admin |2¦sub[(-| )]|3¦)claim[s] [(4¦at %location%|8¦of %offlineplayer%)]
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
 
### GriefPrevention - Claim Owner
Returns the owner of a claim.
 
```java
send "%the owner of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] owner of [the] [G[rief]P[revention]] claim [with id] %number%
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
 
### GriefPrevention - Claim Type
Returns the type of a claim.
 
```java
send "%the type of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [claim] type of [G[rief]P[revention]] claim [with id] %number%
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
 
### GriefPrevention - Claim Width
Returns the width of a claim.
 
```java
send "%the width of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] width of [the] [G[rief]P[revention]] claim [with id] %number%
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
 
### GriefPrevention - Claim World
Returns the world of a claim.
 
```java
send "%the world of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] world of [G[rief]P[revention]] claim [with id] %number%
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
 
### GriefPrevention - Explosion Status
Returns the explosion status of a claim.
 
```java
send "%the explosion status of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] explosion[s] status of [the] [G[rief]P[revention]] claim [with id] %number%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Boolean</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set</td>
</table>
 
---
 
### GriefPrevention - Greater Corner
Returns the greater corner of a claim.
 
```java
send "%the greater corner of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] greater boundary corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with id] %number%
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
  <td>none</td>
</table>
 
---
 
### GriefPrevention - Lesser Corner
Returns the lesser corner of a claim.
 
```java
send "%the lesser corner of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] lesser boundary corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with id] %number%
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
  <td>none</td>
</table>
 
---
 
### GriefPrevention - Remaining Claim Blocks
Returns the remaining claim blocks of a player.
 
```java
send "%the remaining claim blocks of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] remaining [G[rief]P[revention]] claim blocks of %offlineplayer%
%offlineplayer%'s remaining [G[rief]P[revention]] claim blocks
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
 
### GriefPrevention - Trusted Players
Returns the trusted players of a claim.
 
```java
send "%the trusted players of the claim with id (id of the basic claim at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
(0¦builder|1¦container|2¦access|3¦manager) trusted [players] (of|on) [G[rief]P[revention]] claim [with id] %number%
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