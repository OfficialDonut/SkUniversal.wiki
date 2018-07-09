##### https://www.spigotmc.org/resources/advancedban.8695/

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
			[on] [AdvancedBan] punish[ment]
		Event values:
			none
		Cancellable: false
Conditions:
	AdvancedBan - Is Banned:
		ID: CondBanned
		Description:
			Checks if a player is banned.
		Examples:
			if the player is banned:
		Patterns:
			%offlineplayer% is banned [by AdvancedBan]
	AdvancedBan - Is Muted:
		ID: CondMuted
		Description:
			Checks if a player is muted.
		Examples:
			if the player is muted:
		Patterns:
			%offlineplayer% is muted [by AdvancedBan]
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
			[the] [active] [AdvancedBan] punishments of %offlineplayer%
			%offlineplayer%'s [active] [AdvancedBan] punishments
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