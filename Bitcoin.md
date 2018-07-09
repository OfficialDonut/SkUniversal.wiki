##### https://www.spigotmc.org/resources/bitcoin.52085/

## Summary
  * [Effects](#effects)
  * [Expressions](#expressions)
 
## Effects
 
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
open [the] bitcoin min(e|ing) (menu|interface) to %player%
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

## Expressions
 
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
[the] (amount|number) of bitcoins mined by %offlineplayer%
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
[the] bitcoin balance of %offlineplayer%
%offlineplayer%'s bitcoin balance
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
[the] (amount|number) of bitcoin [min(e|ing)] puzzles solved by %offlineplayer%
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
[the] top bitcoin players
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