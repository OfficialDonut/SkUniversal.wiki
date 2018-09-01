# Welcome to the SkUniversal wiki!

You can find the syntaxes for all events, conditions, effects, and expressions here.

Events:
	On AdvancedBan - Punishment:
		ID: advancedban_-_punishment
		Description:
			Called when a player is punished.

**Event Expressions:**
`[the] [AdvancedBan] punished player`
`[the] [AdvancedBan] punisher`
`[the] [AdvancedBan] punish[ment] type`
`[the] [AdvancedBan] punish[ment] reason`
`[the] [AdvancedBan] punish[ment] (length|duration)`
		Examples:
			on punishment:
				if punish type is "mute":
					broadcast "%punished player% has been muted by %punisher% for %punish duration% with reason %punish reason%!"
		Patterns:
			[on] [AdvancedBan] [player] punish[ment]
		Event values:
			none
		Cancellable: false
	On AdvancedSurvivalGames - Game End:
		ID: advancedsurvivalgames_-_game_end
		Description:
			Called when a game ends.
		Examples:
			on survival games game end:
				send "Congratulations!" to player #The winner
		Patterns:
			[on] [advanced] (survival games|sg) game (end|finish)
		Event values:
			event-player
		Cancellable: true
	On AdvancedSurvivalGames - Game Start:
		ID: advancedsurvivalgames_-_game_start
		Description:
			Called when a game starts.
		Patterns:
			[on] [advanced] (survival games|sg) game (start|begin)
		Event values:
			none
		Cancellable: true
	On AdvancedSurvivalGames - Item Purchase:
		ID: advancedsurvivalgames_-_item_purchase
		Description:
			Called when a player buys an item.
		Examples:
			on survival games item purchase:
				broadcast "%player% bought %event-item% for %event-number%!"
		Patterns:
			[on] [advanced] (survival games|sg) item purchase
		Event values:
			event-player
			event-itemstack
			event-number
		Cancellable: true
	On AdvancedSurvivalGames - Kit Purchase:
		ID: advancedsurvivalgames_-_kit_purchase
		Description:
			Called when a player buys a kit.
		Examples:
			on survival games kit purchase:
				broadcast "%player% bought a kit!"
		Patterns:
			[on] [advanced] (survival games|sg) kit purchase
		Event values:
			event-player
		Cancellable: true
	On AdvancedSurvivalGames - Player Death:
		ID: advancedsurvivalgames_-_player_death
		Description:
			Called when a player dies.

**Event Expressions:**
`[the] [advanced] (survival games|sg) victim`
`[the] [advanced] (survival games|sg) (attacker|killer)`
		Examples:
			on survival games player death:
				broadcast "%survival games victim% has killed by %survival games attacker%!"
		Patterns:
			[on] [advanced] (survival games|sg) [player] death
		Event values:
			none
		Cancellable: true
	On Autorank - Requirement Completion:
		ID: autorank_-_requirement_completion
		Description:
			Called when a player completes a requirement.
		Examples:
			on requirement complete:
			broadcast "%player% has completed %event-string% requirement!"
		Patterns:
			[on] [Autorank] requirement complet(e|ion)
		Event values:
			event-player
			event-string
		Cancellable: true
	On Cannons - Cannon Create:
		ID: cannons_-_cannon_create
		Description:
			Called when a cannon is created.
		Examples:
			on cannon creation:
				broadcast "%player% created a cannon!"
		Patterns:
			[on] cannon creat(e|ion)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On Cannons - Cannon Death:
		ID: cannons_-_cannon_death
		Description:
			Called when someone dies from a cannon.
		Examples:
			on death by cannon:
				broadcast "%event-entity% was killed by cannon!"
		Patterns:
			[on] (cannon death|death by cannon)
		Event values:
			event-offlineplayer
			event-livingentity
			event-string
		Cancellable: false
	On Cannons - Cannon Destroy:
		ID: cannons_-_cannon_destroy
		Description:
			Called when a cannon is destroyed.
		Examples:
			on cannon destroy:
				broadcast "%player% destroyed a cannon!"
		Patterns:
			[on] cannon destroy
		Event values:
			event-string
		Cancellable: false
	On Cannons - Cannon Fire:
		ID: cannons_-_cannon_fire
		Description:
			Called when a cannon shoots.
		Examples:
			on cannon shoot:
				broadcast "%player% shot a cannon!"
		Patterns:
			[on] cannon (fire|shoot)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On Cannons - Cannon Pre-Creation:
		ID: cannons_-_cannon_pre-creation
		Description:
			Called right before a cannon is created.
		Examples:
			on cannon pre-creation:
				broadcast "%player% is about to create a cannon!"
		Patterns:
			[on] cannon pre[-]creat(e|ion)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On Cannons - Cannon Use:
		ID: cannons_-_cannon_use
		Description:
			Called when a player interacts with a cannon.
		Examples:
			on cannon interaction:
				broadcast "%player% interacted with a cannon!"
		Patterns:
			[on] cannon (use|[inter]action)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On Cannons - Projectile Impact:
		ID: cannons_-_projectile_impact
		Description:
			Called when a cannon projectile lands.
		Examples:
			on cannon projectile impact:
				broadcast "A cannonball landed at %event-location%!"
		Patterns:
			[on] cannon projectile impact
		Event values:
			event-offlineplayer
			event-location
		Cancellable: false
	On CombatLog - Combat Log:
		ID: combatlog_-_combat_log
		Description:
			Called when a player combat logs.
		Examples:
			on tag:
				broadcast "%player% has combat logged!"
		Patterns:
			[on] [player] combat[ ]log
		Event values:
			event-player
		Cancellable: true
	On CombatLog - Tag:
		ID: combatlog_-_tag
		Description:
			Called when a player enters combat.**Event Expressions:**
`[the] [CombatLog] tagged [player]`
`[the] [CombatLog] tagger`

		Examples:
			on tag:
				broadcast "%player% is now in combat!"
		Patterns:
			[on] [CombatLog] [player] tag
		Event values:
			none
		Cancellable: true
	On CombatLog - Un-tag:
		ID: combatlog_-_un-tag
		Description:
			Called when a player leaves combat.
		Examples:
			on tag:
				broadcast "%player% is no longer in combat!"
		Patterns:
			[on] [CombatLog] [player] un[-]tag
		Event values:
			event-player
		Cancellable: true
	On GriefPrevention - Claim Deletion:
		ID: griefprevention_-_claim_deletion
		Description:
			Called when a claim is deleted.
		Examples:
			on claim deletion:
				broadcast "Claim %event-number% was deleted!"
		Patterns:
			[on] [G[rief]P[revention]] claim delet(e|ion)
		Event values:
			event-number
		Cancellable: false
	On GriefPrevention - Claim Expiration:
		ID: griefprevention_-_claim_expiration
		Description:
			Called when a claim expires.
		Examples:
			on claim expiration:
				broadcast "Claim %event-number% has expired!"
		Patterns:
			[on] [G[rief]P[revention]] claim expir(e|ation)
		Event values:
			event-number
		Cancellable: true
	On GriefPrevention - Prevent Block Break:
		ID: griefprevention_-_prevent_block_break
		Description:
			Called when a player tries to break a block.
		Examples:
			on prevent block from breaking:
				broadcast "%player% tried to grief!"
		Patterns:
			[on] [G[rief]P[revention]] prevent block [from] break[ing]
		Event values:
			event-player
		Cancellable: true
	On GriefPrevention - Prevent PvP:
		ID: griefprevention_-_prevent_pvp
		Description:
			Called when PvP is prevented.
		Examples:
			on prevent pvp:
				broadcast "No PvP allowed!"
		Patterns:
			[on] [G[rief]P[revention]] prevent pvp
		Event values:
			none
		Cancellable: true
	On GriefPrevention - Protect Drops:
		ID: griefprevention_-_protect_drops
		Description:
			Called when death drops are protected.
		Examples:
			on protect drops:
				broadcast "These drops are protected!"
		Patterns:
			[on] [G[rief]P[revention]] protect [death] drops
		Event values:
			none
		Cancellable: true
	On GriefPrevention - Save Trapped Player:
		ID: griefprevention_-_save_trapped_player
		Description:
			Called when a trapped player is saved.
		Examples:
			on save trapped player:
				broadcast "A player was saved from claim %event-number%!"
		Patterns:
			[on] [G[rief]P[revention]] save trapped player
		Event values:
			event-location
			event-number
		Cancellable: true
	On LuckPerms - Demote Event:
		ID: luckperms_-_demote_event
		Description:
			Called when a player is demoted.
		Examples:
			on luckperms demote:
				broadcast "%event-offlineplayer% was demoted from %event-string% to %luckperms group of player%!"
		Patterns:
			[on] [LuckPerm[s]] [player] demot(e|ion)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On LuckPerms - Group Change:
		ID: luckperms_-_group_change
		Description:
			Called when a player's group changes.
		Examples:
			on luckperms group change:
				broadcast "group of %event-offlineplayer% changed from %old group% to %new group%!"
		Patterns:
			[on] [LuckPerm[s]] [player] group change
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On LuckPerms - Promote Event:
		ID: luckperms_-_promote_event
		Description:
			Called when a player is promoted.
		Examples:
			on luckperms promote:
				broadcast "%event-offlineplayer% was promoted from %event-string% to %luckperms group of player%!"
		Patterns:
			[on] [LuckPerm[s]] [player] promot(e|ion)
		Event values:
			event-offlineplayer
			event-string
		Cancellable: false
	On PlayerPoints - Points Change:
		ID: playerpoints_-_points_change
		Description:
			Called when the points of a player changes.
		Examples:
			on player points change:
				broadcast "%event-player%'s points have changed by %event-number%!"
		Patterns:
			[on] [Player][ ]Point[s] [bal[ance]] chang(e|ing)
		Event values:
			event-offlineplayer
			event-number
		Cancellable: true
	On PlayerPoints - Points Reset:
		ID: playerpoints_-_points_reset
		Description:
			Called when the points of a player resets.
		Examples:
			on player points reset:
				broadcast "%event-player%'s points have been reset!"
		Patterns:
			[on] [Player][ ]Point[s] [bal[ance]] reset[ting]
		Event values:
			event-offlineplayer
			event-number
		Cancellable: true
	On PlotSquared - Enter Plot:
		ID: plotsquared_-_enter_plot
		Description:
			Called when a player enters a plot.
		Examples:
			on plot enter:
				broadcast "%player% has entered plot %event-string%!"
		Patterns:
			[on] [PlotSquared] plot enter[ing]
			[on] [PlotSquared] enter[ing] plot
		Event values:
			event-world
			event-player
			event-string
		Cancellable: false
	On PlotSquared - Leave Plot:
		ID: plotsquared_-_leave_plot
		Description:
			Called when a player enters a plot.
		Examples:
			on plot enter:
				broadcast "%player% has entered plot %event-string%!"
		Patterns:
			[on] [PlotSquared] plot (exit[ing]|leav(e|ing))
			[on] [PlotSquared] (exit[ing]|leav(e|ing)) plot
		Event values:
			event-world
			event-player
			event-string
		Cancellable: false
	On PlotSquared - Plot Claim:
		ID: plotsquared_-_plot_claim
		Description:
			Called when a plot is claimed.
		Examples:
			on plot claim:
				broadcast "Plot %event-string% was claimed!"
		Patterns:
			[on] [PlotSquared] plot claim[ing]
		Event values:
			event-world
			event-player
			event-string
		Cancellable: true
	On PlotSquared - Plot Delete:
		ID: plotsquared_-_plot_delete
		Description:
			Called when a plot is deleted.
		Examples:
			on plot delete:
				broadcast "Plot %event-string% was deleted!"
		Patterns:
			[on] [PlotSquared] plot (delet(e|ion)|remov(e|al))
		Event values:
			event-string
		Cancellable: false
	On PrisonMine - Mine Reset Finish:
		ID: prisonmine_-_mine_reset_finish
		Description:
			Called when a mine is done resetting.
		Examples:
			on mine reset finish:
				send "Mine %event-string% is done resetting"
		Patterns:
			[on] [PrisonMines] mine reset (finish|end|complete)
		Event values:
			event-string
		Cancellable: false
	On PrisonMine - Mine Reset Start:
		ID: prisonmine_-_mine_reset_start
		Description:
			Called when a mine begins to reset.
		Examples:
			on mine reste begin:
				send "Mine %event-string% is resetting!"
		Patterns:
			[on] [PrisonMines] mine reset (begin|start)
		Event values:
			event-string
		Cancellable: true
	On ShopChest - Shop Creation:
		ID: shopchest_-_shop_creation
		Description:
			Called when a shop is created.
		Examples:
			on shop creation:
				broadcast "%player% created a shop!"
		Patterns:
			[on] [ShopChest] shop creat(e|ion)
		Event values:
			event-player
			event-integer
		Cancellable: true
	On ShopChest - Shop Removal:
		ID: shopchest_-_shop_removal
		Description:
			Called when a shop is removed.
		Examples:
			on shop removal:
				broadcast "%player% removed a shop!"
		Patterns:
			[on] [ShopChest] shop remov(e|al)
		Event values:
			event-integer
		Cancellable: true
	On ShopChest - Transaction:
		ID: shopchest_-_transaction
		Description:
			Called when a player buys/sells something from a shop.
		Examples:
			on shop transaction:
				broadcast "%player% used a shop!"
		Patterns:
			[on] [ShopChest] shop transaction
		Event values:
			event-player
			event-string
			event-integer
		Cancellable: true
	On Shopkeepers - Create:
		ID: shopkeepers_-_create
		Description:
			Called when a shopkeeper is created.
		Examples:
			on shopkeeper creation:
				send "%player% created a shopkeeper at %event-location%!"
		Patterns:
			[on] [shop]keeper creat(e|ion)
		Event values:
			event-location
			event-player
		Cancellable: true
	On Shopkeepers - Delete:
		ID: shopkeepers_-_delete
		Description:
			Called when a shopkeeper is deleted.
		Examples:
			on shopkeeper deletion:
				send "%player% deleted the shopkeeper at %event-location%!"
		Patterns:
			[on] [shop]keeper (delet(e|ion)|remov(e|al))
		Event values:
			event-location
			event-player
			event-string
			event-integer
		Cancellable: true
	On Shopkeepers - Trade Complete:
		ID: shopkeepers_-_trade_complete
		Description:
			Called when a shopkeeper trade is completed.
		Examples:
			on shopkeeper trade completion:
				send "%player% traded the shopkeeper named %event-string% for %event-item%!"
		Patterns:
			[on] [shop]keeper trad(e|ing) complet(e|ion)
		Event values:
			event-player
			event-string
			event-itemstack
			event-integer
		Cancellable: true
	On SkyWars (CookLoco) - Player Death:
		ID: skywars_(cookloco)_-_player_death
		Description:
			Called when a player dies while playing skywars.

