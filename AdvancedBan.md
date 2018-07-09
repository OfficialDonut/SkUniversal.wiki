##### https://www.spigotmc.org/resources/advancedban.8695/

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Expressions](#expressions)
 
## Events
 
### On AdvancedBan - Punishment
Called when a player is punished.

**Event Expressions:**
`[the] [AdvancedBan] punished player`
`[the] [AdvancedBan] punisher`
`[the] [AdvancedBan] punish[ment] type`
`[the] [AdvancedBan] punish[ment] reason`
`[the] [AdvancedBan] punish[ment] (length|duration)`
 
```java
on punishment:
	if punish type is "mute":
		broadcast "%punished player% has been muted by %punisher% for %punish duration% with reason %punish reason%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [AdvancedBan] punish[ment]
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
  <td>false</td>
</table>

## Conditions
 
### AdvancedBan - Is Banned
Checks if a player is banned.
 
```java
if the player is banned:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is banned [by AdvancedBan]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### AdvancedBan - Is Muted
Checks if a player is muted.
 
```java
if the player is muted:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is muted [by AdvancedBan]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Expressions
 
### AdvancedBan - Ban Reason
Returns the ban reason of a player.
 
```java
send "%{_player}% was banned with reason %ban reason of {_player}%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] ban reason of %offlineplayer%
%offlineplayer%'s [AdvancedBan] ban reason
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
 
### AdvancedBan - Banner
Returns the banner of a player.
 
```java
send "%{_player}% was banned by %banner of {_player}%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] banner of %offlineplayer%
%offlineplayer%'s [AdvancedBan] banner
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
 
### AdvancedBan - Mute Reason
Returns the mute reason of a player.
 
```java
send "Your mute reason is %mute reason of player%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] mute reason of %offlineplayer%
%offlineplayer%'s [AdvancedBan] mute reason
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
 
### AdvancedBan - Mute Time
Returns the mute time of a player.
 
```java
send "You can continue talking after %remaining mute time of player%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] remaining [AdvancedBan] mute time of %offlineplayer%
%offlineplayer%'s remaining [AdvancedBan] mute time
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
 
### AdvancedBan - Muter
Returns the muter of a player.
 
```java
send "You are muted by %muter of player%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] muter of %offlineplayer%
%offlineplayer%'s [AdvancedBan] muter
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
 
### AdvancedBan - Punish Duration
Returns the punish duration on Punishment event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] punish[ment] (length|duration)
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
 
### AdvancedBan - Punished Player
Returns the punished player on Punishment event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] punished player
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
 
### AdvancedBan - Punisher
Returns the punisher on Punishment event.
**Note:** Return type of this expression is string because the punisher can be console.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] punisher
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
 
### AdvancedBan - Punishment Reason
Returns the punish reason on Punishment event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] punish[ment] reason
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
 
### AdvancedBan - Punishment Type
Returns the punish type on Punishment event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [AdvancedBan] punish[ment] type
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
 
### AdvancedBan - Punishments
Returns the active punishments of a player.
 
```java
send "Your punishments: %active punishments of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [active] [AdvancedBan] punishments of %offlineplayer%
%offlineplayer%'s [active] [AdvancedBan] punishments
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
 
### AdvancedBan - Remaining Ban Time
Returns the remaining ban time of a player.
 
```java
send "You will get unbanned %remaining ban time of player% later!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] remaining [AdvancedBan] ban time of %offlineplayer%
%offlineplayer%'s remaining [AdvancedBan] ban time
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
 
### AdvancedBan - Warn Number
Returns number of the warns of a player.
 
```java
send "You have %warns of player% warns!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(number|amount) of] [AdvancedBan] warns of %offlineplayer%
%offlineplayer%'s [(number|amount) of] [AdvancedBan] warns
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