##### https://www.spigotmc.org/resources/lockettepro-uuid-support.20427/

<details>
<summary>Conditions</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Is User
`%player% is [a] [LockettePro] user of [the] %block%`    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Is Locked
`[the] %block% is (locked|protected) [by LockettePro]`    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Is Lockable
`[the] %block% is (lockable|able to be locked) [by LockettePro]`    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
</details>

<details>
<summary>Effects</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Create Sign   
`(put|place) [a] [LockettePro] sign on [the] %string% [block]face of [the] %block% with %player% as [the] owner`

Note: %string% must be north, south, east, or west (it will default to north if you put an invalid string)    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>

<details>
<summary>Expressions</summary>

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  
### Owner   
`[the] [LockettePro] owner of [the] %block%`  
`[the] %block%'s [LockettePro] owner`  

Note: It's possible for this to return the wrong player as the owner if there are 2 lock signs directly next to each other but otherwise it'll always be correct    

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 
</details>