**Event Expressions:**
`[the] skywars (attacker|killer)`
`[the] skywars victim`
		Examples:
			on skywars death:
				broadcast "%the skywars killer% killed %the skywars victim%!"
		Patterns:
			[on] SkyWars [player] death
		Event values:
			event-string
		Cancellable: false
	On SkyWars (CookLoco) - Player Join:
		ID: skywars_(cookloco)_-_player_join
		Description:
			Called when a player joins an arena.
		Examples:
			on skywars arena join:
				broadcast "%player% joined arena %event-string%!"
		Patterns:
			[on] SkyWars [arena] join
		Event values:
			event-player
			event-string
		Cancellable: false
	On SkyWars (CookLoco) - Player Leave:
		ID: skywars_(cookloco)_-_player_leave
		Description:
			Called when a player leaves an arena.
		Examples:
			on skywars arena leave:
				broadcast "%player% left arena %event-string%!"
		Patterns:
			[on] SkyWars [arena] leave
		Event values:
			event-player
			event-string
		Cancellable: false
	On SkyWars (Daboross) - Game End:
		ID: skywars_(daboross)_-_game_end
		Description:
			Called when a game ends.

**Event Expressions:**
`[the] (last|alive|remaining) players [in [the] [SkyWars] game]`
		Examples:
			on skywars game end:
				broadcast "Arena %event-string% has ended!"
		Patterns:
			[on] SkyWars game (end|stop)
		Event values:
			event-string
		Cancellable: false
	On SkyWars (Daboross) - Game Start:
		ID: skywars_(daboross)_-_game_start
		Description:
			Called when a game starts.

**Event Expressions:**
`[the] start[ing] players [in [the] [SkyWars] game]`
		Examples:
			on skywars game start:
				broadcast "Arena %event-string% is starting!"
		Patterns:
			[on] SkyWars game (start|begin)
		Event values:
			none
		Cancellable: false
	On SkyWars (Daboross) - Leave Queue:
		ID: skywars_(daboross)_-_leave_queue
		Description:
			Called when a player leaves a game queue.
		Examples:
			on skywars leave queue:
				broadcast "%player% left the queue!"
		Patterns:
			[on] SkyWars [game] leave queue
		Event values:
			event-world
			event-player
		Cancellable: false
	On Slimefun - Research Unlock:
		ID: slimefun_-_research_unlock
		Description:
			Called when a player unlocks a Slimefun research.
		Examples:
			on research unlock:
				send "You unlocked research!"
		Patterns:
			[on] [Slimefun] research unlock[ing]
			[on] [Slimefun] unlock[ing] research
		Event values:
			event-player
			event-number
		Cancellable: true
