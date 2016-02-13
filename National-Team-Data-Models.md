These data models are specific to the national team version of the Marcotti data schema.  In this case, the "clubs" 
are the countries that represent their respective national teams, so no **Clubs** data model is needed.

* [NationalFriendlyMatches](#national-friendly)
* [NationalGroupMatches](#national-group)
* [NationalKnockoutMatches](#national-knockout)
* [NationalMatchLineups](#national-lineups)
* [NationalGoals](#national-goals)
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
team_id | UUID | _Foreign Key (Countries)_: Team of player in match lineup
team | Countries | Reference to Country object

## [National Goals](#national-goals)

The **NationalGoals** data model inherits from the **Goals** data model and adds the country attributes in order to 
credit a specific team with the goal event.

Attribute | Type | Description
----------|------|------------
id | UUID | _Foreign Key (MatchLineups)_: Unique ID of goal event record
team_id | UUID | _Foreign Key (Countries)_: Team credited with goal
team | Countries | Reference to Country object

## [National Penalty Shootout Openers](#national-shootout-openers)

The **NationalPenaltyShootoutOpeners** data model describes the name of the national team that made the first kick in 
the match's penalty shootout. 

Attribute | Type | Description
----------|------|------------
match_id | UUID | _Foreign Key (PenaltyShootoutOpeners)_: Unique ID of football match
team_id | UUID | _Foreign Key (Countries)_: Team that opened the penalty shootout
team | Countries | Reference to Country object

