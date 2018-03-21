##### https://www.spigotmc.org/resources/plotsquared.1177/
<details>
<summary>Events</summary>  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
### Plot Claim  
`on [PlotSquared] plot claim[ing]`

#### **Event values:**    
`event-string` - ID of plot    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
### Plot Delete  
`on [PlotSquared] plot (delet(e|ion)|remov(e|al))`

#### **Event values:**    
`event-string` - ID of plot    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>

<details>
<summary>Conditions</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### In Plot   
`%player% is in [a] [PlotSquared] plot`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>

<details>
<summary>Effects</summary>   

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Set Flag
`set [the] flag %string% to %boolean% in [the] [PlotSquared] plot [with id] %string%`    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Remove Flag
`remove [the] flag %string% from [the] [PlotSquared] plot [with id] %string%`    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
</details>

<details>
<summary>Expressions</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### All Plot IDs
`[the] IDs of [all] [the] [PlotSquared] plots`    

Note: IDs will be returned as a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### IDs of all Plots of Player
`[the] IDs of [all] [the] [PlotSquared] plots of %offlineplayer%`    
`[the] IDs of [all] %offlineplayer%'s [PlotSquared] plots`    

Note: IDs will be returned as a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### ID of Plot at Location
`[the] ID of [the] [PlotSquared] plot at %location%`  

Note: ID will be returned as a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Home Location of Plot
`[the] home loc[ation] of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Plot Owner
`[the] owner of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Plot Members
`[the] members of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Plot Biome
`[the] biome of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Plot Rating
`[the] [average] rating of [the] [PlotSquared] [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Trusted Players of Plot
`[the] trusted players of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Denied Players of Plot
`[the] denied players of [the] [PlotSquared] plot [with id] %string%`  

Note: The id must be a string in the form: "integer;integer;" i.e. "3;5"  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Border Blocks
`[the] border blocks at (height|y[-value]) %number% of [the] [PlotSquared] plot [with id] %string%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Plot Flags
`the] [set] flags of [the] [PlotSquared] plot [with id] %string%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Flag Value
`[the] value of [the] flag %string% in [the] [PlotSquared] plot [with id] %string%`  

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
</details>