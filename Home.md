# Welcome to the SkUniversal wiki!

You can find the syntaxes for all events, conditions, effects, and expressions here.

## Summary
  * [Events](#events)
  * [Conditions](#conditions)
  * [Effects](#effects)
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
[on] [AdvancedBan] [player] punish[ment]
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
 
---
 
### On AdvancedSurvivalGames - Game End
Called when a game ends.
 
```java
on survival games game end:
	send "Congratulations!" to player #The winner
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [advanced] (survival games|sg) game (end|finish)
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
 
### On AdvancedSurvivalGames - Game Start
Called when a game starts.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[on] [advanced] (survival games|sg) game (start|begin)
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
 
### On AdvancedSurvivalGames - Item Purchase
Called when a player buys an item.
 
```java
on survival games item purchase:
	broadcast "%player% bought %event-item% for %event-number%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [advanced] (survival games|sg) item purchase
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-itemstack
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
 
### On AdvancedSurvivalGames - Kit Purchase
Called when a player buys a kit.
 
```java
on survival games kit purchase:
	broadcast "%player% bought a kit!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [advanced] (survival games|sg) kit purchase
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
 
### On AdvancedSurvivalGames - Player Death
Called when a player dies.

**Event Expressions:**
`[the] [advanced] (survival games|sg) victim`
`[the] [advanced] (survival games|sg) (attacker|killer)`
 
```java
on survival games player death:
	broadcast "%survival games victim% has killed by %survival games attacker%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [advanced] (survival games|sg) [player] death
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
 
---
 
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
event-livingentity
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
event-location
event-offlineplayer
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
 
### On CombatLog - Combat Log
Called when a player combat logs.
 
```java
on tag:
	broadcast "%player% has combat logged!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [player] combat[ ]log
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
 
### On CombatLog - Tag
Called when a player enters combat.**Event Expressions:**
`[the] [CombatLog] tagged [player]`
`[the] [CombatLog] tagger`

 
```java
on tag:
	broadcast "%player% is now in combat!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [CombatLog] [player] tag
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
 
### On CombatLog - Un-tag
Called when a player leaves combat.
 
```java
on tag:
	broadcast "%player% is no longer in combat!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [CombatLog] [player] un[-]tag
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
 
---
 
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
 
---
 
### On PlayerPoints - Points Change
Called when the points of a player changes.
 
```java
on player points change:
	broadcast "%event-player%'s points have changed by %event-number%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Player][ ]Point[s] [bal[ance]] chang(e|ing)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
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
 
### On PlayerPoints - Points Reset
Called when the points of a player resets.
 
```java
on player points reset:
	broadcast "%event-player%'s points have been reset!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Player][ ]Point[s] [bal[ance]] reset[ting]
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-offlineplayer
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
 
### On PlotSquared - Enter Plot
Called when a player enters a plot.
 
```java
on plot enter:
	broadcast "%player% has entered plot %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PlotSquared] plot enter[ing]
[on] [PlotSquared] enter[ing] plot
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-world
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
 
### On PlotSquared - Leave Plot
Called when a player enters a plot.
 
```java
on plot enter:
	broadcast "%player% has entered plot %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PlotSquared] plot (exit[ing]|leav(e|ing))
[on] [PlotSquared] (exit[ing]|leav(e|ing)) plot
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-world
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
event-player
event-world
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
 
---
 
### On PrisonMine - Mine Reset Finish
Called when a mine is done resetting.
 
```java
on mine reset finish:
	send "Mine %event-string% is done resetting"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PrisonMines] mine reset (finish|end|complete)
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
 
### On PrisonMine - Mine Reset Start
Called when a mine begins to reset.
 
```java
on mine reste begin:
	send "Mine %event-string% is resetting!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [PrisonMines] mine reset (begin|start)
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
  <td>true</td>
</table>
 
---
 
### On ShopChest - Shop Creation
Called when a shop is created.
 
```java
on shop creation:
	broadcast "%player% created a shop!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [ShopChest] shop creat(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-integer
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
 
### On ShopChest - Shop Removal
Called when a shop is removed.
 
```java
on shop removal:
	broadcast "%player% removed a shop!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [ShopChest] shop remov(e|al)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-integer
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
 
### On ShopChest - Transaction
Called when a player buys/sells something from a shop.
 
```java
on shop transaction:
	broadcast "%player% used a shop!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [ShopChest] shop transaction
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-string
event-integer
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
 
### On Shopkeepers - Create
Called when a shopkeeper is created.
 
```java
on shopkeeper creation:
	send "%player% created a shopkeeper at %event-location%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper creat(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-location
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
 
### On Shopkeepers - Delete
Called when a shopkeeper is deleted.
 
```java
on shopkeeper deletion:
	send "%player% deleted the shopkeeper at %event-location%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper (delet(e|ion)|remov(e|al))
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-location
event-player
event-string
event-integer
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
 
### On Shopkeepers - Trade Complete
Called when a shopkeeper trade is completed.
 
```java
on shopkeeper trade completion:
	send "%player% traded the shopkeeper named %event-string% for %event-item%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [shop]keeper trad(e|ing) complet(e|ion)
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-itemstack
event-string
event-integer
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
 
### On SkyWars (CookLoco) - Player Death
Called when a player dies while playing skywars.

**Event Expressions:**
`[the] skywars (attacker|killer)`
`[the] skywars victim`
 
```java
on skywars death:
	broadcast "%the skywars killer% killed %the skywars victim%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [player] death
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
 
### On SkyWars (CookLoco) - Player Join
Called when a player joins an arena.
 
```java
on skywars arena join:
	broadcast "%player% joined arena %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [arena] join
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
  <td>false</td>
</table>
 
---
 
### On SkyWars (CookLoco) - Player Leave
Called when a player leaves an arena.
 
```java
on skywars arena leave:
	broadcast "%player% left arena %event-string%!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [arena] leave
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
  <td>false</td>
</table>
 
---
 
### On SkyWars (Daboross) - Game End
Called when a game ends.

**Event Expressions:**
`[the] (last|alive|remaining) players [in [the] [SkyWars] game]`
 
```java
on skywars game end:
	broadcast "Arena %event-string% has ended!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars game (end|stop)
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
 
### On SkyWars (Daboross) - Game Start
Called when a game starts.

**Event Expressions:**
`[the] start[ing] players [in [the] [SkyWars] game]`
 
```java
on skywars game start:
	broadcast "Arena %event-string% is starting!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars game (start|begin)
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
 
---
 
### On SkyWars (Daboross) - Leave Queue
Called when a player leaves a game queue.
 
```java
on skywars leave queue:
	broadcast "%player% left the queue!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] SkyWars [game] leave queue
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
event-world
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
 
### On Slimefun - Research Unlock
Called when a player unlocks a Slimefun research.
 
```java
on research unlock:
	send "You unlocked research!"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [Slimefun] research unlock[ing]
[on] [Slimefun] unlock[ing] research
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-player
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

## Conditions
 
### AdvancedBan - Is Banned
Checks if a player is banned.
 
```java
if the player is banned:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is banned [by AdvancedBan]
%offlineplayer% is(n't| not) banned [by AdvancedBan]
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
%offlineplayer% is(n't| not) muted [by AdvancedBan]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### AdvancedSurvivalGames - Has Teammate
Checks if a player has a teammate.
 
```java
if the player has a survival games team:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% has [a[n]] [[advanced] (survival games|sg)] team[mate]
%offlineplayer% does(n't| not) have [a[n]] [[advanced] (survival games|sg)] team[mate]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### AdvancedSurvivalGames - Is Spectating
Checks if a player is spectating a game.
 
```java
if the player spectating survival games:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is spectating [[advanced] (survival games|sg)]
%offlineplayer% is [a[n]] [[advanced] (survival games|sg)] spectator
%offlineplayer% is(n't| not) spectating [[advanced] (survival games|sg)]
%offlineplayer% is(n't| not) [a[n]] [[advanced] (survival games|sg)] spectator
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Game Exists
Checks if a Bedwars game with given name exists.
 
```java
if bedwars game text-argument exists:
```
<details><summary>Syntaxes</summary><p>
 
```java
[a] [Bedwars] game [(named|with name)] %string% exists
[a] [Bedwars] game [(named|with name)] %string% does(n't| not) exist
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Game Running
Checks if a Bedwars game is running.
 
```java
if bedwars game text-argument running:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Bedwars] game [(named|with name)] %string% is [currently] (running|active)
[the] [Bedwars] game [(named|with name)] %string% is(n't| not) [currently] (running|active)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Game Startable
Checks if a game is able to start.
 
```java
if bedwars game "Game1" is startable:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Bedwars] game [(named|with name)] %string% is (startable|able to start)
[the] [Bedwars] game [(named|with name)] %string% can be started
[the] [Bedwars] game [(named|with name)] %string% is(n't| not) (startable|able to start)
[the] [Bedwars] game [(named|with name)] %string% can('t|not) be started
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Playing
Checks if a player is in a Bedwars game.
 
```java
if {_player} is playing in a Bedwars game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] [playing] in [a] [Bedwars] game
%player% is(n't| not) [currently] [playing] in [a] [Bedwars] game
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Is Spectating
Checks if a player is spectating a Bedwars game.
 
```java
if loop-player is spectating Bedwars:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is spectating [Bedwars]
%player% is [a] [Bedwars] spectator
%player% is(n't| not) spectating [Bedwars]
%player% is(n't| not) [a] [Bedwars] spectator
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Is Cannon Clean
Checks if a cannon is clean.
 
```java
if the cannon with id (id of cannon at player) is clean:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] cannon [with ID] %string% is clean[ed]
[the] cannon [with ID] %string% is(n't| not) clean[ed]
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
[the] cannon [with ID] %string% is overheated
[the] cannon [with ID] %string% is(n't| not) overheated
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
[the] cannon [with ID] %string% is ready to (fire|be fired)
[the] cannon [with ID] %string% is(n't| not) ready to (fire|be fired)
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
[a] projectile is loaded in [the] cannon [with ID] %string%
[the] cannon [with ID] %string% is loaded
[a] projectile is(n't| not) loaded in [the] cannon [with ID] %string%
[the] cannon [with ID] %string% is(n't| not) loaded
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
[the] projectile in [the] cannon [with ID] %string% (is|has been) pushed
[the] projectile in [the] cannon [with ID] %string% (is(n't| not)|has(n't| not) been) pushed
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### CombatLog - Is Tagged
Checks if a player is combat tagged.
 
```java
if %player% is tagged:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] [CombatLog] tagged
%player% is(n't| not) [currently] [CombatLog] tagged
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LWC - Is Block Protectable
Checks if a block is protectable.
 
```java
if the clicked block is protectable:
```
<details><summary>Syntaxes</summary><p>
 
```java
%block% is (lockable|protectable) [by LWC]
%block% is(n't| not) (lockable|protectable) [by LWC]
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
%block% is (locked|protected) [by LWC]
%block% is(n't| not) (locked|protected) [by LWC]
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
%player% (has access to|can access) [LWC] [(locked|protected)] %block%
%player% (does(n't| not) have access to|can('t|not) access) [LWC] [(locked|protected)] %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Lockette - Is Locked
Checks if a block is locked.
 
```java
if the clicked block is locked:
```
<details><summary>Syntaxes</summary><p>
 
```java
%block% is (locked|protected) [by Lockette]
%block% is(n't| not) (locked|protected) [by Lockette]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LockettePro - Is Block Lockable
Checks if a block is lockable.
 
```java
if the clicked block is lockable:
```
<details><summary>Syntaxes</summary><p>
 
```java
%block% is (lockable|(able to|can) be locked) [by LockettePro]
%block% is(n't| not) (lockable|(able to|can) be locked) [by LockettePro]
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
%block% is (locked|protected) [by LockettePro]
%block% is(n't| not) (locked|protected) [by LockettePro]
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
%player% is [a] [LockettePro] user of %block%
%player% is(n't| not) [a] [LockettePro] user of %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Parties - Is Player in Party
Checks if a player is in a party.
 
```java
if player is in a party:
```
<details><summary>Syntaxes</summary><p>
 
```java
%offlineplayer% is in [a] party
%offlineplayer% is(n't| not) in [a] party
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
[a] party [(named|with name)] %string% exists
[a] party [(named|with name)] %string% does(n't| not) exists
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### PlotSquared - Is Player in Plot
Checks if a player is in a plot.
 
```java
if player is in a plot:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] in [a] [PlotSquared] plot
%player% is(n't| not) [currently] in [a] [PlotSquared] plot
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### PrisonMines - Has Teleport Location
Checks if a mine has a teleport location.
 
```java
if the mine with name "cool" has a teleport location:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [PrisonMines] mine [(named|with name)] %string% has [a] (teleport|tp) loc[ation]
[the] [PrisonMines] mine [(named|with name)] %string% does(n't| not) have [a] (teleport|tp) loc[ation]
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
[the] [PrisonMines] mine [(named|with name)] %string% is(n't| not) (resetting|being reset)
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Shopkeepers - Is Shopkeeper
Checks if an entity is a shopkeeper.
 
```java
if event-entity is a shopkeeper:
```
<details><summary>Syntaxes</summary><p>
 
```java
%entity% is [a] [shop]keeper
%entity% is(n't| not) [a] [shop]keeper
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Shopkeepers - Shopkeeper Exists
Checks if a shopkeeper with a certain ID exists.
 
```java
if shopkeeper with id 1 exists:
```
<details><summary>Syntaxes</summary><p>
 
```java
[a] [shop]keeper [with ID] %integer% exists
[a] [shop]keeper [with ID] %integer% does(n't| not) exist
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (CookLoco) - Has Kit
Checks if a player has a kit.
 
```java
if player has a skywars kit:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% [currently] has [a] [SkyWars] kit
%player% does(n't| not) [currently] have [a] [SkyWars] kit
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (CookLoco) - Is Player in Arena
Checks if a player is in an arena.
 
```java
if player is in a skywars arena:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] in [a[n]] [SkyWars] arena
%player% is(n't| not) [currently] in [a[n]] [SkyWars] arena
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (CookLoco) - Is Spectating
Checks if a player is spectating.
 
```java
if player is spectating a skywars game:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is [currently] spectating [a] SkyWars [game]
%player% is [currently] [a] [SkyWars] spectator
%player% is(n't| not) [currently] spectating [a] SkyWars [game]
%player% is(n't| not) [currently] [a] [SkyWars] spectator
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Is Player in Queue
Checks if a player is in the game queue.
 
```java
if player is in the skywars game queue:
```
<details><summary>Syntaxes</summary><p>
 
```java
%player% is in [the] [SkyWars] [game] queue
%player% is(n't| not) in [the] [SkyWars] [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Is Queue Full
Checks if the game queue is full.
 
```java
if the skywars game queue is full:
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [SkyWars] [game] queue is full
[the] [SkyWars] [game] queue is(n't| not) full
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Has Unlocked Research
Checks if a player has a research unlocked.
 
```java
if the player has unlocked the research with id 2048:
```
<details><summary>Syntaxes</summary><p>
 
```java
offlineplayer% has [unlocked] [the] [Slimefun] research [with ID] %integer%
offlineplayer% has(n't| not) [unlocked] [the] [Slimefun] research [with ID] %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>

## Effects
 
### Bedwars - Join Game
Forces a player to join a Bedwars game.
 
```java
make player join bedwars game text-argument
```
<details><summary>Syntaxes</summary><p>
 
```java
make %player% join [the] [Bedwars] game [(named|with name)] %string%
force %player% to join [the] [Bedwars] game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Leave Game
Forces a player to leave a Bedwars game.
 
```java
force player to leave bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
make %player% leave [the] [Bedwars] game [(named|with name)] %string%
force %player% to leave [the] [Bedwars] game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Start Game
Starts a Bedwars game.
 
```java
start bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
start [the] [Bedwars] game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bedwars - Stop Game
Stops a Bedwars game.
 
```java
stop bedwars game (player's bedwars game)
```
<details><summary>Syntaxes</summary><p>
 
```java
(end|stop) [the] [Bedwars] game [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bitcoin - Open Main Menu
Opens the bitcoin menu to a player.
 
```java
open the bitcoin menu to player
```
<details><summary>Syntaxes</summary><p>
 
```java
open [the] bitcoin [main] menu to %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bitcoin - Open Mining Menu
Opens the bitcoin mining menu to a player.
 
```java
open the bitcoin mining menu to player
```
<details><summary>Syntaxes</summary><p>
 
```java
open [the] bitcoin min(e|ing) [(menu|interface)] to %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Bitcoin - Value Fluctuate
Makes the bitcoin value fluctuate.
 
```java
make the bitcoin value fluctuate
```
<details><summary>Syntaxes</summary><p>
 
```java
make [the] bitcoin value (fluctuate|change) [randomly]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Cannons - Destroy Cannon
Destroys a cannon.
 
```java
destroy cannon with id (id of cannon at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
destroy [the] cannon [with ID] %string%[,] break[ing] blocks %boolean%[,] can explode %boolean%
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
fire [the] cannon [with ID] %string%[,] auto[ ]load %boolean%[,] (use|consume) amm(o|unition) %boolean%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### GriefPrevention - Delete Claim
Deletes claim(s).
 
```java
delete claims with ids (ids of the claims at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
(delete|remove) [the] [G[rief]P[revention]] claim[s] [with ID[s]] %numbers%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LWC - Remove Protection
Removes protection from a block.
 
```java
remove protection from clicked block
```
<details><summary>Syntaxes</summary><p>
 
```java
(remove|delete) [the] [LWC] (protection|lock) from %block%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LockettePro - Lock Block
Locks a block by placing a sign on it.
 
```java
place a LockettePro sign on the north face of the clicked block with player as the owner
```
<details><summary>Syntaxes</summary><p>
 
```java
(put|place) [a] [LockettePro] sign on [the] %string% [block]face of %block% with owner %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### LuckPerms - Add Prefix
Adds prefix to player.
 
```java
add "[Owner]" with priority 100 to the prefixes of player
```
<details><summary>Syntaxes</summary><p>
 
```java
add %string% with [a] priority [of] %number% to [the] [LuckPerm[s]] prefixes of %player%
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
add %string% with [a] priority [of] %number% to [the] [LuckPerm[s]] suffixes of %player%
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
remove %string% with [a] priority [of] %number% from [the] [LuckPerm[s]] prefixes of %player%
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
remove %string% with [a] priority [of] %number% from [the] [LuckPerm[s]] suffixes of %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### MinePacks - Add Item
Adds item to backpack of player.
 
```java
add dirt to backpack of player
```
<details><summary>Syntaxes</summary><p>
 
```java
add %itemstack% to [the] (back|mine)pack of %player%
add %itemstack% to %player%'s (back|mine)pack
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### MinePacks - Open Backpack
Open backpack to player.
 
```java
open editable false backpack of player to player
```
<details><summary>Syntaxes</summary><p>
 
```java
open [an] editable %boolean% (back|mine)pack of %player% to %player%
open editable %boolean% %player%'s (back|mine)pack to %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### MinePacks - Remove Item
Removes item from backpack of player.
 
```java
remove dirt from backpack of player
```
<details><summary>Syntaxes</summary><p>
 
```java
(remove|delete) %itemstack% from [the] (back|mine)pack of %player%
(remove|delete) %itemstack% from %player%'s (back|mine)pack
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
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
 
---
 
### PlotSquared - Remove Flag
Removes flag from plot.
 
```java
remove flag "player-interact" from the plot with id (id of plot at player)
```
<details><summary>Syntaxes</summary><p>
 
```java
remove [the] flag %string% from [the] [PlotSquared] plot [with ID] %string%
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
set [the] flag %string% to %boolean% (in|for) [the] [PlotSquared] plot [with ID] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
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
 
---
 
### Shopkeepers - Delete Shopkeeper
Delete a shopkeeper.
 
```java
delete the shopkeeper named {shopkeepers::%player%}
```
<details><summary>Syntaxes</summary><p>
 
```java
(delete|remove) [the] [shop]keeper [with ID] %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Add Player to Queue
Adds a player to the game queue.
 
```java
add player to the skywars game queue
```
<details><summary>Syntaxes</summary><p>
 
```java
add %player% to [the] [SkyWars] [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### SkyWars (Daboross) - Remove Player from Queue
Removes a player from the game queue.
 
```java
remove player from the skywars game queue
```
<details><summary>Syntaxes</summary><p>
 
```java
remove %player% from [the] [SkyWars] [game] queue
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Add Research
Adds Slimefun research to an item.
 
```java
add the slimefun research with id 2048 to the slimefun item named  "COOL_DIRT"
```
<details><summary>Syntaxes</summary><p>
 
```java
add [the] [Slimefun] research [with ID] %integer% to [the] [Slimefun] [item] [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Category
Creates Slimefun category (it will not show up in the guide unless you create at least 1 item for it)
 
```java
create slimefun category named "Cool Stuff" with menu item dirt named "Cool Stuff" with priority 0
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Item
Creates Slimefun item - Categories: https://pastebin.com/HF63gBBj | Recipe Types: https://pastebin.com/G5thupbG
 
```java
set {_recipe::*} to dirt, dirt, dirt, dirt, dirt, dirt, dirt, dirt, and dirt
create slimefun item dirt named "Cool Dirt" with lore "Not your ordinary dirt!" with id "COOL_DIRT" in category "RESOURCES" with recipe {_recipe::*} with recipe type "ENHANCED_CRAFTING_TABLE"
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] item %itemstack% with id %string% in category %string% with recipe %itemstacks% with recipe type %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Locked Category
Creates Slimefun locked category (it will not show up in the guide unless you create at least 1 item for it)
 
```java
create locked slimefun category named "Locked Cool Stuff" with menu item dirt named "Locked Cool Stuff" with priority 0 with required categories "RESOURCES"
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] locked [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer% with required categor(y|ies) %strings%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Create Research
Creates Slimefun research.
 
```java
create new slimefun research with id 2048 with name "Cool Dirt Research" with level 25
```
<details><summary>Syntaxes</summary><p>
 
```java
create [a] [new] [Slimefun] research [with ID] %integer% (named|with name) %string% with (cost|level) %integer%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Lock Research
Locks Slimefun research.
 
```java
lock the slimefun research with id 2048 for player
```
<details><summary>Syntaxes</summary><p>
 
```java
lock [the] [Slimefun] research [with ID] %integer% for %player%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
</table>
 
---
 
### Slimefun - Unlock Research
Unlocks Slimefun research.
 
```java
unlock the slimefun research with id 2048 for player
```
<details><summary>Syntaxes</summary><p>
 
```java
unlock [the] [Slimefun] research [with ID] %integer% for %player%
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
[(all [[of] the]|the)] [(current|active)] [AdvancedBan] punishments of %offlineplayer%
[all of] %offlineplayer%'s [(current|active)] [AdvancedBan] punishments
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
 
---
 
### AdvancedSurvivalGames - Alive Players
Returns list of the alive players.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [[advanced] (survival games|sg)] (alive|living) players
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
 
### AdvancedSurvivalGames - Attacker
Returns the attacker on SG Player Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [[advanced] (survival games|sg)] (attacker|killer)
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
 
### AdvancedSurvivalGames - Bounty
Returns the bounty of a player.
 
```java
send "Your bounty: %survival games bounty of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [[advanced] (survival games|sg)] bounty of %offlineplayer%
%offlineplayer%'s [[advanced] (survival games|sg)] bounty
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
 
### AdvancedSurvivalGames - Current Arena
Returns the current playing arena name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] current [[advanced] (survival games|sg)] arena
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
 
### AdvancedSurvivalGames - Current Stage
Returns the current stage name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] [[advanced] (survival games|sg)] stage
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
 
### AdvancedSurvivalGames - Current World
Returns the current playing arena world name.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] current [[advanced] (survival games|sg)] world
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
 
### AdvancedSurvivalGames - Spectators
Returns list of all game spectators.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [[advanced] (survival games|sg)] spectators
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
 
### AdvancedSurvivalGames - Teammate
Returns the teammate of a player.
 
```java
send "Your teammate is %survival games teammate of player%"!
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [[advanced] (survival games|sg)] teammate of %offlineplayer%
%offlineplayer%'s [[advanced] (survival games|sg)] teammate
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
  <td>set</td>
</table>
 
---
 
### AdvancedSurvivalGames - Top Players
Returns names of the top players.
 
```java
loop survival games top players:
add 1 to {_number}
send "%{_number}% - %loop-value%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (top|best) [[advanced] (survival games|sg)] players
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
 
### AdvancedSurvivalGames - Victim
Returns the victim on SG Player Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [[advanced] (survival games|sg)] victim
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
 
### Autorank - All Requirements
Returns list of all requirements of player.
 
```java
send "All of your requirements: %requirements of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [Autorank] (requirements|reqs) of %player%
[all of] %player%'s [Autorank] (requirements|reqs)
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
[(all [[of] the]|the)] (completed|finished) [Autorank] paths of %player%
[all of] %player%'s (completed|finished) [Autorank] paths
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
[(all [[of] the]|the)] (completed|finished) [Autorank] (requirements|reqs) of %player%
[all of] %player%'s (completed|finished) [Autorank] (requirements|reqs)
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
[(all [[of] the]|the)] (eligible|available) [Autorank] paths of %player%
[all of] %player%'s (eligible|available) [Autorank] paths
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
[(all [[of] the]|the)] failed [Autorank] (requirements|reqs) of %player%
[all of] %player%'s failed [Autorank] (requirements|reqs)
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
 
---
 
### Bedwars - Existing Games
Returns a list of all Bedwars games.
 
```java
loop all existing bedwars games:
	stop bedwars game loop-value
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] names of] [(all [[of] the]|the)] [existing] [Bedwars] games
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
 
### Bedwars - Game of Player
Returns the current game of a player.
 
```java
send "Your current game is %player's bedwars game%."
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] name of] [the] [Bedwars] game of %player%
[[the] name of] %player%'s [Bedwars] game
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
 
### Bedwars - Players in Game
Returns a list of all players in a Bedwars game.
 
```java
loop players in bedwars game {_game}:
	force loop-player to leave bedwars game {_game}
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] players in [the] [Bedwars] game [(named|with name)] %string%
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
 
### Bitcoin - Amount In Bank
Returns the amount of bitcoins in the bank.
 
```java
send "%the amount of bitcoins in the bank%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (amount|number) of bitcoins in [the] bank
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
 
### Bitcoin - Amount In Circulation
Returns the amount of bitcoins in circulation.
 
```java
send "%the amount of bitcoins in circulation%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [total] (amount|number) of bitcoins [in circulation]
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
 
### Bitcoin - Amount Mined
Returns the amount of bitcoins mined by a player.
 
```java
send "%the amount of bitcoins mined by player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] bitcoins mined by %offlineplayer%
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
 
### Bitcoin - Balance of Player
Returns the bitcoin balance of a player.
 
```java
send "%the bitcoin balance of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] bitcoin bal[ance] of %offlineplayer%
%offlineplayer%'s bitcoin bal[ance]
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
 
### Bitcoin - Circulation Limit
Returns the bitcoin circulation limit.
 
```java
send "%the bitcoin circulation limit%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] bitcoin circulation limit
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
 
### Bitcoin - Exchange Currency Symbol
Returns the exchange currency symbol (e.g. $).
 
```java
send "the value of 1 bitcoin is: %bitcoin exchange currency symbol%%bitcoin value%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [bitcoin] exchange currency symbol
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
 
### Bitcoin - Mining Puzzles Solved
Returns the amount of bitcoin mining puzzles solved by a player.
 
```java
send "%the amount of bitcoin puzzles solved by player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] [bitcoin] [min(e|ing)] puzzles solved by %offlineplayer%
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
 
### Bitcoin - Top Players
Returns the players in order of highest balance.
 
```java
send "%the top bitcoin players%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] top bitcoin [bal[ance] players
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
 
### Bitcoin - Value
Returns the current bitcoin value.
 
```java
send "%the current bitcoin value%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] bitcoin (value|worth)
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
 
### Cannons - All Cannon IDs
Returns the IDs of all cannons.
 
```java
send "%the IDs of all cannons%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)]] [IDs of all] cannons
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
 
### Cannons - Cannon Design
Returns the design of a cannon.
 
```java
send "%the design of the cannon with id (id of cannon at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] design [type] [name] of [the] cannon [with ID] %string%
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
[the] fuse [length] of [the] cannon [with ID] %string%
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
[(all [[of] the]|the)]] [IDs of [the]] cannons [with]in [the] sphere centered at %location%[,] [with] radius %number%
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
[(all [[of] the]|the)]] [IDs of [the]] cannons [with]in [the] box centered at %location%[,] [with] length %number%[,] width %number%[,] height %number%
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
[the] cannon [build] limit of %player%
%player%'s cannon [build] limit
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
[the] load[ing] time of [the] cannon [with ID] %string%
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
[the] loc[ation] of [the] cannon [with ID] %string%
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
[the] mass of [the] cannon [with ID] %string%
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
[the] name of [the] cannon [with ID] %string%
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
[the] owner of [the] cannon [with ID] %string%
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
[the] [aiming] pitch of [the] cannon [with ID] %string%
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
[the] [amount of] soot in [the] cannon [with ID] %string%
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
[the] temp[erature] of [the] cannon [with ID] %string%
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
[the] [aiming] yaw of [the] cannon [with ID] %string%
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
[the] [ID of [the]] cannon at %location%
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
 
### Cannons - Cannons of Player
Returns the IDs of the cannons a player has created.
 
```java
send "%player% has built %cannons of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)]] [IDs of [the]] cannons [of] %offlineplayer%
[all of] [[the] IDs of]] %offlineplayer%'s cannons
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
[the] crit[ical] temp[erature] of [the] cannon [with ID] %string%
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
 
### CombatLog - Tagged Players
Returns the currently tagged players.
 
```java
send "%the CombatLog tagged players%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [current[ly]] [CombatLog] tagged players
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
 
### ComnbatLog - Tagged Player
Returns the tagged player on Tag event.

 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [CombatLog] tagged [player]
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
 
### ComnbatLog - Tagger
Returns the tagger on Tag event.

 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] [CombatLog] tagger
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
 
### GriefPrevention - Accrued Claim Blocks
Returns the accrued claim blocks of a player.
 
```java
send "%the accrued claim blocks of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [G[rief]P[revention]] accrued [claim] blocks of %offlineplayer%
%offlineplayer%'s [G[rief]P[revention]] accrued [claim] blocks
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
[the] bonus [G[rief]P[revention]] [claim] blocks of %offlineplayer%
%offlineplayer%'s bonus [G[rief]P[revention]] [claim] blocks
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
[the] [G[rief]P[revention]] [claim] block limit of %offlineplayer%
%offlineplayer%'s [G[rief]P[revention]] [claim] block limit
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
[the] height of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[(all [[of] the]|the)]] [IDs of [all] [the]] [G[rief]P[revention]] ((basic|normal) |admin |sub[(-| )]|)claim[s] [(at %location%|of %offlineplayer%)]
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
[the] owner of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] [claim] type of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] width of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] world of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] explosion[s] status of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] greater [boundary] corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] lesser [boundary] corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with ID] %number%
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
[the] remaining [G[rief]P[revention]] [claim] blocks of %offlineplayer%
%offlineplayer%'s remaining [G[rief]P[revention]] [claim] blocks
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
(builder|container|access|manager) trusted [players] (of|on) [G[rief]P[revention]] claim [with ID] %number%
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
 
### LWC - Owner
Returns the owner of a block.
 
```java
send "%the owner of the clicked block%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [LWC] owner of %block%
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
 
---
 
### Lockette - Block Owner
Returns the owner of a block.
 
```java
send "%owner of the clicked block%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Lockette] owner of %block%
%block%'s [Lockette] owner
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
 
### LockettePro - Block Owner
Returns the owner of a block.
 
```java
send "%the owner of the clicked block%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[LockettePro] owner of %block%
%block%'s [LockettePro] owner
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
 
### LuckPerms - All Groups
Returns the names of all groups.
 
```java
send "%the luckperms groups%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] names of] [(all [[of] the]|the)] [LuckPerm[s]] groups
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
[the] new [LuckPerm[s]] group [of [the] player]
[the] player's new [LuckPerm[s]] group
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
[the] old [LuckPerm[s]] group [of [the] player]
[the] player's old [LuckPerm[s]] group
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
[(all [[of] the]|the)] perm[ission][s] of [the] [LuckPerm[s]] group [(named|with name)] %string%
[all of] [the] [LuckPerm[s]] group [(named|with name)] %string%'s perm[ission][s]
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
 
---
 
### MinePacks - Backpack Items
Returns the items in a backpack.
 
```java
send "%the items in the backpack of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] (items in|contents of) [the] (back|mine)pack of %player%
[(all [[of] the]|the)] (items in|contents of) %player%'s (back|mine)pack
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Item / Material</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### MinePacks - Backpack SLot
Returns the item in a backpack slot.
 
```java
send "%the item in slot 5 of backpack of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] item in] slot %integer% of [the] (back|mine)pack of %player%
[[the] item in] slot %integer% of %player%'s (back|mine)pack
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Item / Material</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>set</td>
</table>
 
---
 
### MinePacks - Backpack Size
Returns the size of a backpack.
 
```java
send "%the size of the backpack of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] size of [the] (back|mine)pack of %player%
[the] size of %player%'s (back|mine)pack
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
[the] [(number|amount) of] kills of [the] party [(named|with name)] %string%
[the] party [(named|with name)] %string%'s [(number|amount) of] kills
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
[the] party [(named|with name)] %string%'s leader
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
[(all [[of] the]|the)] members of [the] party [(named|with name)] %string%
[(all [[of] the]|the)] party [(named|with name)] %string%'s members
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
[(all [[of] the]|the)] online members of [the] party [(named|with name)] %string%
[(all [[of] the]|the)] party [(named|with name)] %string%'s online members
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
[[the] name of] [the] party of %offlineplayer%
[[the] name of] %offlineplayer%'s party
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
 
### PlayerPoints - Balance
Returns the PlayerPoints balance of a player.
 
```java
send "%the player points balance of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [Player][ ]Point[s] (bal[ance]|points) of %offlineplayer%
%offlineplayer%'s [Player][ ]Point[s] (bal[ance]|points)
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
  <td>add, set, remove and reset</td>
</table>
 
---
 
### PlotSquared - All Plot IDs
Returns all plot IDs.
 
```java
send "%IDs of all plot%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [PlotSquared] plots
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
[(all [[of] the]|the)] denied players of [the] [PlotSquared] plot [with ID] %string%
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
[the] biome of [the] [PlotSquared] plot [with ID] %string%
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
set the border blocks at height 65 of the plot with id (id of plot at player) to dirt
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] border blocks at (height|y[-value]) %number% of [the] [PlotSquared] plot [with ID] %string%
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
[[the] value of] [the] flag %string% (in|for) [the] [PlotSquared] plot [with ID] %string%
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
[the] [set] flags of [the] [PlotSquared] plot [with ID] %string%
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
[the] home loc[ation] of [the] [PlotSquared] plot [with ID] %string%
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
[the] [ID of [the]] PlotSquared] plot at %location%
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
send "%the plots of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of [all] [the]] [PlotSquared] plots of %offlineplayer%
[(all [[of] the]|the)] [IDs of] %offlineplayer%'s [PlotSquared] plots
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
[(all [[of] the]|the)] members of [the] [PlotSquared] plot [with ID] %string%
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
[the] owner[s] of [the] [PlotSquared] plot [with ID] %string%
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
[the] [av(erage|g)] rating of [the] [PlotSquared] plot [with ID] %string%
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
[(all [[of] the]|the)] trusted players of [the] [PlotSquared] plot [with ID] %string%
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
 
### PrisonMines - All Mines
Returns the names of all mines.
 
```java
send "%the names of all mines%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [names of [all [the]]] [PrisonMines] mines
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
 
### PrisonMines - Amount mined
Returns the amount of blocks mined in a mine.
 
```java
send "%the amount of blocks mined in the mine at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (amount|number) of blocks mined in [the] [PrisonMines] mine [(named|with name)] %string%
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
 
---
 
### PrisonMines - Percent Left
Returns the percentage of blocks left in a mine.
 
```java
send "%the percentage of the blocks not mined in the mine at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] percent[age] of [the] blocks (left|not mined) in [the] [PrisonMines] mine [(named|with name)] %string%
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
 
### PrisonMines - Percent Mined
Returns the percentage of a mine that has been mined.
 
```java
send "%the percentage of the blocks mined in the mine at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] percent[age] of [the] blocks [already] mined in [the] [PrisonMines] mine [(named|with name)] %string%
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
 
### PrisonMines - Teleport Location
Returns the teleport location of a mine.
 
```java
send "%the teleport location of the mine at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (teleport|tp) loc[ation] of [the] [PrisonMines] mine [(named|with name)] %string%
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
 
### PrisonMines - Time Until Reset
Returns the time left until a mine resets.
 
```java
send "%the time until the mine at player resets%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [amount of] time [left] until [the] [PrisonMines] mine [(named|with name)] %string% (resets|is reset)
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
 
### PvPLevels - Deaths of Player
Returns the number of deaths of a player.
 
```java
send "%pvp deaths of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(number|amount) of] PvP[Levels] deaths of %offlineplayer%
%offlineplayer%'s [(number|amount) of] PvP[Levels] deaths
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
 
### PvPLevels - KDR of Player
Returns the kill-death ratio of a player.
 
```java
send "%pvp KDR of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] PvP[Levels] (kd[r]|kill death ratio) of %offlineplayer%
%offlineplayer%'s PvP[Levels] (kd[r]|kill death ratio)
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
 
### PvPLevels - Kills of Player
Returns the amount of kills of a player.
 
```java
send "%pvp kills of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(number|amount) of] PvP[Levels] kills of %offlineplayer%
%offlineplayer%'s [(number|amount) of] PvP[Levels] kills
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
 
### PvPLevels - Level of Player
Returns the level of a player.
 
```java
send "%pvp level of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] PvP[Levels] level of %offlineplayer%
%offlineplayer%'s PvP[Levels] level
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
 
### PvPLevels - XP Progress of Player
Returns the XP progress of a player.
 
```java
send "%pvp xp progress of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] PvP[Levels] [(xp|exp[erience])] progress of %offlineplayer%
%offlineplayer%'s PvP[Levels] [(xp|exp[erience])] progress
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
 
### PvPLevels - XP of Player
Returns the XP of a player.
 
```java
send "%pvp xp of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] PvP[Levels] (xp|exp[erience]) of %offlineplayer%
%offlineplayer%'s PvP[Levels] (xp|exp[erience])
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
 
### PvPLevels - XP of Player
Returns the XP of a player.
 
```java
send "%pvp xp of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] PvP[Levels] (xp|exp[erience]) of %offlineplayer%
%offlineplayer%'s PvP[Levels] (xp|exp[erience])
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
 
### ShopChest - All Shops
Returns the IDs of all shops.
 
```java
send "%all shops%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [ShopChest] shops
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
 
### ShopChest - All Shops of Player
Returns the IDs of all shops of a  Player.
 
```java
send "%all shops of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [ShopChest] shops of %offlineplayer%
[all of] [[the] IDs of [all]] %offlineplayer%'s [ShopChest] shops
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
 
### ShopChest - Shop At Location
Returns the id of the shop at a location.
 
```java
send "%the id of the shop at player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [ID of [the]] [ShopChest] shop at %location%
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
 
### ShopChest - Shop Buy Price
Returns the buy price of a shop.
 
```java
send "%the buy price of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] buy price of [the] [ShopChest] shop [with ID] %number%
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
 
### ShopChest - Shop Limit
Returns the shop limit of a player.
 
```java
send "%the shop limit of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [ShopChest] shop limit of %player%
%player%'s [ShopChest] shop limit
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
 
### ShopChest - Shop Location
Returns the location of a shop.
 
```java
send "%the location of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] loc[ation] of [the] [ShopChest] shop [with ID] %number%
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
 
### ShopChest - Shop Product
Returns the product of a shop.
 
```java
send "%the product of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (product|item) of [the] [ShopChest] shop [with ID] %number%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Item / Material</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### ShopChest - Shop Sell Price
Returns the sell price of a shop.
 
```java
send "%the sell price of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] sell price of [the] [ShopChest] shop [with ID] %number%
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
 
### ShopChest - Shop Type
Returns the type of a shop.
 
```java
send "%the type of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] type of [the] [ShopChest] shop [with ID] %number%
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
 
### ShopChest - Shop Vendor
Returns the vendor of a shop.
 
```java
send "%the vendor of shop with id (shop at player)%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (vendor|owner) of [the] [ShopChest] shop [with ID] %number%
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
 
### Shopkeepers - All Shopkeepers
Returns the names of all shopkeepers.
 
```java
send "%the IDs of all shopkeepers"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [existing] [shop]keepers
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>integer</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Shopkeepers - Shopkeeper ID of Entity
Returns the shopkeeper ID of an entity.
 
```java
send "%the shopkeeper ID of event-entity"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [shop]keeper ID of %entity%
%entity%'s [shop]keeper ID
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>integer</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Shopkeepers - Shopkeeper Location
Returns the location of a shopkeeper.
 
```java
send "%the location of the shopkeeper with id 1"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] loc[ation] of [the] [shop]keeper [with ID] %integer%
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
 
### Shopkeepers - Shopkeeper Name
Returns the name of a shopkeeper.
 
```java
send "%the name of the shopkeeper with id 1"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] name of [the] [shop]keeper [with ID] %integer%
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
 
### Shopkeepers - Shopkeeper at Location
Returns the ID of the shopkeeper at a location.
 
```java
send "%the ID of the shopkeeper at player's location"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [ID of [the]] [shop]keeper at %location%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>integer</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### Shopkeepers - Shopkeepers of Player
Returns the IDs of the shopkeepers of a player.
 
```java
send "%the shopkeepers of player"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [shop]keepers of %offlineplayer%
[(all [[of] the]|the)] [IDs of [all]] %offlineplayer%'s [shop]keepers
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>integer</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>
 
---
 
### SkyWars (CookLoco) - All arenas
Returns the names of all skywars arenas.
 
```java
set {arenas::*} to all skywars arenas
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [SkyWars] arenas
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
 
### SkyWars (CookLoco) - Arena State
Returns the state of a skywars arena.
 
```java
set {state} to the state of the skywars arena named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] [game] state of [the] [SkyWars] arena [(named|with name)] %string%
[the] [SkyWars] arena [(named|with name)] %string%'s [current] [game] state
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
 
### SkyWars (CookLoco) - Arena of Player
Returns the skywars arena of a player.
 
```java
set {arena::%player%} to the skywars arena of player
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] [SkyWars] arena of %player%
%player%'s [current] [SkyWars] arena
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
 
### SkyWars (CookLoco) - Attacker
Returns the attacker on SkyWars Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] SkyWars (attacker|killer)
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
 
### SkyWars (CookLoco) - Player Coins
Returns the amount of skywars coins of a player.
 
```java
send "%the skywars coins of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] [SkyWars] coins of %player%
%player%'s [(amount|number) of] [SkyWars] coins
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
 
### SkyWars (CookLoco) - Player Deaths
Returns the amount of skywars deaths of a player.
 
```java
send "%the skywars deaths of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] [SkyWars] deaths of %player%
%player%'s [(amount|number) of] [SkyWars] deaths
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
 
### SkyWars (CookLoco) - Player Kills
Returns the amount of skywars kills of a player.
 
```java
send "%the skywars kills of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] SkyWars kills of %player%
%player%'s [(amount|number) of] SkyWars kills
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
 
### SkyWars (CookLoco) - Player Kit
Returns the skywars kit of a player.
 
```java
send "%the skywars kit of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [current] [SkyWars] kit of %player%
%player%'s [current] [SkyWars] kit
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
 
### SkyWars (CookLoco) - Player Wins
Returns the amount of skywars wins of a player.
 
```java
send "%the skywars wins of player%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] [(amount|number) of] [SkyWars] wins of %player%
%player%'s [(amount|number) of] [SkyWars] wins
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
 
### SkyWars (CookLoco) - Players in Arena
Returns the alive players in a skywars arena.
 
```java
set {players::*} to the alive players in the skywars arena named "cool"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [alive] players in [the] [SkyWars] arena [(named|with name)] %string%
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
 
### SkyWars (CookLoco) - Victim
Returns the victim on SkyWars Death event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] SkyWars victim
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
 
### SkyWars (Daboross) - Next Arena
Returns the name of the next arena.
 
```java
send "%next skywars arena%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] next [planned] SkyWars [game] arena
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
 
### SkyWars (Daboross) - Players in Queue
Returns the players in the game queue.
 
```java
send "%the players in the skywars game queue%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] players in [the] [SkyWars] [game] queue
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
 
### SkyWars (Daboross) - Remaining Players
Returns the remaining players on SkyWars Game End event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] (last|alive|remaining) players [in [the] [SkyWars] game]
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
 
### SkyWars (Daboross) - Starting Players
Returns the stating players on SkyWars Game Start event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] start[ing] players [in [the] [SkyWars] game]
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
 
### Slimefun - All Researches
Returns the ids of all Slimefun researches
 
```java
send "%all slimefun researches%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [IDs of all [the]] [Slimefun] researches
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
 
### Slimefun - Item Names
Returns the names of all Slimefun items
 
```java
send "%the names of all Slimefun items%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[(all [[of] the]|the)] [names of [all] [the]] Slimefun items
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
 
### Slimefun - Research Cost
Returns the cost of a Slimefun research
 
```java
send "%cost of the slimefun research with id 2048%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] (cost|level) of [the] [Slimefun] research [with ID] %integer%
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
 
### Slimefun - Research Name
Returns the name of a Slimefun research
 
```java
send "%name of the slimefun research with id 2048%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] name of [the] [Slimefun] research [with ID] %integer%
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
 
### Slimefun - Slimefun Item
Returns a Slimefun item.
 
```java
give slimefun item "CHEESE" to player
```
<details><summary>Syntaxes</summary><p>
 
```java
[the] Slimefun item [(named|with name)] %string%
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Item / Material</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>none</td>
</table>