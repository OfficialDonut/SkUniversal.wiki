###### https://www.spigotmc.org/resources/shopchest.11431/

## Summary
  * [Events](#events)
  * [Expressions](#expressions)
 
## Events
 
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
event-integer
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
event-string
event-integer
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

## Expressions
 
### ShopChest - All Shops
Returns the IDs of all shops.
 
```java
send "%all shops%"
```
<details><summary>Syntaxes</summary><p>
 
```java
[[the] ids of] [all [of]] [the] [ShopChest] shops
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
[[the] ids of] [all [of]] [the] [ShopChest] shops of %offlineplayer%
[[the] ids of] [all [of]] %offlineplayer%'s [ShopChest] shops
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
[the] [id of [the]] [ShopChest] shop at %location%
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
[the] buy price of [the] [ShopChest] shop [with id] %number%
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
[the] loc[ation] of [the] [ShopChest] shop [with id] %number%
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
[the] (product|item) of [the] [ShopChest] shop [with id] %number%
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
[the] sell price of [the] [ShopChest] shop [with id] %number%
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
[the] type of [the] [ShopChest] shop [with id] %number%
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
[the] (vendor|owner) of [the] [ShopChest] shop [with id] %number%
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