Conditions:
	AdvancedBan - Is Banned:
		ID: CondBanned
		Description:
			Checks if a player is banned.
		Examples:
			if the player is banned:
		Patterns:
			%offlineplayer% is banned [by AdvancedBan]
			%offlineplayer% is(n't| not) banned [by AdvancedBan]
	AdvancedBan - Is Muted:
		ID: CondMuted
		Description:
			Checks if a player is muted.
		Examples:
			if the player is muted:
		Patterns:
			%offlineplayer% is muted [by AdvancedBan]
			%offlineplayer% is(n't| not) muted [by AdvancedBan]
	AdvancedSurvivalGames - Has Teammate:
		ID: CondTeam
		Description:
			Checks if a player has a teammate.
		Examples:
			if the player has a survival games team:
		Patterns:
			%offlineplayer% has [a[n]] [[advanced] (survival games|sg)] team[mate]
			%offlineplayer% does(n't| not) have [a[n]] [[advanced] (survival games|sg)] team[mate]
	AdvancedSurvivalGames - Is Spectating:
		ID: CondSpectator
		Description:
			Checks if a player is spectating a game.
		Examples:
			if the player spectating survival games:
		Patterns:
			%offlineplayer% is spectating [[advanced] (survival games|sg)]
			%offlineplayer% is [a[n]] [[advanced] (survival games|sg)] spectator
			%offlineplayer% is(n't| not) spectating [[advanced] (survival games|sg)]
			%offlineplayer% is(n't| not) [a[n]] [[advanced] (survival games|sg)] spectator
	Bedwars - Game Exists:
		ID: CondGameExists
		Description:
			Checks if a Bedwars game with given name exists.
		Examples:
			if bedwars game text-argument exists:
		Patterns:
			[a] [Bedwars] game [(named|with name)] %string% exists
			[a] [Bedwars] game [(named|with name)] %string% does(n't| not) exist
	Bedwars - Is Game Running:
		ID: CondGameRunning
		Description:
			Checks if a Bedwars game is running.
		Examples:
			if bedwars game text-argument running:
		Patterns:
			[the] [Bedwars] game [(named|with name)] %string% is [currently] (running|active)
			[the] [Bedwars] game [(named|with name)] %string% is(n't| not) [currently] (running|active)
	Bedwars - Is Game Startable:
		ID: CondGameStartable
		Description:
			Checks if a game is able to start.
		Examples:
			if bedwars game "Game1" is startable:
		Patterns:
			[the] [Bedwars] game [(named|with name)] %string% is (startable|able to start)
			[the] [Bedwars] game [(named|with name)] %string% can be started
			[the] [Bedwars] game [(named|with name)] %string% is(n't| not) (startable|able to start)
			[the] [Bedwars] game [(named|with name)] %string% can('t|not) be started
	Bedwars - Is Playing:
		ID: CondInGame
		Description:
			Checks if a player is in a Bedwars game.
		Examples:
			if {_player} is playing in a Bedwars game:
		Patterns:
			%player% is [currently] [playing] in [a] [Bedwars] game
			%player% is(n't| not) [currently] [playing] in [a] [Bedwars] game
	Bedwars - Is Spectating:
		ID: CondSpectatingBedwars
		Description:
			Checks if a player is spectating a Bedwars game.
		Examples:
			if loop-player is spectating Bedwars:
		Patterns:
			%player% is spectating [Bedwars]
			%player% is [a] [Bedwars] spectator
			%player% is(n't| not) spectating [Bedwars]
			%player% is(n't| not) [a] [Bedwars] spectator
	Cannons - Is Cannon Clean:
		ID: CondClean
		Description:
			Checks if a cannon is clean.
		Examples:
			if the cannon with id (id of cannon at player) is clean:
		Patterns:
			[the] cannon [with ID] %string% is clean[ed]
			[the] cannon [with ID] %string% is(n't| not) clean[ed]
	Cannons - Is Cannon Overheated:
		ID: CondOverheated
		Description:
			Checks if a cannon is overheated.
		Examples:
			if the cannon with id (id of cannon at player) is overheated:
		Patterns:
			[the] cannon [with ID] %string% is overheated
			[the] cannon [with ID] %string% is(n't| not) overheated
	Cannons - Is Cannon Ready to Fire:
		ID: CondReadyToFire
		Description:
			Checks if a cannon is ready to fire.
		Examples:
			if the cannon with id (id of cannon at player) is ready to fire:
		Patterns:
			[the] cannon [with ID] %string% is ready to (fire|be fired)
			[the] cannon [with ID] %string% is(n't| not) ready to (fire|be fired)
	Cannons - Is Projectile Loaded:
		ID: CondProjectileLoaded
		Description:
			Checks if a projectile is loaded in a cannon.
		Examples:
			if a projectile is loaded in the cannon with id (id of cannon at player):
		Patterns:
			[a] projectile is loaded in [the] cannon [with ID] %string%
			[the] cannon [with ID] %string% is loaded
			[a] projectile is(n't| not) loaded in [the] cannon [with ID] %string%
			[the] cannon [with ID] %string% is(n't| not) loaded
	Cannons - Is Projectile Pushed:
		ID: CondProjectilePushed
		Description:
			Checks if the projectile in a cannon has been pushed.
		Examples:
			if projectile in the cannon with id (id of cannon at player) is pushed:
		Patterns:
			[the] projectile in [the] cannon [with ID] %string% (is|has been) pushed
			[the] projectile in [the] cannon [with ID] %string% (is(n't| not)|has(n't| not) been) pushed
	CombatLog - Is Tagged:
		ID: CondTagged
		Description:
			Checks if a player is combat tagged.
		Examples:
			if %player% is tagged:
		Patterns:
			%player% is [currently] [CombatLog] tagged
			%player% is(n't| not) [currently] [CombatLog] tagged
	LWC - Is Block Protectable:
		ID: CondProtectable
		Description:
			Checks if a block is protectable.
		Examples:
			if the clicked block is protectable:
		Patterns:
			%block% is (lockable|protectable) [by LWC]
			%block% is(n't| not) (lockable|protectable) [by LWC]
	LWC - Is Block Protected:
		ID: CondProtected
		Description:
			Checks if a block is protected.
		Examples:
			if clicked block is protected:
		Patterns:
			%block% is (locked|protected) [by LWC]
			%block% is(n't| not) (locked|protected) [by LWC]
	LWC - Player Access:
		ID: CondAccess
		Description:
			Checks if a player has access to a block.
		Examples:
			if player has access to the clicked block:
		Patterns:
			%player% (has access to|can access) [LWC] [(locked|protected)] %block%
			%player% (does(n't| not) have access to|can('t|not) access) [LWC] [(locked|protected)] %block%
	Lockette - Is Locked:
		ID: CondLockedByLockette
		Description:
			Checks if a block is locked.
		Examples:
			if the clicked block is locked:
		Patterns:
			%block% is (locked|protected) [by Lockette]
			%block% is(n't| not) (locked|protected) [by Lockette]
	LockettePro - Is Block Lockable:
		ID: CondLockable
		Description:
			Checks if a block is lockable.
		Examples:
			if the clicked block is lockable:
		Patterns:
			%block% is (lockable|(able to|can) be locked) [by LockettePro]
			%block% is(n't| not) (lockable|(able to|can) be locked) [by LockettePro]
	LockettePro - Is Block Locked:
		ID: CondLockedByLockettePro
		Description:
			Checks if a block is locked.
		Examples:
			if the clicked block is locked:
		Patterns:
			%block% is (locked|protected) [by LockettePro]
			%block% is(n't| not) (locked|protected) [by LockettePro]
	LockettePro - Is User:
		ID: CondUser
		Description:
			Checks if a player can use a locked block.
		Examples:
			if player is user of clicked block:
		Patterns:
			%player% is [a] [LockettePro] user of %block%
			%player% is(n't| not) [a] [LockettePro] user of %block%
	Parties - Is Player in Party:
		ID: CondInParty
		Description:
			Checks if a player is in a party.
		Examples:
			if player is in a party:
		Patterns:
			%offlineplayer% is in [a] party
			%offlineplayer% is(n't| not) in [a] party
	Parties - Party Exists:
		ID: CondPartyExists
		Description:
			Checks if a party exists.
		Examples:
			if party named "cool" exists:
		Patterns:
			[a] party [(named|with name)] %string% exists
			[a] party [(named|with name)] %string% does(n't| not) exists
	PlotSquared - Is Player in Plot:
		ID: CondInPlot
		Description:
			Checks if a player is in a plot.
		Examples:
			if player is in a plot:
		Patterns:
			%player% is [currently] in [a] [PlotSquared] plot
			%player% is(n't| not) [currently] in [a] [PlotSquared] plot
	PrisonMines - Has Teleport Location:
		ID: CondTeleportLoc
		Description:
			Checks if a mine has a teleport location.
		Examples:
			if the mine with name "cool" has a teleport location:
		Patterns:
			[the] [PrisonMines] mine [(named|with name)] %string% has [a] (teleport|tp) loc[ation]
			[the] [PrisonMines] mine [(named|with name)] %string% does(n't| not) have [a] (teleport|tp) loc[ation]
	PrisonMines - Is Resetting:
		ID: CondResetting
		Description:
			Checks if a mine is currently resetting.
		Examples:
			if the mine with name "cool" is resetting:
		Patterns:
			[the] [PrisonMines] mine [(named|with name)] %string% is (resetting|being reset)
			[the] [PrisonMines] mine [(named|with name)] %string% is(n't| not) (resetting|being reset)
	Shopkeepers - Is Shopkeeper:
		ID: CondIsKeeper
		Description:
			Checks if an entity is a shopkeeper.
		Examples:
			if event-entity is a shopkeeper:
		Patterns:
			%entity% is [a] [shop]keeper
			%entity% is(n't| not) [a] [shop]keeper
	Shopkeepers - Shopkeeper Exists:
		ID: CondKeeperExists
		Description:
			Checks if a shopkeeper with a certain ID exists.
		Examples:
			if shopkeeper with id 1 exists:
		Patterns:
			[a] [shop]keeper [with ID] %integer% exists
			[a] [shop]keeper [with ID] %integer% does(n't| not) exist
	SkyWars (CookLoco) - Has Kit:
		ID: CondHasKit
		Description:
			Checks if a player has a kit.
		Examples:
			if player has a skywars kit:
		Patterns:
			%player% [currently] has [a] [SkyWars] kit
			%player% does(n't| not) [currently] have [a] [SkyWars] kit
	SkyWars (CookLoco) - Is Player in Arena:
		ID: CondInArena
		Description:
			Checks if a player is in an arena.
		Examples:
			if player is in a skywars arena:
		Patterns:
			%player% is [currently] in [a[n]] [SkyWars] arena
			%player% is(n't| not) [currently] in [a[n]] [SkyWars] arena
	SkyWars (CookLoco) - Is Spectating:
		ID: CondSpectating
		Description:
			Checks if a player is spectating.
		Examples:
			if player is spectating a skywars game:
		Patterns:
			%player% is [currently] spectating [a] SkyWars [game]
			%player% is [currently] [a] [SkyWars] spectator
			%player% is(n't| not) [currently] spectating [a] SkyWars [game]
			%player% is(n't| not) [currently] [a] [SkyWars] spectator
	SkyWars (Daboross) - Is Player in Queue:
		ID: CondInQueue
		Description:
			Checks if a player is in the game queue.
		Examples:
			if player is in the skywars game queue:
		Patterns:
			%player% is in [the] [SkyWars] [game] queue
			%player% is(n't| not) in [the] [SkyWars] [game] queue
	SkyWars (Daboross) - Is Queue Full:
		ID: CondQueueFull
		Description:
			Checks if the game queue is full.
		Examples:
			if the skywars game queue is full:
		Patterns:
			[the] [SkyWars] [game] queue is full
			[the] [SkyWars] [game] queue is(n't| not) full
	Slimefun - Has Unlocked Research:
		ID: CondHasResearch
		Description:
			Checks if a player has a research unlocked.
		Examples:
			if the player has unlocked the research with id 2048:
		Patterns:
			offlineplayer% has [unlocked] [the] [Slimefun] research [with ID] %integer%
			offlineplayer% has(n't| not) [unlocked] [the] [Slimefun] research [with ID] %integer%
Effects:
	Bedwars - Join Game:
		ID: EffJoinGame
		Description:
			Forces a player to join a Bedwars game.
		Examples:
			make player join bedwars game text-argument
		Patterns:
			make %player% join [the] [Bedwars] game [(named|with name)] %string%
			force %player% to join [the] [Bedwars] game [(named|with name)] %string%
	Bedwars - Leave Game:
		ID: EffLeaveGame
		Description:
			Forces a player to leave a Bedwars game.
		Examples:
			force player to leave bedwars game (player's bedwars game)
		Patterns:
			make %player% leave [the] [Bedwars] game [(named|with name)] %string%
			force %player% to leave [the] [Bedwars] game [(named|with name)] %string%
	Bedwars - Start Game:
		ID: EffStartGame
		Description:
			Starts a Bedwars game.
		Examples:
			start bedwars game (player's bedwars game)
		Patterns:
			start [the] [Bedwars] game [(named|with name)] %string%
	Bedwars - Stop Game:
		ID: EffEndGame
		Description:
			Stops a Bedwars game.
		Examples:
			stop bedwars game (player's bedwars game)
		Patterns:
			(end|stop) [the] [Bedwars] game [(named|with name)] %string%
	Bitcoin - Open Main Menu:
		ID: EffOpenBitcoinMenu
		Description:
			Opens the bitcoin menu to a player.
		Examples:
			open the bitcoin menu to player
		Patterns:
			open [the] bitcoin [main] menu to %player%
	Bitcoin - Open Mining Menu:
		ID: EffOpenBitcoinMining
		Description:
			Opens the bitcoin mining menu to a player.
		Examples:
			open the bitcoin mining menu to player
		Patterns:
			open [the] bitcoin min(e|ing) [(menu|interface)] to %player%
	Bitcoin - Value Fluctuate:
		ID: EffFluctuate
		Description:
			Makes the bitcoin value fluctuate.
		Examples:
			make the bitcoin value fluctuate
		Patterns:
			make [the] bitcoin value (fluctuate|change) [randomly]
	Cannons - Destroy Cannon:
		ID: EffDestroyCannon
		Description:
			Destroys a cannon.
		Examples:
			destroy cannon with id (id of cannon at player)
		Patterns:
			destroy [the] cannon [with ID] %string%[,] break[ing] blocks %boolean%[,] can explode %boolean%
	Cannons - Fire Cannon:
		ID: EffFireCannon
		Description:
			Fires a cannon.
		Examples:
			fire the cannon with id (id of cannon at player), auto load true, consume ammo true
		Patterns:
			fire [the] cannon [with ID] %string%[,] auto[ ]load %boolean%[,] (use|consume) amm(o|unition) %boolean%
	GriefPrevention - Delete Claim:
		ID: EffDeleteClaim
		Description:
			Deletes claim(s).
		Examples:
			delete claims with ids (ids of the claims at player)
		Patterns:
			(delete|remove) [the] [G[rief]P[revention]] claim[s] [with ID[s]] %numbers%
	LWC - Remove Protection:
		ID: EffRemoveProtection
		Description:
			Removes protection from a block.
		Examples:
			remove protection from clicked block
		Patterns:
			(remove|delete) [the] [LWC] (protection|lock) from %block%
	LockettePro - Lock Block:
		ID: EffLock
		Description:
			Locks a block by placing a sign on it.
		Examples:
			place a LockettePro sign on the north face of the clicked block with player as the owner
		Patterns:
			(put|place) [a] [LockettePro] sign on [the] %string% [block]face of %block% with owner %player%
	LuckPerms - Add Prefix:
		ID: EffAddPrefix
		Description:
			Adds prefix to player.
		Examples:
			add "[Owner]" with priority 100 to the prefixes of player
		Patterns:
			add %string% with [a] priority [of] %number% to [the] [LuckPerm[s]] prefixes of %player%
	LuckPerms - Add Suffix:
		ID: EffAddSuffix
		Description:
			Adds suffix to player.
		Examples:
			add "[Owner]" with priority 100 to the suffixes of player
		Patterns:
			add %string% with [a] priority [of] %number% to [the] [LuckPerm[s]] suffixes of %player%
	LuckPerms - Remove Prefix:
		ID: EffRemovePrefix
		Description:
			Removes prefix to player.
		Examples:
			remove "[Owner]" with priority 100 from the prefixes of player
		Patterns:
			remove %string% with [a] priority [of] %number% from [the] [LuckPerm[s]] prefixes of %player%
	LuckPerms - Remove Suffix:
		ID: EffRemoveSuffix
		Description:
			Removes suffix from player.
		Examples:
			remove "[Owner]" with priority 100 from the suffixes of player
		Patterns:
			remove %string% with [a] priority [of] %number% from [the] [LuckPerm[s]] suffixes of %player%
	MinePacks - Add Item:
		ID: EffAddItem
		Description:
			Adds item to backpack of player.
		Examples:
			add dirt to backpack of player
		Patterns:
			add %itemstack% to [the] (back|mine)pack of %player%
			add %itemstack% to %player%'s (back|mine)pack
	MinePacks - Open Backpack:
		ID: EffOpenBackpack
		Description:
			Open backpack to player.
		Examples:
			open editable false backpack of player to player
		Patterns:
			open [an] editable %boolean% (back|mine)pack of %player% to %player%
			open editable %boolean% %player%'s (back|mine)pack to %player%
	MinePacks - Remove Item:
		ID: EffRemoveItem
		Description:
			Removes item from backpack of player.
		Examples:
			remove dirt from backpack of player
		Patterns:
			(remove|delete) %itemstack% from [the] (back|mine)pack of %player%
			(remove|delete) %itemstack% from %player%'s (back|mine)pack
	Parties - Add Player to Party:
		ID: EffAddToParty
		Description:
			Adds a player to a party.
		Examples:
			add player to the party named "cool"
		Patterns:
			add %player% to [the] party [(named|with name)] %string%
	Parties - Create Party:
		ID: EffCreateParty
		Description:
			Creates a party.
		Examples:
			create party named "cool" with leader player
		Patterns:
			(create|make) [a] party [(named|with name)] %string% with leader %player%
	Parties - Remove Party:
		ID: EffRemoveParty
		Description:
			Removes a party.
		Examples:
			remove the party named "cool"
		Patterns:
			(delete|remove) [the] party [(named|with name)] %string%
	PlotSquared - Remove Flag:
		ID: EffRemoveFlag
		Description:
			Removes flag from plot.
		Examples:
			remove flag "player-interact" from the plot with id (id of plot at player)
		Patterns:
			remove [the] flag %string% from [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Set Flag:
		ID: EffSetFlag
		Description:
			Sets flag in a plot.
		Examples:
			set flag "player-interact" to true in the plot with id (id of plot at player)
		Patterns:
			set [the] flag %string% to %boolean% (in|for) [the] [PlotSquared] plot [with ID] %string%
	PrisonMines - Reset Mine:
		ID: EffReset
		Description:
			Resets a mine.
		Examples:
			reset the mine named "cool"
		Patterns:
			reset [the] [PrisonMines] mine [(named|with name)] %string%
	Shopkeepers - Delete Shopkeeper:
		ID: EffDeleteKeeper
		Description:
			Delete a shopkeeper.
		Examples:
			delete the shopkeeper named {shopkeepers::%player%}
		Patterns:
			(delete|remove) [the] [shop]keeper [with ID] %integer%
	SkyWars (Daboross) - Add Player to Queue:
		ID: EffAddToQueue
		Description:
			Adds a player to the game queue.
		Examples:
			add player to the skywars game queue
		Patterns:
			add %player% to [the] [SkyWars] [game] queue
	SkyWars (Daboross) - Remove Player from Queue:
		ID: EffRemoveFromQueue
		Description:
			Removes a player from the game queue.
		Examples:
			remove player from the skywars game queue
		Patterns:
			remove %player% from [the] [SkyWars] [game] queue
	Slimefun - Add Research:
		ID: EffAddResearch
		Description:
			Adds Slimefun research to an item.
		Examples:
			add the slimefun research with id 2048 to the slimefun item named  "COOL_DIRT"
		Patterns:
			add [the] [Slimefun] research [with ID] %integer% to [the] [Slimefun] [item] [(named|with name)] %string%
	Slimefun - Create Category:
		ID: EffCreateCategory
		Description:
			Creates Slimefun category (it will not show up in the guide unless you create at least 1 item for it)
		Examples:
			create slimefun category named "Cool Stuff" with menu item dirt named "Cool Stuff" with priority 0
		Patterns:
			create [a] [new] [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer%
	Slimefun - Create Item:
		ID: EffCreateItem
		Description:
			Creates Slimefun item - Categories: https://pastebin.com/HF63gBBj | Recipe Types: https://pastebin.com/G5thupbG
		Examples:
			set {_recipe::*} to dirt, dirt, dirt, dirt, dirt, dirt, dirt, dirt, and dirt
create slimefun item dirt named "Cool Dirt" with lore "Not your ordinary dirt!" with id "COOL_DIRT" in category "RESOURCES" with recipe {_recipe::*} with recipe type "ENHANCED_CRAFTING_TABLE"
		Patterns:
			create [a] [new] [Slimefun] item %itemstack% with id %string% in category %string% with recipe %itemstacks% with recipe type %string%
	Slimefun - Create Locked Category:
		ID: EffCreateLockedCategory
		Description:
			Creates Slimefun locked category (it will not show up in the guide unless you create at least 1 item for it)
		Examples:
			create locked slimefun category named "Locked Cool Stuff" with menu item dirt named "Locked Cool Stuff" with priority 0 with required categories "RESOURCES"
		Patterns:
			create [a] [new] locked [Slimefun] category [(named|with name)] %string% with [menu] item %itemstack% with (level|priority) %integer% with required categor(y|ies) %strings%
	Slimefun - Create Research:
		ID: EffCreateResearch
		Description:
			Creates Slimefun research.
		Examples:
			create new slimefun research with id 2048 with name "Cool Dirt Research" with level 25
		Patterns:
			create [a] [new] [Slimefun] research [with ID] %integer% (named|with name) %string% with (cost|level) %integer%
	Slimefun - Lock Research:
		ID: EffLockResearch
		Description:
			Locks Slimefun research.
		Examples:
			lock the slimefun research with id 2048 for player
		Patterns:
			lock [the] [Slimefun] research [with ID] %integer% for %player%
	Slimefun - Unlock Research:
		ID: EffUnlockResearch
		Description:
			Unlocks Slimefun research.
		Examples:
			unlock the slimefun research with id 2048 for player
		Patterns:
			unlock [the] [Slimefun] research [with ID] %integer% for %player%
Expressions:
	AdvancedBan - Ban Reason:
		ID: ExprBanReason
		Description:
			Returns the ban reason of a player.
		Examples:
			send "%{_player}% was banned with reason %ban reason of {_player}%."
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] ban reason of %offlineplayer%
			%offlineplayer%'s [AdvancedBan] ban reason
	AdvancedBan - Banner:
		ID: ExprBanner
		Description:
			Returns the banner of a player.
		Examples:
			send "%{_player}% was banned by %banner of {_player}%."
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] banner of %offlineplayer%
			%offlineplayer%'s [AdvancedBan] banner
	AdvancedBan - Mute Reason:
		ID: ExprMuteReason
		Description:
			Returns the mute reason of a player.
		Examples:
			send "Your mute reason is %mute reason of player%."
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] mute reason of %offlineplayer%
			%offlineplayer%'s [AdvancedBan] mute reason
	AdvancedBan - Mute Time:
		ID: ExprMuteTime
		Description:
			Returns the mute time of a player.
		Examples:
			send "You can continue talking after %remaining mute time of player%."
		Return type: Text
		Changers:
			none
		Patterns:
			[the] remaining [AdvancedBan] mute time of %offlineplayer%
			%offlineplayer%'s remaining [AdvancedBan] mute time
	AdvancedBan - Muter:
		ID: ExprMuter
		Description:
			Returns the muter of a player.
		Examples:
			send "You are muted by %muter of player%."
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] muter of %offlineplayer%
			%offlineplayer%'s [AdvancedBan] muter
	AdvancedBan - Punish Duration:
		ID: ExprPunishmentLength
		Description:
			Returns the punish duration on Punishment event.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] punish[ment] (length|duration)
	AdvancedBan - Punished Player:
		ID: ExprPunishedPlayer
		Description:
			Returns the punished player on Punishment event.
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] punished player
	AdvancedBan - Punisher:
		ID: ExprPunisher
		Description:
			Returns the punisher on Punishment event.
**Note:** Return type of this expression is string because the punisher can be console.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] punisher
	AdvancedBan - Punishment Reason:
		ID: ExprPunishReason
		Description:
			Returns the punish reason on Punishment event.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] punish[ment] reason
	AdvancedBan - Punishment Type:
		ID: ExprPunishmentType
		Description:
			Returns the punish type on Punishment event.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [AdvancedBan] punish[ment] type
	AdvancedBan - Punishments:
		ID: ExprPunishments
		Description:
			Returns the active punishments of a player.
		Examples:
			send "Your punishments: %active punishments of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [(current|active)] [AdvancedBan] punishments of %offlineplayer%
			[all of] %offlineplayer%'s [(current|active)] [AdvancedBan] punishments
	AdvancedBan - Remaining Ban Time:
		ID: ExprBanTime
		Description:
			Returns the remaining ban time of a player.
		Examples:
			send "You will get unbanned %remaining ban time of player% later!"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] remaining [AdvancedBan] ban time of %offlineplayer%
			%offlineplayer%'s remaining [AdvancedBan] ban time
	AdvancedBan - Warn Number:
		ID: ExprWarns
		Description:
			Returns number of the warns of a player.
		Examples:
			send "You have %warns of player% warns!"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [(number|amount) of] [AdvancedBan] warns of %offlineplayer%
			%offlineplayer%'s [(number|amount) of] [AdvancedBan] warns
	AdvancedSurvivalGames - Alive Players:
		ID: ExprAlivePlayers
		Description:
			Returns list of the alive players.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] [[advanced] (survival games|sg)] (alive|living) players
	AdvancedSurvivalGames - Attacker:
		ID: ExprSGAttacker
		Description:
			Returns the attacker on SG Player Death event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] [[advanced] (survival games|sg)] (attacker|killer)
	AdvancedSurvivalGames - Bounty:
		ID: ExprBounty
		Description:
			Returns the bounty of a player.
		Examples:
			send "Your bounty: %survival games bounty of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [[advanced] (survival games|sg)] bounty of %offlineplayer%
			%offlineplayer%'s [[advanced] (survival games|sg)] bounty
	AdvancedSurvivalGames - Current Arena:
		ID: ExprCurrentArena
		Description:
			Returns the current playing arena name.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] current [[advanced] (survival games|sg)] arena
	AdvancedSurvivalGames - Current Stage:
		ID: ExprStage
		Description:
			Returns the current stage name.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [current] [[advanced] (survival games|sg)] stage
	AdvancedSurvivalGames - Current World:
		ID: ExprCurrentWorld
		Description:
			Returns the current playing arena world name.
		Return type: World
		Changers:
			none
		Patterns:
			[the] current [[advanced] (survival games|sg)] world
	AdvancedSurvivalGames - Spectators:
		ID: ExprSpectators
		Description:
			Returns list of all game spectators.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] [[advanced] (survival games|sg)] spectators
	AdvancedSurvivalGames - Teammate:
		ID: ExprTeammate
		Description:
			Returns the teammate of a player.
		Examples:
			send "Your teammate is %survival games teammate of player%"!
		Return type: Player
		Changers:
			set
		Patterns:
			[the] [[advanced] (survival games|sg)] teammate of %offlineplayer%
			%offlineplayer%'s [[advanced] (survival games|sg)] teammate
	AdvancedSurvivalGames - Top Players:
		ID: ExprTopPlayers
		Description:
			Returns names of the top players.
		Examples:
			loop survival games top players:
			add 1 to {_number}
			send "%{_number}% - %loop-value%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] (top|best) [[advanced] (survival games|sg)] players
	AdvancedSurvivalGames - Victim:
		ID: ExprSGVictim
		Description:
			Returns the victim on SG Player Death event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] [[advanced] (survival games|sg)] victim
	Autorank - All Requirements:
		ID: ExprAllRequirements
		Description:
			Returns list of all requirements of player.
		Examples:
			send "All of your requirements: %requirements of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [Autorank] (requirements|reqs) of %player%
			[all of] %player%'s [Autorank] (requirements|reqs)
	Autorank - Completed Paths:
		ID: ExprCompletedPaths
		Description:
			Returns list of the completed paths of a player.
		Examples:
			send "You have completed these paths: %completed paths of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] (completed|finished) [Autorank] paths of %player%
			[all of] %player%'s (completed|finished) [Autorank] paths
	Autorank - Completed Requirements:
		ID: ExprCompletedReqs
		Description:
			Returns list of completed requirements of player.
		Examples:
			send "Requirements you have completed: %completed requirements of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] (completed|finished) [Autorank] (requirements|reqs) of %player%
			[all of] %player%'s (completed|finished) [Autorank] (requirements|reqs)
	Autorank - Current Path:
		ID: ExprCurrentPath
		Description:
			Returns the current path of a player.
		Examples:
			send "Your current path: %current path of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [(current|active)] [Autorank] path of %player%
			%player%'s [(current|active)] [Autorank] path
	Autorank - Eligible Paths:
		ID: ExprEligiblePaths
		Description:
			Returns list of the eligible paths of a player.
		Examples:
			send "Your eligible paths: %eligible paths of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] (eligible|available) [Autorank] paths of %player%
			[all of] %player%'s (eligible|available) [Autorank] paths
	Autorank - Failed Requirements:
		ID: ExprFailedReqs
		Description:
			Returns list of the failed requirements of a player.
		Examples:
			send "Your failed requirements: %failed requirements of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] failed [Autorank] (requirements|reqs) of %player%
			[all of] %player%'s failed [Autorank] (requirements|reqs)
	Autorank - Global Play Time:
		ID: ExprGlobalTime
		Description:
			Returns the global play time of a player in minutes.
		Examples:
			send "Your global play time: %global play time of player% minutes"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] global [Autorank] [play[ ]]time of %player%
			%player%'s global [Autorank] [play[ ]]time
	Autorank - Local Play Time:
		ID: ExprLocalTime
		Description:
			Returns the local play time of a player in minutes.
		Examples:
			send "Your local play time: %local play time of player% minutes"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] local [Autorank] [play[ ]]time of %player%
			%player%'s local [Autorank] [play[ ]]time
	Bedwars - Existing Games:
		ID: ExprGames
		Description:
			Returns a list of all Bedwars games.
		Examples:
			loop all existing bedwars games:
				stop bedwars game loop-value
		Return type: Text
		Changers:
			none
		Patterns:
			[[the] names of] [(all [[of] the]|the)] [existing] [Bedwars] games
	Bedwars - Game of Player:
		ID: ExprGameOfPlayer
		Description:
			Returns the current game of a player.
		Examples:
			send "Your current game is %player's bedwars game%."
		Return type: Text
		Changers:
			none
		Patterns:
			[[the] name of] [the] [Bedwars] game of %player%
			[[the] name of] %player%'s [Bedwars] game
	Bedwars - Players in Game:
		ID: ExprPlayers
		Description:
			Returns a list of all players in a Bedwars game.
		Examples:
			loop players in bedwars game {_game}:
				force loop-player to leave bedwars game {_game}
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] players in [the] [Bedwars] game [(named|with name)] %string%
	Bitcoin - Amount In Bank:
		ID: ExprAmountInBank
		Description:
			Returns the amount of bitcoins in the bank.
		Examples:
			send "%the amount of bitcoins in the bank%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] (amount|number) of bitcoins in [the] bank
	Bitcoin - Amount In Circulation:
		ID: ExprAmountInCirculation
		Description:
			Returns the amount of bitcoins in circulation.
		Examples:
			send "%the amount of bitcoins in circulation%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [total] (amount|number) of bitcoins [in circulation]
	Bitcoin - Amount Mined:
		ID: ExprBitcoinsMined
		Description:
			Returns the amount of bitcoins mined by a player.
		Examples:
			send "%the amount of bitcoins mined by player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [(amount|number) of] bitcoins mined by %offlineplayer%
	Bitcoin - Balance of Player:
		ID: ExprBitcoinBalance
		Description:
			Returns the bitcoin balance of a player.
		Examples:
			send "%the bitcoin balance of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] bitcoin bal[ance] of %offlineplayer%
			%offlineplayer%'s bitcoin bal[ance]
	Bitcoin - Circulation Limit:
		ID: ExprCirculationLimit
		Description:
			Returns the bitcoin circulation limit.
		Examples:
			send "%the bitcoin circulation limit%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] bitcoin circulation limit
	Bitcoin - Exchange Currency Symbol:
		ID: ExprExchangeCurrencySymbol
		Description:
			Returns the exchange currency symbol (e.g. $).
		Examples:
			send "the value of 1 bitcoin is: %bitcoin exchange currency symbol%%bitcoin value%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [bitcoin] exchange currency symbol
	Bitcoin - Mining Puzzles Solved:
		ID: ExprBitcoinPuzzlesSolved
		Description:
			Returns the amount of bitcoin mining puzzles solved by a player.
		Examples:
			send "%the amount of bitcoin puzzles solved by player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [(amount|number) of] [bitcoin] [min(e|ing)] puzzles solved by %offlineplayer%
	Bitcoin - Top Players:
		ID: ExprBitcoinTopPlayers
		Description:
			Returns the players in order of highest balance.
		Examples:
			send "%the top bitcoin players%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] top bitcoin [bal[ance] players
	Bitcoin - Value:
		ID: ExprBitcoinValue
		Description:
			Returns the current bitcoin value.
		Examples:
			send "%the current bitcoin value%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [current] bitcoin (value|worth)
	Cannons - All Cannon IDs:
		ID: ExprAllCannonIDs
		Description:
			Returns the IDs of all cannons.
		Examples:
			send "%the IDs of all cannons%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)]] [IDs of all] cannons
	Cannons - Cannon Design:
		ID: ExprCannonDesign
		Description:
			Returns the design of a cannon.
		Examples:
			send "%the design of the cannon with id (id of cannon at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] design [type] [name] of [the] cannon [with ID] %string%
	Cannons - Cannon Fuse:
		ID: ExprCannonFuse
		Description:
			Returns the fuse length of a cannon.
		Examples:
			send "%fuse length of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] fuse [length] of [the] cannon [with ID] %string%
	Cannons - Cannon IDs in Sphere:
		ID: ExprCannonIDsInSphere
		Description:
			Returns the IDs of all cannons in a sphere.
		Examples:
			send "%the IDs of the cannons within the sphere centered at player with radius 5%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)]] [IDs of [the]] cannons [with]in [the] sphere centered at %location%[,] [with] radius %number%
	Cannons - Cannon IDs within Box:
		ID: ExprCannonIDsInBox
		Description:
			Returns all cannon IDs within a box.
		Examples:
			send "%ids of the cannons within the box centered at player with length 5, width 5, and height 5%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)]] [IDs of [the]] cannons [with]in [the] box centered at %location%[,] [with] length %number%[,] width %number%[,] height %number%
	Cannons - Cannon Limit:
		ID: ExprCannonLimit
		Description:
			Returns the cannon limit of a player.
		Examples:
			send "%the cannon limit of %player%%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] cannon [build] limit of %player%
			%player%'s cannon [build] limit
	Cannons - Cannon Load Time:
		ID: ExprCannonLoadTime
		Description:
			Returns the time a cannon takes to load.
		Examples:
			send "%the load time of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] load[ing] time of [the] cannon [with ID] %string%
	Cannons - Cannon Location:
		ID: ExprCannonLoc
		Description:
			Returns the location of a cannon.
		Examples:
			send "%the location of the cannon with id (id of cannon at player)%"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] loc[ation] of [the] cannon [with ID] %string%
	Cannons - Cannon Mass:
		ID: ExprCannonMass
		Description:
			Returns the mass of a cannon.
		Examples:
			send "%the mass of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] mass of [the] cannon [with ID] %string%
	Cannons - Cannon Name:
		ID: ExprCannonName
		Description:
			Returns the name of a cannon.
		Examples:
			send "%the name of the cannon with id (id of cannon at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] name of [the] cannon [with ID] %string%
	Cannons - Cannon Owner:
		ID: ExprCannonOwner
		Description:
			Returns the owner of a cannon.
		Examples:
			send "%the owner of the cannon with id (id of cannon at player)%"
		Return type: Offlineplayer
		Changers:
			set
		Patterns:
			[the] owner of [the] cannon [with ID] %string%
	Cannons - Cannon Pitch:
		ID: ExprCannonPitch
		Description:
			Returns the pitch of a cannon.
		Examples:
			send "%the pitch of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [aiming] pitch of [the] cannon [with ID] %string%
	Cannons - Cannon Soot:
		ID: ExprCannonSoot
		Description:
			Returns the amount of soot in a cannon.
		Examples:
			send "%the amount of soot in the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [amount of] soot in [the] cannon [with ID] %string%
	Cannons - Cannon Temperature:
		ID: ExprCannonTemp
		Description:
			Returns the temperature of a cannon.
		Examples:
			send "%the temperature of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] temp[erature] of [the] cannon [with ID] %string%
	Cannons - Cannon Yaw:
		ID: ExprCannonYaw
		Description:
			Returns the yaw of a cannon.
		Examples:
			send "%the yaw of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [aiming] yaw of [the] cannon [with ID] %string%
	Cannons - Cannon from Location:
		ID: ExprCannonIDFromLoc
		Description:
			Returns the ID of a cannon at a location.
		Examples:
			send "%the id of the cannon at player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [ID of [the]] cannon at %location%
	Cannons - Cannons of Player:
		ID: ExprCannonsOfPlayer
		Description:
			Returns the IDs of the cannons a player has created.
		Examples:
			send "%player% has built %cannons of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)]] [IDs of [the]] cannons [of] %offlineplayer%
			[all of] [[the] IDs of]] %offlineplayer%'s cannons
	Cannons - Critical Temperature:
		ID: ExprCannonCritTemp
		Description:
			Returns the critical temperature of a cannon.
		Examples:
			send "%critical temperature of the cannon with id (id of cannon at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] crit[ical] temp[erature] of [the] cannon [with ID] %string%
	CombatLog - Tagged Players:
		ID: ExprTaggedPlayers
		Description:
			Returns the currently tagged players.
		Examples:
			send "%the CombatLog tagged players%"
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] [current[ly]] [CombatLog] tagged players
	ComnbatLog - Tagged Player:
		ID: ExprTaggedPlayer
		Description:
			Returns the tagged player on Tag event.

		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] [CombatLog] tagged [player]
	ComnbatLog - Tagger:
		ID: ExprTagger
		Description:
			Returns the tagger on Tag event.

		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] [CombatLog] tagger
	GriefPrevention - Accrued Claim Blocks:
		ID: ExprAccruedClaimBlocks
		Description:
			Returns the accrued claim blocks of a player.
		Examples:
			send "%the accrued claim blocks of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [G[rief]P[revention]] accrued [claim] blocks of %offlineplayer%
			%offlineplayer%'s [G[rief]P[revention]] accrued [claim] blocks
	GriefPrevention - Bonus Claim Blocks:
		ID: ExprBonusClaimBlocks
		Description:
			Returns the bonus claim blocks of a player.
		Examples:
			send "%the bonus claim blocks of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] bonus [G[rief]P[revention]] [claim] blocks of %offlineplayer%
			%offlineplayer%'s bonus [G[rief]P[revention]] [claim] blocks
	GriefPrevention - Claim Block Limit:
		ID: ExprClaimBlockLimit
		Description:
			Returns the claim block limit of a player.
		Examples:
			send "%the claim block limit of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [G[rief]P[revention]] [claim] block limit of %offlineplayer%
			%offlineplayer%'s [G[rief]P[revention]] [claim] block limit
	GriefPrevention - Claim Height:
		ID: ExprClaimHeight
		Description:
			Returns the height of a claim.
		Examples:
			send "%the height of the claim with id (id of the basic claim at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] height of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Claim IDs:
		ID: ExprClaimIDs
		Description:
			Returns the claim IDs of claims.
		Examples:
			send "%the ids of the basic claims of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)]] [IDs of [all] [the]] [G[rief]P[revention]] ((basic|normal) |admin |sub[(-| )]|)claim[s] [(at %location%|of %offlineplayer%)]
	GriefPrevention - Claim Owner:
		ID: ExprOwnerOfClaim
		Description:
			Returns the owner of a claim.
		Examples:
			send "%the owner of the claim with id (id of the basic claim at player)%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] owner of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Claim Type:
		ID: ExprClaimType
		Description:
			Returns the type of a claim.
		Examples:
			send "%the type of the claim with id (id of the basic claim at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [claim] type of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Claim Width:
		ID: ExprClaimWidth
		Description:
			Returns the width of a claim.
		Examples:
			send "%the width of the claim with id (id of the basic claim at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] width of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Claim World:
		ID: ExprClaimWorld
		Description:
			Returns the world of a claim.
		Examples:
			send "%the world of the claim with id (id of the basic claim at player)%"
		Return type: World
		Changers:
			none
		Patterns:
			[the] world of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Explosion Status:
		ID: ExprExplosionStatus
		Description:
			Returns the explosion status of a claim.
		Examples:
			send "%the explosion status of the claim with id (id of the basic claim at player)%"
		Return type: Boolean
		Changers:
			set
		Patterns:
			[the] explosion[s] status of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Greater Corner:
		ID: ExprGreaterCorner
		Description:
			Returns the greater corner of a claim.
		Examples:
			send "%the greater corner of the claim with id (id of the basic claim at player)%"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] greater [boundary] corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Lesser Corner:
		ID: ExprLesserCorner
		Description:
			Returns the lesser corner of a claim.
		Examples:
			send "%the lesser corner of the claim with id (id of the basic claim at player)%"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] lesser [boundary] corner [loc[ation]] of [the] [G[rief]P[revention]] claim [with ID] %number%
	GriefPrevention - Remaining Claim Blocks:
		ID: ExprRemainingClaimBlocks
		Description:
			Returns the remaining claim blocks of a player.
		Examples:
			send "%the remaining claim blocks of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] remaining [G[rief]P[revention]] [claim] blocks of %offlineplayer%
			%offlineplayer%'s remaining [G[rief]P[revention]] [claim] blocks
	GriefPrevention - Trusted Players:
		ID: ExprTrustedPlayers
		Description:
			Returns the trusted players of a claim.
		Examples:
			send "%the trusted players of the claim with id (id of the basic claim at player)%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			(builder|container|access|manager) trusted [players] (of|on) [G[rief]P[revention]] claim [with ID] %number%
	LWC - Owner:
		ID: ExprLWCOwner
		Description:
			Returns the owner of a block.
		Examples:
			send "%the owner of the clicked block%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] [LWC] owner of %block%
			%block%'s [LWC] owner
	LWC - Prtection Number:
		ID: ExprProtectionNumber
		Description:
			Returns the number of protections a player has.
		Examples:
			send "%the number of protections of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [(number|amount) of] [LWC] protections of %player%
			%player%'s [(number|amount) of] [LWC] protections
	Lockette - Block Owner:
		ID: ExprLocketteOwner
		Description:
			Returns the owner of a block.
		Examples:
			send "%owner of the clicked block%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] [Lockette] owner of %block%
			%block%'s [Lockette] owner
	LockettePro - Block Owner:
		ID: ExprLocketteProOwner
		Description:
			Returns the owner of a block.
		Examples:
			send "%the owner of the clicked block%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[LockettePro] owner of %block%
			%block%'s [LockettePro] owner
	LuckPerms - All Groups:
		ID: ExprAllGroups
		Description:
			Returns the names of all groups.
		Examples:
			send "%the luckperms groups%"
		Return type: Text
		Changers:
			none
		Patterns:
			[[the] names of] [(all [[of] the]|the)] [LuckPerm[s]] groups
	LuckPerms - Group of Player:
		ID: ExprGroupOfPlayer
		Description:
			Returns the group of a player.
		Examples:
			send "%the luckperms group of player%"
		Return type: Text
		Changers:
			set
		Patterns:
			[the] [LuckPerm[s]] [primary] group of %player%
			%player%'s [primary] [LuckPerm[s]] group
	LuckPerms - New Group:
		ID: ExprNewPlayerGroup
		Description:
			Returns the new group of a player in the group change event.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] new [LuckPerm[s]] group [of [the] player]
			[the] player's new [LuckPerm[s]] group
	LuckPerms - Old Group:
		ID: ExprOldPlayerGroup
		Description:
			Returns the old group of a player in the group change event.
		Return type: Text
		Changers:
			none
		Patterns:
			[the] old [LuckPerm[s]] group [of [the] player]
			[the] player's old [LuckPerm[s]] group
	LuckPerms - Permissions of Group:
		ID: ExprGroupPermissions
		Description:
			Returns the permissions of a group.
		Examples:
			set {default::perms::*} to the permissions of the luckperms group "default"
		Return type: Text
		Changers:
			add
			remove
			delete
			reset
		Patterns:
			[(all [[of] the]|the)] perm[ission][s] of [the] [LuckPerm[s]] group [(named|with name)] %string%
			[all of] [the] [LuckPerm[s]] group [(named|with name)] %string%'s perm[ission][s]
	LuckPerms - Permissions of Player:
		ID: ExprPlayerPermissions
		Description:
			Returns the permissions of a player.
		Examples:
			send "%the luckperms permissions of player%"
		Return type: Text
		Changers:
			add
			remove
			delete
			reset
		Patterns:
			[the] [LuckPerm[s]] perm[ission][s] of [player] %player%
			[player] %player%'s [LuckPerm[s]] perm[ission][s]
	LuckPerms - Prefix of Player:
		ID: ExprPlayerPrefix
		Description:
			Returns the prefix of a player.
		Examples:
			send "%the luckperms prefix of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [active] [LuckPerm[s]] prefix of %player%
			%player%'s [active] [LuckPerm[s]] prefix
	LuckPerms - Weight of Group:
		ID: ExprGroupWeight
		Description:
			Returns the weight of a group.
		Examples:
			set {default::weight} to the weight of the luckperms group "default"
		Return type: Number
		Changers:
			set
		Patterns:
			[the] (priority|weight) of [the] [LuckPerm[s]] group [(named|with name)] %string%
			[the] [LuckPerm[s]] group [(named|with name)] %string%'s (priority|weight)
	MinePacks - Backpack Items:
		ID: ExprBackpackItems
		Description:
			Returns the items in a backpack.
		Examples:
			send "%the items in the backpack of player%"
		Return type: Item / Material
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] (items in|contents of) [the] (back|mine)pack of %player%
			[(all [[of] the]|the)] (items in|contents of) %player%'s (back|mine)pack
	MinePacks - Backpack SLot:
		ID: ExprSlotItem
		Description:
			Returns the item in a backpack slot.
		Examples:
			send "%the item in slot 5 of backpack of player%"
		Return type: Item / Material
		Changers:
			set
		Patterns:
			[[the] item in] slot %integer% of [the] (back|mine)pack of %player%
			[[the] item in] slot %integer% of %player%'s (back|mine)pack
	MinePacks - Backpack Size:
		ID: ExprBackpackSize
		Description:
			Returns the size of a backpack.
		Examples:
			send "%the size of the backpack of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] size of [the] (back|mine)pack of %player%
			[the] size of %player%'s (back|mine)pack
	Parties - Party Home:
		ID: ExprHome
		Description:
			Returns the home location of a party.
		Examples:
			send "%the home of the party named "cool"%"
		Return type: Location
		Changers:
			set
		Patterns:
			[the] home [loc[ation]] of [the] party [(named|with name)] %string%
			[the] party [(named|with name)] %string%'s home [loc[ation]]
	Parties - Party Kills:
		ID: ExprPartyKills
		Description:
			Returns the amount of kills of a party.
		Examples:
			send "%the kills of the party named "cool"%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(number|amount) of] kills of [the] party [(named|with name)] %string%
			[the] party [(named|with name)] %string%'s [(number|amount) of] kills
	Parties - Party Leader:
		ID: ExprLeader
		Description:
			Returns the leader of a party.
		Examples:
			send "%the leader of the party named "cool"%"
		Return type: Offlineplayer
		Changers:
			set
		Patterns:
			[the] leader of [the] party [(named|with name)] %string%
			[the] party [(named|with name)] %string%'s leader
	Parties - Party Members:
		ID: ExprMembers
		Description:
			Returns the members of a party.
		Examples:
			send "%the members of the party named "cool"%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] members of [the] party [(named|with name)] %string%
			[(all [[of] the]|the)] party [(named|with name)] %string%'s members
	Parties - Party Online Members:
		ID: ExprOnlineMembers
		Description:
			Returns the online members of a party.
		Examples:
			send "%the online members of the party named "cool"%"
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] online members of [the] party [(named|with name)] %string%
			[(all [[of] the]|the)] party [(named|with name)] %string%'s online members
	Parties - Party of Player:
		ID: ExprPartyOfPlayer
		Description:
			Returns the party of a player.
		Examples:
			send "%the party of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[[the] name of] [the] party of %offlineplayer%
			[[the] name of] %offlineplayer%'s party
	PlayerPoints - Balance:
		ID: ExprPointsBalance
		Description:
			Returns the PlayerPoints balance of a player.
		Examples:
			send "%the player points balance of player%"
		Return type: Number
		Changers:
			add
			set
			remove
			reset
		Patterns:
			[the] [Player][ ]Point[s] (bal[ance]|points) of %offlineplayer%
			%offlineplayer%'s [Player][ ]Point[s] (bal[ance]|points)
	PlotSquared - All Plot IDs:
		ID: ExprAllPlotIDs
		Description:
			Returns all plot IDs.
		Examples:
			send "%IDs of all plot%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [PlotSquared] plots
	PlotSquared - Denied Players of Plot:
		ID: ExprDenied
		Description:
			Returns the denied players of a plot.
		Examples:
			send "%the denied players of the plot with id (id of plot at player)%"
		Return type: Offlineplayer
		Changers:
			add
			remove
		Patterns:
			[(all [[of] the]|the)] denied players of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Biome:
		ID: ExprPlotBiome
		Description:
			Returns the biome of a plot.
		Examples:
			send "%the biome of the plot with id (id of plot at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] biome of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Border Blocks:
		ID: ExprBorderBlocks
		Description:
			Returns the border blocks of a plot.
		Examples:
			set the border blocks at height 65 of the plot with id (id of plot at player) to dirt
		Return type: Block
		Changers:
			add
			set
			remove
			remove all
			delete
		Patterns:
			[(all [[of] the]|the)] border blocks at (height|y[-value]) %number% of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Flag Value:
		ID: ExprFlagValue
		Description:
			Returns the value of a flag in a plot.
		Examples:
			send "%the value of flag {flag} in the plot with id (id of plot at player)%"
		Return type: Object
		Changers:
			none
		Patterns:
			[[the] value of] [the] flag %string% (in|for) [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Flags:
		ID: ExprPlotFlags
		Description:
			Returns the set flags in a plot.
		Examples:
			send "%the flags of the plot with id (id of plot at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [set] flags of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Home:
		ID: ExprHomeLocation
		Description:
			Returns the home location of a plot.
		Examples:
			send "%the home location of the plot with id (id of plot at player)%"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] home loc[ation] of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot ID at location:
		ID: ExprPlotID
		Description:
			Returns the ID of a plot at a location.
		Examples:
			send "%the ID of the plot at player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [ID of [the]] PlotSquared] plot at %location%
	PlotSquared - Plot IDs of Player:
		ID: ExprPlotIDsOfPlayer
		Description:
			Returns the plot IDs of a player.
		Examples:
			send "%the plots of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of [all] [the]] [PlotSquared] plots of %offlineplayer%
			[(all [[of] the]|the)] [IDs of] %offlineplayer%'s [PlotSquared] plots
	PlotSquared - Plot Members:
		ID: ExprPlotMembers
		Description:
			Returns the members of a plot.
		Examples:
			send "%the members of the plot with id (id of plot at player)%"
		Return type: Offlineplayer
		Changers:
			add
			remove
		Patterns:
			[(all [[of] the]|the)] members of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Owner:
		ID: ExprPlotOwner
		Description:
			Returns the owner of a plot.
		Examples:
			send "%the owner of the plot with id (id of plot at player)%"
		Return type: Offlineplayer
		Changers:
			set
		Patterns:
			[the] owner[s] of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Plot Rating:
		ID: ExprPlotRating
		Description:
			Returns the rating of a plot.
		Examples:
			send "%the rating of the plot with id (id of plot at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [av(erage|g)] rating of [the] [PlotSquared] plot [with ID] %string%
	PlotSquared - Trusted Players of Plot:
		ID: ExprTrusted
		Description:
			Returns the trusted players of a plot.
		Examples:
			send "%the trusted players of the plot with id (id of plot at player)%"
		Return type: Offlineplayer
		Changers:
			add
			remove
		Patterns:
			[(all [[of] the]|the)] trusted players of [the] [PlotSquared] plot [with ID] %string%
	PrisonMines - All Mines:
		ID: ExprMines
		Description:
			Returns the names of all mines.
		Examples:
			send "%the names of all mines%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [names of [all [the]]] [PrisonMines] mines
	PrisonMines - Amount mined:
		ID: ExprAmountMined
		Description:
			Returns the amount of blocks mined in a mine.
		Examples:
			send "%the amount of blocks mined in the mine at player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] (amount|number) of blocks mined in [the] [PrisonMines] mine [(named|with name)] %string%
	PrisonMines - Mine at Location:
		ID: ExprMineAtLoc
		Description:
			Returns the name of a mine at a location.
		Examples:
			send "%the mine at player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [name of [the]] [PrisonMines] mine at %location%
	PrisonMines - Percent Left:
		ID: ExprPercentLeft
		Description:
			Returns the percentage of blocks left in a mine.
		Examples:
			send "%the percentage of the blocks not mined in the mine at player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] percent[age] of [the] blocks (left|not mined) in [the] [PrisonMines] mine [(named|with name)] %string%
	PrisonMines - Percent Mined:
		ID: ExprPercentMined
		Description:
			Returns the percentage of a mine that has been mined.
		Examples:
			send "%the percentage of the blocks mined in the mine at player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] percent[age] of [the] blocks [already] mined in [the] [PrisonMines] mine [(named|with name)] %string%
	PrisonMines - Teleport Location:
		ID: ExprTeleportLoc
		Description:
			Returns the teleport location of a mine.
		Examples:
			send "%the teleport location of the mine at player%"
		Return type: Location
		Changers:
			set
		Patterns:
			[the] (teleport|tp) loc[ation] of [the] [PrisonMines] mine [(named|with name)] %string%
	PrisonMines - Time Until Reset:
		ID: ExprTimeLeft
		Description:
			Returns the time left until a mine resets.
		Examples:
			send "%the time until the mine at player resets%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [amount of] time [left] until [the] [PrisonMines] mine [(named|with name)] %string% (resets|is reset)
	PvPLevels - Deaths of Player:
		ID: ExprPvPDeaths
		Description:
			Returns the number of deaths of a player.
		Examples:
			send "%pvp deaths of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(number|amount) of] PvP[Levels] deaths of %offlineplayer%
			%offlineplayer%'s [(number|amount) of] PvP[Levels] deaths
	PvPLevels - KDR of Player:
		ID: ExprKDR
		Description:
			Returns the kill-death ratio of a player.
		Examples:
			send "%pvp KDR of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] PvP[Levels] (kd[r]|kill death ratio) of %offlineplayer%
			%offlineplayer%'s PvP[Levels] (kd[r]|kill death ratio)
	PvPLevels - Kills of Player:
		ID: ExprPvPKills
		Description:
			Returns the amount of kills of a player.
		Examples:
			send "%pvp kills of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(number|amount) of] PvP[Levels] kills of %offlineplayer%
			%offlineplayer%'s [(number|amount) of] PvP[Levels] kills
	PvPLevels - Level of Player:
		ID: ExprLevel
		Description:
			Returns the level of a player.
		Examples:
			send "%pvp level of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] PvP[Levels] level of %offlineplayer%
			%offlineplayer%'s PvP[Levels] level
	PvPLevels - XP Progress of Player:
		ID: ExprProgress
		Description:
			Returns the XP progress of a player.
		Examples:
			send "%pvp xp progress of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] PvP[Levels] [(xp|exp[erience])] progress of %offlineplayer%
			%offlineplayer%'s PvP[Levels] [(xp|exp[erience])] progress
	PvPLevels - XP of Player:
		ID: ExprPvPXp
		Description:
			Returns the XP of a player.
		Examples:
			send "%pvp xp of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] PvP[Levels] (xp|exp[erience]) of %offlineplayer%
			%offlineplayer%'s PvP[Levels] (xp|exp[erience])
	PvPLevels - XP of Player:
		ID: ExprPvPXp
		Description:
			Returns the XP of a player.
		Examples:
			send "%pvp xp of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] PvP[Levels] (xp|exp[erience]) of %offlineplayer%
			%offlineplayer%'s PvP[Levels] (xp|exp[erience])
	ShopChest - All Shops:
		ID: ExprAllShops
		Description:
			Returns the IDs of all shops.
		Examples:
			send "%all shops%"
		Return type: Number
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [ShopChest] shops
	ShopChest - All Shops of Player:
		ID: ExprPlayerShops
		Description:
			Returns the IDs of all shops of a  Player.
		Examples:
			send "%all shops of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [ShopChest] shops of %offlineplayer%
			[all of] [[the] IDs of [all]] %offlineplayer%'s [ShopChest] shops
	ShopChest - Shop At Location:
		ID: ExprShopAtLocation
		Description:
			Returns the id of the shop at a location.
		Examples:
			send "%the id of the shop at player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [ID of [the]] [ShopChest] shop at %location%
	ShopChest - Shop Buy Price:
		ID: ExprBuyPrice
		Description:
			Returns the buy price of a shop.
		Examples:
			send "%the buy price of shop with id (shop at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] buy price of [the] [ShopChest] shop [with ID] %number%
	ShopChest - Shop Limit:
		ID: ExprShopLimit
		Description:
			Returns the shop limit of a player.
		Examples:
			send "%the shop limit of player%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] [ShopChest] shop limit of %player%
			%player%'s [ShopChest] shop limit
	ShopChest - Shop Location:
		ID: ExprShopLocation
		Description:
			Returns the location of a shop.
		Examples:
			send "%the location of shop with id (shop at player)%"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] loc[ation] of [the] [ShopChest] shop [with ID] %number%
	ShopChest - Shop Product:
		ID: ExprShopProduct
		Description:
			Returns the product of a shop.
		Examples:
			send "%the product of shop with id (shop at player)%"
		Return type: Item / Material
		Changers:
			none
		Patterns:
			[the] (product|item) of [the] [ShopChest] shop [with ID] %number%
	ShopChest - Shop Sell Price:
		ID: ExprSellPrice
		Description:
			Returns the sell price of a shop.
		Examples:
			send "%the sell price of shop with id (shop at player)%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] sell price of [the] [ShopChest] shop [with ID] %number%
	ShopChest - Shop Type:
		ID: ExprShopType
		Description:
			Returns the type of a shop.
		Examples:
			send "%the type of shop with id (shop at player)%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] type of [the] [ShopChest] shop [with ID] %number%
	ShopChest - Shop Vendor:
		ID: ExprShopVendor
		Description:
			Returns the vendor of a shop.
		Examples:
			send "%the vendor of shop with id (shop at player)%"
		Return type: Offlineplayer
		Changers:
			none
		Patterns:
			[the] (vendor|owner) of [the] [ShopChest] shop [with ID] %number%
	Shopkeepers - All Shopkeepers:
		ID: ExprKeepers
		Description:
			Returns the names of all shopkeepers.
		Examples:
			send "%the IDs of all shopkeepers"
		Return type: integer
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [existing] [shop]keepers
	Shopkeepers - Shopkeeper ID of Entity:
		ID: ExprKeeperEntity
		Description:
			Returns the shopkeeper ID of an entity.
		Examples:
			send "%the shopkeeper ID of event-entity"
		Return type: integer
		Changers:
			none
		Patterns:
			[the] [shop]keeper ID of %entity%
			%entity%'s [shop]keeper ID
	Shopkeepers - Shopkeeper Location:
		ID: ExprKeeperLoc
		Description:
			Returns the location of a shopkeeper.
		Examples:
			send "%the location of the shopkeeper with id 1"
		Return type: Location
		Changers:
			none
		Patterns:
			[the] loc[ation] of [the] [shop]keeper [with ID] %integer%
	Shopkeepers - Shopkeeper Name:
		ID: ExprKeeperName
		Description:
			Returns the name of a shopkeeper.
		Examples:
			send "%the name of the shopkeeper with id 1"
		Return type: Text
		Changers:
			set
		Patterns:
			[the] name of [the] [shop]keeper [with ID] %integer%
	Shopkeepers - Shopkeeper at Location:
		ID: ExprKeeperAtLoc
		Description:
			Returns the ID of the shopkeeper at a location.
		Examples:
			send "%the ID of the shopkeeper at player's location"
		Return type: integer
		Changers:
			none
		Patterns:
			[the] [ID of [the]] [shop]keeper at %location%
	Shopkeepers - Shopkeepers of Player:
		ID: ExprKeepersOfPlayer
		Description:
			Returns the IDs of the shopkeepers of a player.
		Examples:
			send "%the shopkeepers of player"
		Return type: integer
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [shop]keepers of %offlineplayer%
			[(all [[of] the]|the)] [IDs of [all]] %offlineplayer%'s [shop]keepers
	SkyWars (CookLoco) - All arenas:
		ID: ExprArenas
		Description:
			Returns the names of all skywars arenas.
		Examples:
			set {arenas::*} to all skywars arenas
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [SkyWars] arenas
	SkyWars (CookLoco) - Arena State:
		ID: ExprState
		Description:
			Returns the state of a skywars arena.
		Examples:
			set {state} to the state of the skywars arena named "cool"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [current] [game] state of [the] [SkyWars] arena [(named|with name)] %string%
			[the] [SkyWars] arena [(named|with name)] %string%'s [current] [game] state
	SkyWars (CookLoco) - Arena of Player:
		ID: ExprArena
		Description:
			Returns the skywars arena of a player.
		Examples:
			set {arena::%player%} to the skywars arena of player
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [current] [SkyWars] arena of %player%
			%player%'s [current] [SkyWars] arena
	SkyWars (CookLoco) - Attacker:
		ID: ExprAttacker
		Description:
			Returns the attacker on SkyWars Death event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] SkyWars (attacker|killer)
	SkyWars (CookLoco) - Player Coins:
		ID: ExprCoins
		Description:
			Returns the amount of skywars coins of a player.
		Examples:
			send "%the skywars coins of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(amount|number) of] [SkyWars] coins of %player%
			%player%'s [(amount|number) of] [SkyWars] coins
	SkyWars (CookLoco) - Player Deaths:
		ID: ExprDeaths
		Description:
			Returns the amount of skywars deaths of a player.
		Examples:
			send "%the skywars deaths of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(amount|number) of] [SkyWars] deaths of %player%
			%player%'s [(amount|number) of] [SkyWars] deaths
	SkyWars (CookLoco) - Player Kills:
		ID: ExprSkyWarsKills
		Description:
			Returns the amount of skywars kills of a player.
		Examples:
			send "%the skywars kills of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(amount|number) of] SkyWars kills of %player%
			%player%'s [(amount|number) of] SkyWars kills
	SkyWars (CookLoco) - Player Kit:
		ID: ExprKit
		Description:
			Returns the skywars kit of a player.
		Examples:
			send "%the skywars kit of player%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] [current] [SkyWars] kit of %player%
			%player%'s [current] [SkyWars] kit
	SkyWars (CookLoco) - Player Wins:
		ID: ExprWins
		Description:
			Returns the amount of skywars wins of a player.
		Examples:
			send "%the skywars wins of player%"
		Return type: Number
		Changers:
			add
			set
			remove
		Patterns:
			[the] [(amount|number) of] [SkyWars] wins of %player%
			%player%'s [(amount|number) of] [SkyWars] wins
	SkyWars (CookLoco) - Players in Arena:
		ID: ExprSkyWarsPlayers
		Description:
			Returns the alive players in a skywars arena.
		Examples:
			set {players::*} to the alive players in the skywars arena named "cool"
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] [alive] players in [the] [SkyWars] arena [(named|with name)] %string%
	SkyWars (CookLoco) - Victim:
		ID: ExprVictim
		Description:
			Returns the victim on SkyWars Death event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[the] SkyWars victim
	SkyWars (Daboross) - Next Arena:
		ID: ExprNextArena
		Description:
			Returns the name of the next arena.
		Examples:
			send "%next skywars arena%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] next [planned] SkyWars [game] arena
	SkyWars (Daboross) - Players in Queue:
		ID: ExprQueuePlayers
		Description:
			Returns the players in the game queue.
		Examples:
			send "%the players in the skywars game queue%"
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] players in [the] [SkyWars] [game] queue
	SkyWars (Daboross) - Remaining Players:
		ID: ExprRemainingPlayers
		Description:
			Returns the remaining players on SkyWars Game End event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] (last|alive|remaining) players [in [the] [SkyWars] game]
	SkyWars (Daboross) - Starting Players:
		ID: ExprStartPlayers
		Description:
			Returns the stating players on SkyWars Game Start event.
		Return type: Player
		Changers:
			add
			remove
			remove all
		Patterns:
			[(all [[of] the]|the)] start[ing] players [in [the] [SkyWars] game]
	Slimefun - All Researches:
		ID: ExprAllResearches
		Description:
			Returns the ids of all Slimefun researches
		Examples:
			send "%all slimefun researches%"
		Return type: Number
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [IDs of all [the]] [Slimefun] researches
	Slimefun - Item Names:
		ID: ExprItemNames
		Description:
			Returns the names of all Slimefun items
		Examples:
			send "%the names of all Slimefun items%"
		Return type: Text
		Changers:
			none
		Patterns:
			[(all [[of] the]|the)] [names of [all] [the]] Slimefun items
	Slimefun - Research Cost:
		ID: ExprResearchCost
		Description:
			Returns the cost of a Slimefun research
		Examples:
			send "%cost of the slimefun research with id 2048%"
		Return type: Number
		Changers:
			none
		Patterns:
			[the] (cost|level) of [the] [Slimefun] research [with ID] %integer%
	Slimefun - Research Name:
		ID: ExprResearchName
		Description:
			Returns the name of a Slimefun research
		Examples:
			send "%name of the slimefun research with id 2048%"
		Return type: Text
		Changers:
			none
		Patterns:
			[the] name of [the] [Slimefun] research [with ID] %integer%
	Slimefun - Slimefun Item:
		ID: ExprSlimefunItem
		Description:
			Returns a Slimefun item.
		Examples:
			give slimefun item "CHEESE" to player
		Return type: Item / Material
		Changers:
			none
		Patterns:
			[the] Slimefun item [(named|with name)] %string%