##### https://www.spigotmc.org/resources/griefprevention.1884/

<details>
<summary>Events</summary>  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Claim Deletion  
`[on] [G[rief]P[revention]] claim delet(e|ion)`

#### **Event expressions:**    
`event-number` - The ID of the deleted claim  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Claim Expiration  
`[on] [G[rief]P[revention]] claim expir(e|ation)`

#### **Event expressions:**    
`event-number` - The ID of the expired claim  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Prevent Block from Breaking  
`[on] [G[rief]P[revention]] prevent block [from] break[ing]`

#### **Event expressions:**    
`event-player` - The player who tried to break  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Prevent PvP  
`[on] [G[rief]P[revention]] prevent pvp`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Protect Drops  
`[on] [G[rief]P[revention]] protect [death] drops`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### GriefPrevention Save Player  
`[on] [G[rief]P[revention]] save trapped player`

#### **Event expressions:**    
`event-player` - The trapped player    
`event-location` - The location the event-player is being sent to    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>

<details>
<summary>Effects</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### Delete Claim
`(delete|remove) the [G[rief]P[revention]] claim[s] [with id[s]] %numbers%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
</details>

<details>
<summary>Expressions</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### IDs of Claims
`[[the] ID[s] of] [all [of]] [the] [G[rief]P[revention]] (0¦(basic|normal) |1¦admin |2¦sub[(-| )]|3¦)claim[s] [(4¦at %location%|8¦of %offlineplayer%)]`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Owner of Claim
`[the] owner of [the] claim [with id] %number%`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Claim Type  
`[the] [claim] type of [G[rief]P[revention]] claim [with id] %number%`  

Note: This returns "basic", "admin", or "sub"    
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Claim Explosions  
`[the] explosion[s] status of [the] [G[rief]P[revention]] claim [with id] %number%`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Trusted Players  
`(0¦builder|1¦container|2¦access|3¦manager) trusted [players] (of|on) [G[rief]P[revention]] claim [with id] %number%`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Claim World
`[the] world of [G[rief]P[revention]] claim [with id] %number%`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Lesser Boundary Corner Location of Claim
`[the] lesser boundary corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with id] %number%`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Greater Boundary Corner Location of Claim
`[the] greater boundary corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with id] %number%` 

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Width of Claim
`[the] width of [the] [G[rief]P[revention]] claim [with id] %number%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### Height of claim
`[the] height of [the] [G[rief]P[revention]] claim [with id] %number%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Accrued Claim Blocks of Player
`%offlineplayer%'s [G[rief]P[revention]] accrued claim blocks`  
 
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Accrued Claim Block Limit of Player
`[the] [G[rief]P[revention]] claim block limit of %offlineplayer%`  
`%offlineplayer%'s [G[rief]P[revention]] claim block limit`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Remaining Claim Blocks of Player
`[the] remaining [G[rief]P[revention]] claim blocks of %offlineplayer%`  
`%offlineplayer%'s remaining [G[rief]P[revention]] claim blocks`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Bonus Claim Blocks of Player
`[the] bonus [G[rief]P[revention]] claim blocks of %offlineplayer%`  
`%offlineplayer%'s bonus [G[rief]P[revention]] claim blocks`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>