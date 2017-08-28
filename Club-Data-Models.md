These data models are specific to the club version of the Marcotti-Events data schema.

* [Clubs](#club)
* [ClubFriendlyMatches](#club-friendly)
* [ClubLeagueMatches](#club-league)
* [ClubGroupMatches](#club-group)
* [ClubKnockoutMatches](#club-knockout)
* [ClubMatchLineups](#club-lineups)
* [ClubMatchEvents](#club-matchevents)
* [ClubGoals](#club-goals)
* [ClubPenalties](#club-penalties)
* [ClubBookables](#club-bookables)
* [ClubSubstitutions](#club-substitutions)
* [ClubPenaltyShootouts](#club-shootouts)
* [ClubPenaltyShootoutOpeners](#club-shootout-openers)


## [Clubs](#club)

The **Clubs** data model contains attributes that describe football clubs.  This is a central data model because it 
is linked to match and match event models of the Marcotti schema.

Attribute | Type | Field Parameters | Description
----------|------|---|----------
id | UUID | | Unique ID of football club
name | Unicode | 60-char limit | Name of the football club
country_id | UUID | | _Foreign Key (Countries)_: Country in which club resides
country | Countries | | Reference to country object


## [Club Friendly Matches](#club-friendly)

The **ClubFriendlyMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to friendly matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
home_team_id | UUID | _Foreign Key (Clubs)_: Designated home team
away_team_id | UUID | _Foreign Key (Clubs)_: Designated away team
home_team | Clubs | Reference to Club object
away_team | Clubs | Reference to Club object

## [Club League Matches](#club-league)

The **ClubLeagueMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to league matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
matchday | Integer | Matchday of the league competition
home_team_id | UUID | _Foreign Key (Clubs)_: Designated home team
away_team_id | UUID | _Foreign Key (Clubs)_: Designated away team
home_team | Clubs | Reference to Club object
away_team | Clubs | Reference to Club object

## [Club Group Matches](#club-group)

The **ClubGroupMatches** data model inherits from the **Matches** data model and contains additional attributes related
to group stage matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
group_round | GroupRoundType | Name of the group stage round
group | String | Name of group, denoted as a letter or number
matchday | Integer | Matchday of the group phase of the competition
home_team_id | UUID | _Foreign Key (Clubs)_: Designated home team
away_team_id | UUID | _Foreign Key (Clubs)_: Designated away team
home_team | Clubs | Reference to Club object
away_team | Clubs | Reference to Club object

## [Club Knockout Matches](#club-knockout)

The **ClubKnockoutMatches** data model inherits from the **Matches** data model and contains additional attributes 
related to knockout stage matches.  These matches may be a single match or one of a series of multiple matches.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (Matches)_: Unique ID of football match
ko_round | GroupRoundType | Name of the knockout stage round
matchday | Integer | Matchday of the knockout tie (default 1)
extra_time | Boolean | Indicate match went to extra time (default False)
home_team_id | UUID | _Foreign Key (Clubs)_: Designated home team
away_team_id | UUID | _Foreign Key (Clubs)_: Designated away team
home_team | Clubs | Reference to Club object
away_team | Clubs | Reference to Club object

## [Club Match Lineups](#club-lineups)

The **ClubMatchLineups** data model inherits from the **Matches** data model and adds the club attributes in order to
link the players to the clubs participating in the match.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (MatchLineups)_: Unique ID of match lineup record
is_starting | Boolean | Indicate player in starting lineup (default False)
is_captain | Boolean | Indicate designated captain at start (default False)
match_id | UUID| _Foreign Key (Matches)_: Unique ID of match
team_id | UUID | _Foreign Key (Clubs)_: Team of player in match lineup
player_id | UUID | _Foreign Key (Players)_: Unique ID of player
position_id | Integer | _Foreign Key (Positions)_: Unique ID of player position
match | Matches | Reference to Matches object
team | Clubs | Reference to Club object
player | Players | Reference to Players object
position | Positions | Reference to Positions object

## [Club Match Events](#club-matchevents)

The **ClubMatchEvents** data model inherits from the **MatchEvents** data model and adds the club attribute in order 
to link teams to some match events.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (MatchEvents)_: Unique ID of micro event in match
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team to which micro event is associated
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period
x | Float | Normalized X coordinate on playing surface where micro event originated
y | Float | Normalized Y coordinate on playing surface where micro event originated
team | Clubs | Reference to Club object

## [Club Goals](#club-goals)

The **ClubGoals** data model is actually a read-only view that extracts micro events that contain `Goal` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (ClubMatchEvents)_: Micro event that contains a `Goal` action
action_id | UUID | _Foreign Key (MatchActions)_: The `Goal` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team credited with goal
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who scored goal
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period
x | Float | Normalized X coordinate on playing surface where goal occurred
y | Float | Normalized Y coordinate on playing surface where goal occurred

## [Club Penalties](#club-penalties)

The **ClubPenalties** data model is a read-only view that extracts micro events that contain `Penalty` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (ClubMatchEvents)_: Micro event that contains a `Penalty` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team credited with penalty
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who took penalty
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [Club Bookables](#club-bookables)

The **ClubBookables** data model is a read-only view that extracts micro events that contain `Card` actions -- a card
was shown to a player.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (ClubMatchEvents)_: Micro event that contains a `Card` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team of player shown card
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup who was shown card
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [Club Substitutions](#club-substitutions)

The **ClubSubstitutions** data model is a read-only view that extracts micro events that contain `Substitution` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (ClubMatchEvents)_: Micro event that contains a `Substitution` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team of player(s) substituted
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup involved in substitution
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period

## [Club Penalty Shootouts](#club-shootouts)

The **ClubPenaltyShootouts** data model is a read-only view that extracts micro events that contain `Shootout 
Penalty` actions.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (ClubMatchEvents)_: Micro event that contains a `Shootout Penalty` action
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
team_id | UUID | _Foreign Key (Clubs)_: Team of player taking penalty
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup taking penalty in shootout

## [Club Penalty Shootout Openers](#club-shootout-openers)

The **ClubPenaltyShootoutOpeners** data model describes the name of the club team that made the first kick in the 
match's penalty shootout. 

Attribute | Type | Description
----------|------|------------
match_id | UUID | _Foreign Key (PenaltyShootoutOpeners)_: Unique ID of football match
team_id | UUID | _Foreign Key (Clubs)_: Team that opened the penalty shootout
team | Clubs | Reference to Club object
