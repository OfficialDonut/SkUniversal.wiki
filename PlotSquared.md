##### https://www.spigotmc.org/resources/plotsquared.1177/

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Events
 
### On PlotSquared - Plot Claim
Called when a plot is claimed.
 
```java
on plot claim:
	broadcast "Plot %event-string% was claimed!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PlotSquared] plot claim[ing]
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-world
event-string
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
 
### On PlotSquared - Plot Delete
Called when a plot is deleted.
 
```java
on plot delete:
	broadcast "Plot %event-string% was deleted!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PlotSquared] plot (delet(e|ion)|remov(e|al))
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

## Conditions
 
### PlotSquared - Is Player in Plot
Checks if a player is in a plot.
 
```java
if player is in a plot:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is in [a] [PlotSquared] plot
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### PlotSquared - Remove Flag
Removes flag from plot.
 
```java
remove flag "player-interact" from the plot with id (id of plot at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
remove [the] flag %string% from [the] [PlotSquared] plot [with id] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### PlotSquared - Set Flag
Sets flag in a plot.
 
```java
set flag "player-interact" to true in the plot with id (id of plot at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
set [the] flag %string% to %boolean% in [the] [PlotSquared] plot [with id] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### PlotSquared - All Plot IDs
Returns all plot IDs.
 
```java
send "%all plot IDs%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] IDs of [all] [the] [PlotSquared] plots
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
 
### PlotSquared - Denied Players of Plot
Returns the denied players of a plot.
 
```java
send "%the denied players of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] denied players of [the] [PlotSquared] plot [with id] %string%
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
  <td>add and remove</td>
</table>
 
---
 
### PlotSquared - Plot Biome
Returns the biome of a plot.
 
```java
send "%the biome of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] biome of [the] [PlotSquared] plot [with id] %string%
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
 
### PlotSquared - Plot Border Blocks
Returns the border blocks of a plot.
 
```java
send "%the border blocks at height 65 of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] border blocks at (height|y[-value]) %number% of [the] [PlotSquared] plot [with id] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Block</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, set, remove, remove all and delete</td>
</table>
 
---
 
### PlotSquared - Plot Flag Value
Returns the value of a flag in a plot.
 
```java
send "%the value of flag {flag} in the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] value of [the] flag %string% in [the] [PlotSquared] plot [with id] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Object</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### PlotSquared - Plot Flags
Returns the set flags in a plot.
 
```java
send "%the flags of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [set] flags of [the] [PlotSquared] plot [with id] %string%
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
 
### PlotSquared - Plot Home
Returns the home location of a plot.
 
```java
send "%the home location of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] home loc[ation] of [the] [PlotSquared] plot [with id] %string%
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
 
### PlotSquared - Plot ID at location
Returns the ID of a plot at a location.
 
```java
send "%the ID of the plot at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] ID of [the] [PlotSquared] plot at %location%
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
 
### PlotSquared - Plot IDs of Player
Returns the plot IDs of a player.
 
```java
send "%the plot IDs of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] IDs of [all] [the] [PlotSquared] plots of %offlineplayer%
[the] IDs of [all] %offlineplayer%'s [PlotSquared] plots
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
 
### PlotSquared - Plot Members
Returns the members of a plot.
 
```java
send "%the members of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] members of [the] [PlotSquared] plot [with id] %string%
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
  <td>add and remove</td>
</table>
 
---
 
### PlotSquared - Plot Owner
Returns the owner of a plot.
 
```java
send "%the owner of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] owner[s] of [the] [PlotSquared] plot [with id] %string%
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
 
### PlotSquared - Plot Rating
Returns the rating of a plot.
 
```java
send "%the rating of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [average] rating of [the] [PlotSquared] plot [with id] %string%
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
 
### PlotSquared - Trusted Players of Plot
Returns the trusted players of a plot.
 
```java
send "%the trusted players of the plot with id (id of plot at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] trusted players of [the] [PlotSquared] plot [with id] %string%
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
  <td>add and remove</td>
</table>