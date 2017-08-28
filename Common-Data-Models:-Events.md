The **Events** models capture the micro events that occur in the football match, such as ball touches, non-touch 
events, positional data, and explanatory data related to touch events.  Micro events are a combination of three 
components: _events_, _actions_, and _modifiers_.

Contents:

* [Match Events](#match-events)
* [Match Actions](#match-actions)
* [Match Action Modifiers](#match-action-modifiers)
* [Modifiers](#modifiers)


## [Match Events](#match-events)

The **MatchEvents** data model contain top-level data on the micro event, such as the following:

* Match time of the event
* The _(x,y)_-position where the event is located
* The action(s) that occur(s) during the event.

Match time is expressed in terms of the match period and the number of seconds elapsed in the period.

Match Period | Description
-------------|-------------
1 | First half
2 | Second half
3 | First extra time period
4 | Second extra time period
5 | Penalty kick shootout

The _(x,y)_-position is expressed in terms of normalized coordinates on a square pitch; i.e. length varies from 0.0 
to 100.0 and width from 0.0 to 100.0.  (This is one of the reasons why length/width dimensions are tracked for match 
venues in the Marcotti databases.)

![Normalized pitch diagram](normalizedsoccerpitch.png)

Attribute | Type | Description
----------|------|------------
id | UUID | Unique ID of the micro event
match_id | UUID | _Foreign Key (Matches)_: Football match in which event occurs
timestamp | String | ISO 8601 timestamp at which event was created by data provider
period | Integer | Match period
period_secs | Integer | Number of seconds elapsed in match period
x | Float | Normalized X coordinate on playing surface where micro event originated
y | Float | Normalized Y coordinate on playing surface where micro event originated

## [Match Actions](#match-actions)

The **MatchActions** data model captures actions that occur within micro events.  There is at least one action 
per event.  

Most actions involve a player touching the ball, but some actions, such as ball out of play or start/end of periods, 
do not. Actions contain normalized _(x,y,z)_-positions of the ball at the end of the micro event, which is only 
populated when a player touches the ball.  The _x_ and _y_ coordinates are normalized from 0.0 to 100.0; the _z_ 
coordinates are also normalized so that 1.0 is at the top of the crossbar.

Attribute | Type | Description
----------|------|------------
id | UUID | Unique ID of in-match action
event_id | UUID | _Foreign Key (MatchEvents)_: Micro event associated with action
lineup_id | UUID | _Foreign Key (MatchLineups)_: Player in match lineup
x_end | Float | Normalized X coordinate on playing surface where action ended
y_end | Float | Normalized Y coordinate on playing surface where action ended
z_end | Float | Normalized Z coordinate on playing surface where action ended
is_success | Boolean | Flag indicating success of in-match action, which connotes specific meaning (default True)

## [Match Action Modifiers](#match-action-modifiers)

The **MatchActionModifiers** data model contains contextual information to an action that occurs in a micro event.  
They describe information such as field region, body part used, foul type, or shot outcome.  Certain categories of 
modifiers are applicable with specific actions.

Attribute | Type | Description
----------|------|------------
id | UUID | Unique ID of contextual information related to in-match action
action_id | UUID | _Foreign Key (MatchActions)_: In-match action
modifier_id | Integer | _Foreign Key (Modifiers)_: Contextual information

## [Modifiers](#modifiers)

The **Modifiers** data model contains action modifiers and their categories.

Attribute | Type | Description
----------|------|------------
id | Integer | Unique ID of modifier
type | ModifierType | Description of modifier to in-match action
category | ModifierCategoryType | Modifier category
