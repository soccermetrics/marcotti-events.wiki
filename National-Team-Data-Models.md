These data models are specific to the national team version of the Marcotti data schema.  In this case, the "clubs" 
are the countries that represent their respective national teams, so no **Clubs** data model is needed.

* [NationalFriendlyMatches](#national-friendly)
* [NationalGroupMatches](#national-group)
* [NationalKnockoutMatches](#national-knockout)
* [NationalMatchLineups](#national-lineups)
* [NationalMatchEvents](#national-matchevents)
* [NationalGoals](#national-goals)
* [NationalPenalties](#national-penalties)
* [NationalBookables](#national-bookables)
* [NationalSubstitutions](#national-substitutions)
* [NationalPenaltyShootouts](#national-shootouts)
* [NationalPenaltyShootoutOpeners](#national-shootout-openers)


## [National Team Friendly Matches](#national-friendly)

The **NationalFriendlyMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to friendly matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
home_team_id | UUID | _Foreign Key (Countries)_: Designated home team
away_team_id | UUID | _Foreign Key (Countries)_: Designated away team
home_team | Countries | Reference to Country object
away_team | Countries | Reference to Country object

## [National Group Matches](#national-group)

The **NationalGroupMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to group stage matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
group_round | GroupRoundType | Name of the group stage round
group | String | Name of group, denoted as a letter or number
matchday | Integer | Matchday of the group phase of the competition
home_team_id | UUID | _Foreign Key (Countries)_: Designated home team
away_team_id | UUID | _Foreign Key (Countries)_: Designated away team
home_team | Countries | Reference to Country object
away_team | Countries | Reference to Country object

## [National Knockout Matches](#national-knockout)

The **NationalKnockoutMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to knockout stage matches.  These matches may be a single match or one of a series of multiple matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
ko_round | GroupRoundType | Name of the knockout stage round
matchday | Integer | Matchday of the knockout tie (default 1)
extra_time | Boolean | Indicate match went to extra time (default False)
home_team_id | UUID | _Foreign Key (Countries)_: Designated home team
away_team_id | UUID | _Foreign Key (Countries)_: Designated away team
home_team | Countries | Reference to Country object
away_team | Countries | Reference to Country object

## [National Match Lineups](#national-lineups)

The **NationalMatchLineups** data model inherits from the **Matches** data model and adds country attributes in 
order to link the players to the national teams participating in the match.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (MatchLineups)_: Unique ID of match lineup record
is_starting | Boolean | Indicate player in starting lineup (default False)
is_captain | Boolean | Indicate designated captain at start (default False)
match_id | UUID| _Foreign Key (Matches)_: Unique ID of match
team_id | UUID | _Foreign Key (Countries)_: Team of player in match lineup
player_id | UUID | _Foreign Key (Players)_: Unique ID of player
position_id | Integer | _Foreign Key (Positions)_: Unique ID of player position
match | Matches | Reference to Matches object
team | Countries | Reference to Country object
player | Players | Reference to Players object
position | Positions | Reference to Positions object

## [National Match Events](#national-matchevents)

The **NationalMatchEvents** data model inherits from the **MatchEvents** data model and adds the club attribute in 
order to link teams to some match events.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (MatchEvents)_: Unique ID of micro event in match
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team to which micro event is associated
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period
x | Float | Normalized X coordinate on playing surface where micro event originated
y | Float | Normalized Y coordinate on playing surface where micro event originated
team | Countries | Reference to Country object

## [National Goals](#national-goals)

The **NationalGoals** data model is actually a read-only view that extracts micro events that contain `Goal` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (NationalMatchEvents)_: Micro event that contains a `Goal` action
action_id | UUID | _Foreign Key (MatchActions)_: The `Goal` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team credited with goal
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who scored goal
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period
x | Float | Normalized X coordinate on playing surface where goal occurred
y | Float | Normalized Y coordinate on playing surface where goal occurred

## [National Penalties](#national-penalties)

The **NationalPenalties** data model is a read-only view that extracts micro events that contain `Penalty` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (NationalMatchEvents)_: Micro event that contains a `Penalty` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team credited with penalty
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who took penalty
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [National Bookables](#national-bookables)

The **NationalBookables** data model is a read-only view that extracts micro events that contain `Card` actions -- a 
card was shown to a player.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (NationalMatchEvents)_: Micro event that contains a `Card` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team of player shown card
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who was shown card
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [National Substitutions](#national-substitutions)

The **NationalSubstitutions** data model is a read-only view that extracts micro events that contain `Substitution` 
actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (NationalMatchEvents)_: Micro event that contains a `Substitution` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team of player(s) substituted
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup involved in substitution
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [National Penalty Shootouts](#national-shootouts)

The **NationalPenaltyShootouts** data model is a read-only view that extracts micro events that contain `Shootout 
Penalty` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (NationalMatchEvents)_: Micro event that contains a `Shootout Penalty` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Countries)_: Team of player taking penalty
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup taking penalty in shootout

## [National Penalty Shootout Openers](#national-shootout-openers)

The **NationalPenaltyShootoutOpeners** data model describes the name of the national team that made the first kick in 
the match's penalty shootout. 

Attribute | Type | Description
----------|------|------------
match_id | UUID | _Foreign Key (PenaltyShootoutOpeners)_: Unique ID of football match
team_id | UUID | _Foreign Key (Countries)_: Team that opened the penalty shootout
team | Countries | Reference to Country object

