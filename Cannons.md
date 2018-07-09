###### https://dev.bukkit.org/projects/cannons

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On Cannons - Cannon Create
Called when a cannon is created.
 
```java
on cannon creation:
	broadcast "%player% created a cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon creat(e|ion)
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
 
### On Cannons - Cannon Death
Called when someone dies from a cannon.
 
```java
on death by cannon:
	broadcast "%event-entity% was killed by cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] (cannon death|death by cannon)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
event-string
event-livingentity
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
 
### On Cannons - Cannon Destroy
Called when a cannon is destroyed.
 
```java
on cannon destroy:
	broadcast "%player% destroyed a cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon destroy
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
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
 
### On Cannons - Cannon Fire
Called when a cannon shoots.
 
```java
on cannon shoot:
	broadcast "%player% shot a cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon (fire|shoot)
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
 
### On Cannons - Cannon Pre-Creation
Called right before a cannon is created.
 
```java
on cannon pre-creation:
	broadcast "%player% is about to create a cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon pre[-]creat(e|ion)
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
 
### On Cannons - Cannon Use
Called when a player interacts with a cannon.
 
```java
on cannon interaction:
	broadcast "%player% interacted with a cannon!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon (use|[inter]action)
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
 
### On Cannons - Projectile Impact
Called when a cannon projectile lands.
 
```java
on cannon projectile impact:
	broadcast "A cannonball landed at %event-location%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] cannon projectile impact
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
event-location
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

## Conditions
 
### Cannons - Is Cannon Clean
Checks if a cannon is clean.
 
```java
if the cannon with id (id of cannon at player) is clean:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] cannon [with id] %string% is clean
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Is Cannon Overheated
Checks if a cannon is overheated.
 
```java
if the cannon with id (id of cannon at player) is overheated:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] cannon [with [the] id [of]] %string% is overheated
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Is Cannon Ready to Fire
Checks if a cannon is ready to fire.
 
```java
if the cannon with id (id of cannon at player) is ready to fire:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] cannon [with [the] id [of]] %string% is ready to fire
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Is Projectile Loaded
Checks if a projectile is loaded in a cannon.
 
```java
if a projectile is loaded in the cannon with id (id of cannon at player):
```
<details><summary>Syntaxes</summary><p>
 
```java
[a] projectile is loaded in [the] cannon [with [the] id [of]] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Is Projectile Pushed
Checks if the projectile in a cannon has been pushed.
 
```java
if projectile in the cannon with id (id of cannon at player) is pushed:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] projectile in [the] cannon [with [the] id [of]] %string% (is|has been) pushed
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Cannons - Destroy Cannon
Destroys a cannon.
 
```java
destroy cannon with id (id of cannon at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
destroy [the] cannon [with [the] id [of]] %string%[,] break blocks %boolean%[,] can explode %boolean%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Fire Cannon
Fires a cannon.
 
```java
fire the cannon with id (id of cannon at player), auto load true, consume ammo true
```
<details><summary>Syntaxes</summary><p>
 
```java
fire [the] cannon [with [the] id [of]] %string%[,] auto[ ]load %boolean%[,] (use|consume) ammo %boolean%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### Cannons - All Cannon IDs
Returns the IDs of all cannons.
 
```java
send "%the IDs of all cannons%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] ids of all cannons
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
 
### Cannons - Cannon Amount
Returns the amount of cannons a player has built.
 
```java
send "%player% has built %amount of cannons player has built%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (amount|number) of cannons %offlineplayer% has built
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
 
### Cannons - Cannon Design
Returns the design of a cannon.
 
```java
send "%the design of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] design [type] [name] of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Fuse
Returns the fuse length of a cannon.
 
```java
send "%fuse length of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] fuse [length] of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon IDs in Sphere
Returns the IDs of all cannons in a sphere.
 
```java
send "%the IDs of the cannons within the sphere centered at player with radius 5%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] ids of [all] [the] cannons [with]in [the] sphere centered at %location% with radius %number%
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
 
### Cannons - Cannon IDs within Box
Returns all cannon IDs within a box.
 
```java
send "%ids of the cannons within the box centered at player with length 5, width 5, and height 5%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] ids of [all] [the] cannons [with]in [the] box centered at %location% with length %number%[,] width %number%[,] [and] height %number%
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
 
### Cannons - Cannon Limit
Returns the cannon limit of a player.
 
```java
send "%the cannon limit of %player%%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] cannon limit of %player%
%player%'s cannon limit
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
 
### Cannons - Cannon Load Time
Returns the time a cannon takes to load.
 
```java
send "%the load time of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] load[ing] time of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Location
Returns the location of a cannon.
 
```java
send "%the location of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] loc[ation] of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Mass
Returns the mass of a cannon.
 
```java
send "%the mass of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] mass of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Name
Returns the name of a cannon.
 
```java
send "%the name of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] name of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Owner
Returns the owner of a cannon.
 
```java
send "%the owner of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] owner of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Pitch
Returns the pitch of a cannon.
 
```java
send "%the pitch of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [aiming] pitch of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Soot
Returns the amount of soot in a cannon.
 
```java
send "%the amount of soot in the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [amount of] soot in [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Temperature
Returns the temperature of a cannon.
 
```java
send "%the temperature of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] temp[erature] of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon Yaw
Returns the yaw of a cannon.
 
```java
send "%the yaw of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [aiming] yaw of [the] cannon [with [the] id [of]] %string%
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
 
### Cannons - Cannon from Location
Returns the ID of a cannon at a location.
 
```java
send "%the id of the cannon at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] id of [the] cannon at %location%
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
 
### Cannons - Critical Temperature
Returns the critical temperature of a cannon.
 
```java
send "%critical temperature of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] critical temp[erature] of [the] cannon [with [the] id [of]] %string%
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