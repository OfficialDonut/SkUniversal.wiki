##### https://www.spigotmc.org/resources/clearlag.41530/

## Summary
  * [Events](#events)
  * [Expressions](#expressions)
 
## Events
 
### On ClearLagg - Clear Entities
Called when ClearLagg cleared entities.

**Event Expressions:**
`[the] entities (cleared|removed|deleted) [by ClearLag[g]]`
 
```java
on clear entities:
	log "[%now%] %entities cleared%" to "clearlagg.log"
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [ClearLag[g]] (remove|delete|clear) entities
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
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
 
### On ClearLagg - TPS Update
Called when ClearLagg TPS is updated.
 
```java
on TPS update:
	set {TPS} to event-number
```
<details><summary>Syntaxes</summary><p>
 
```java
[on] [ClearLag[g]] TPS update
```
 
</p></details>
<details><summary>Event values</summary><p>
 
```java
event-double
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

## Expressions
 
### ClearLagg - Cleared Entities
Returns list of the cleared entities on Removed Entities event.
 
**No examples available yet.**
<details><summary>Syntaxes</summary><p>
 
```java
[the] entities (cleared|removed|deleted) [by ClearLag[g]]
```
 
</p></details>
<p>
</p>
<table>
  <th><div title="Since which version it was added.">Since</div></th>
  <td>1.0</td>
  <th><div title="What type it returns">Return type</div</th>
  <td>Entity</td>
  <th><div title="The possible modifiers that this expression accepts."><a href="http://bensku.github.io/Skript/effects.html#EffChange">Changers</a></div></th>
  <td>add, remove and remove all</td>
</table>