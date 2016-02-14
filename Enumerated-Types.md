**Enumerated Types** enforce validation rules within the Marcotti database without having to create extra models or 
ship data files.

The `value` fields are the values of the enumerated types; for example, `BodyPartType.left_foot` represents the left 
foot.  

The `name` field represents the string associated with the enumerated type's value.  The `name` is what populates the
 validation fields in the data files that are read into the database.
 
In case the `name` field isn't descriptive enough, the `description` field contains more information.  Most of the 
time, the `name` and `description` fields are the same, so the `description` field is added only where necessary.

* [Action Type](#action-type)
* [Confederation Type](#confederation)
* [Group Round Type](#group-round)
* [Knockout Round Type](#knockout-round)
* [Modifier Category Type](#modifier-category)
* [Modifier Type](#modifier)
* [Name Order Type](#name-order)
* [Position Type](#position)
* [Surface Type](#surface)
* [Weather Condition Type](#weather)


## [Action Type](#action-type)

The **Action** enumerated type describes the specific action that occurs within the match event of the football match.

Value | Name | Description
------|------|-------
start_period | Start Period | Kickoff to start match period
end_period | End Period | Referee declares end of match period
ball_pass | Pass | Attempted movement of ball between teammates
dribble | Dribble | Movement of player with ball at feet
cross | Cross | Ball played in from wide areas into penalty area
throwin | Throw-In | Overhead throw from touchlines to restart play
ball_out | Out of Play | Ball leaves the playing area (endline or touchline) and play is stopped
shot | Shot | Intentional striking of ball toward opposing goal
goal | Goal | You know this one
assist | Assist | Event led directly to a goal
penalty | Penalty | Penalty kick in match (**NOT** shootout penalty)
offside | Offside | Player in offside position
save | Save | Shot on goal saved by goalkeeper
foul | Foul | Infraction that results in a free kick
card | Card | Booking events
error | Error | Unforced mistake that results in a scoring opportunity
challenge | Challenge | An attempt to win the ball along the ground or in air
block | Block | Outfield player blocks away shot, cross, or pass
interception | Interception | Outfield player prevents pass from reaching target **and** maintains possession
clearance | Clearance | Ball hit away from defensive area or out of play while player under pressure
corner_kick | Corner Kick | Self-explanatory
free_kick | Free Kick | Indirect or direct kicks given after a foul
substitution | Substitution | Player substitution or withdrawal
shootout | Shootout Penalty | Penalty kick in a shootout tiebreaker

## [Confederation Type](#confederation)

The **Confederation** enumerated type describes the name of the international football confederation.

Value | Name | Description
------|------|-------
africa | CAF | Confederation of African Football
asia | AFC | Asian Football Confederation
europe | UEFA | Union of European Football Associations
north_america | CONCACAF | Confederation of North, Central American, and Caribbean Association Football
oceania | OFC | Oceania Football Confederation
south_america | CONMEBOL | South American Football Confederation
fifa | FIFA | International Federation of Association Football


## [Group Round Type](#group-round)

The **Group Round** enumerated type describes the names of rounds used in group stages of football competitions.

Value | Name
------|-----
group_stage | Group Stage
first_round | First Round
second_round | Second Round
third_round | Third Round
fourth_round | Fourth Round
final_round | Final Round
playoff | Playoff Group
championship | Championship Group
promotion | Promotion Group
relegation | Relegation Group


## [Knockout Round Type](#knockout-round)

The **Knockout Round** enumerated type describes the names of rounds used in knockout stages of football competitions.

Value | Name
------|-----
extra_prelim | Extra Preliminary Round
prelim | Preliminary Round
first_qualifying | First Qualifying Round
second_qualifying | Second Qualifying Round
third_qualifying | Third Qualifying Round
fourth_qualifying | Fourth Qualifying Round
playoff | Playoff Round
first_round | First Round
second_round | Second Round
third_round | Third Round
fourth_round | Fourth Round
fifth_round | Fifth Round
sixth_round | Sixth Round
seventh_round | Seventh Round
eighth_round | Eighth Round
round_64 | Round of 64 (1/32)
round_32 | Round of 32 (1/16)
round_16 | Round of 16 (1/8)
quarterfinal | Quarterfinal (1/4)
semifinal | Semi-Final (1/2)
final | Final
qualifying_final | Qualifying Final
prelim_final | Preliminary Final
grand_final | Grand Final


## [Modifier Category Type](#modifier-category)

The **Modifier Category** enumerated type describes the categories under which action modifiers are grouped.

Value | Name 
------|------
substitution | Substitution 
bodypart | Body Part 
goal_region | Goal Region 
shot_direction | Shot Direction 
field_sector | Field Sector 
play_outcome | Play Outcome 
setpiece_type | Set-piece Type 
shot_type | Shot Type 
foul_type | Foul Type 
card_type | Card Type 
shot_distance | Shot Distance 
goalkeeper | Goalkeeper Action
shot_outcome | Shot Outcome 
important | Important Play 
misc | Miscellaneous 


## [Modifier Type](#modifier)

The **Modifier** enumerated type describes the modifying information to event actions. 

Value | Name | Modifier Category
------|------|------------------
chest | Chest | Body Part 
foot | Foot | Body Part 
hand | Hand | Body Part 
head | Head | Body Part 
left_foot | Left foot | Body Part 
right_foot | Right foot | Body Part 
other_body_part | Other body part | Body Part 
unknown_body_part | Unknown body part | Body Part 
red | Red | Card Type 
yellow | Yellow | Card Type 
yellow_red | Yellow/Red | Card Type 
center_flank | Center Flank | Field Sector 
center_goal_area | Central Goal Area | Field Sector 
center_penalty_area | Central Penalty Area | Field Sector 
left_byline | Left Byline | Field Sector 
left_channel | Left Channel | Field Sector 
left_flank | Left Flank | Field Sector 
left_goal_area | Left Goal Area | Field Sector 
left_penalty_area | Left Penalty Area | Field Sector 
left_wing | Left Wing | Field Sector 
own_half | Own Half | Field Sector 
penalty_spot | Penalty Spot | Field Sector 
right_byline | Right Byline | Field Sector 
right_channel | Right Channel | Field Sector 
right_flank | Right Flank | Field Sector 
right_goal_area | Right Goal Area | Field Sector 
right_penalty_area | Right Penalty Area | Field Sector 
right_wing | Right Wing | Field Sector 
dangerous | Dangerous play | Foul Type 
encroachment | Dead ball encroachment | Foul Type 
delay_restart | Delaying restart | Foul Type 
dissent | Dissent | Foul Type 
over_celebration | Excessive celebration | Foul Type 
handball | Handball | Foul Type 
handball_block_goal | Handball denied obvious scoring opportunity | Foul Type 
holding | Holding | Foul Type 
off_ball | Off-ball infraction | Foul Type 
verbal_abuse | Offensive/abusive language or gestures | Foul Type 
repeated_fouling | Persistent infringement | Foul Type 
professional | Professional foul | Foul Type 
reckless | Reckless challenge | Foul Type 
serious_foul_play | Serious foul play | Foul Type 
simulation | Simulation | Foul Type 
spitting | Spitting | Foul Type 
field_unauthorized | Unauthorized field entry/exit | Foul Type 
unknown_foul | Unknown Foul | Foul Type 
unsporting | Unsporting behavior | Foul Type 
violent_conduct | Violent conduct | Foul Type 
lower_center | Lower Center | Goal Region 
lower_left | Lower Left | Goal Region 
lower_right | Lower Right | Goal Region 
upper_center | Upper Center | Goal Region 
upper_left | Upper Left | Goal Region 
upper_right | Upper Right | Goal Region 
block | Block | Goalkeeper Action
catch | Catch | Goalkeeper Action
deflect | Deflect away | Goalkeeper Action
fumble | Fumble | Goalkeeper Action
kick_away | Goalkeeper kick away | Goalkeeper Action
parry | Parry | Goalkeeper Action
punch | Punch | Goalkeeper Action
smother | Smother | Goalkeeper Action
tip_over | Tip over bar | Goalkeeper Action
anti | Anti KPI | Important Play 
kpi | KPI | Important Play 
free | Undefended | Important Play 
crowd_disturbance | Crowd disturbance/invasion | Miscellaneous 
restart_play | Play restarted | Miscellaneous 
player_injury | Player injury stops play | Miscellaneous 
result_ball_out | Ball Out | Play Outcome 
result_clearance | Clearance | Play Outcome 
result_cross | Cross | Play Outcome 
result_foul | Foul | Play Outcome 
result_free_kick | Free Kick | Play Outcome 
result_open_play | Open Play | Play Outcome 
result_pass | Pass | Play Outcome 
result_penalty | Penalty | Play Outcome 
result_shot | Shot | Play Outcome 
attacking | Attacking | Set-piece Type 
defending | Defending | Set-piece Type 
direct | Direct | Set-piece Type 
indirect | Indirect | Set-piece Type 
far_post | Far post | Shot Direction 
inswinger | Inswinger | Shot Direction 
near_post | Near post | Shot Direction 
outswinger | Outswinger | Shot Direction 
wide_left_post | Wide of left post | Shot Direction 
wide_right_post | Wide of right post | Shot Direction 
blocked | Blocked | Shot Outcome 
goal | Goal | Shot Outcome 
bar | Hit crossbar | Shot Outcome 
wall | Hit defensive wall | Shot Outcome 
post | Hit post | Shot Outcome 
mishit | Mishit | Shot Outcome 
over | Over crossbar | Shot Outcome 
saved | Saved | Shot Outcome 
wide | Wide of posts | Shot Outcome 
tap_in | Close-range redirection | Shot Type 
curled | Curled | Shot Type 
deflected | Deflected | Shot Type 
floated | Floated | Shot Type 
scramble | Goalmouth scramble | Shot Type 
half_volley | Half-volley | Shot Type 
header | Header | Shot Type 
lob | Lob | Shot Type 
overhead_kick | Overhead kick | Shot Type 
placed | Placed | Shot Type 
power | Power | Shot Type 
shot_corner | Shot from corner kick | Shot Type 
shot_counter | Shot from counterattack play | Shot Type 
shot_freekick | Shot from free kick | Shot Type 
shot_throwin | Shot from throw in | Shot Type 
volley | Volley | Shot Type 
injury | Injury | Substitution 
sub_off | Subbed off | Substitution 
sub_on | Subbed on | Substitution 
tactical | Tactical | Substitution 
withdrawal | Withdrawal | Substitution 


## [Naming Order Type](#name-order)

The **Name Order** enumerated type describes the naming order conventions for people's names.

Value | Name | Description
------|------|-------
western | Western | Western order (`first` `last`)
middle | Middle | Western order with middle name (`first` `middle` `last`)
eastern | Eastern | Eastern order (`last` `first`)


## [Position Type](#position)

The **Position** enumerated type describes the categories of football player positions.

Value | Name | Description
------|------|-------
goalkeeper | Goalkeeper | 
defender | Defender |
midfielder | Midfielder |
forward | Forward |
unknown | Unknown | Unknown position


## [SurfaceType](#surface)

The **Surface** enumerated type describes the type of playing surface.

Value | Name | Description
------|------|-------
natural | Natural | Natural surface
artificial | Artificial | Artificial surface
hybrid | Hybrid | Hybrid (natural+artificial) surface


## [WeatherConditionType](#weather)

The **Weather Condition** enumerated type describes the predominate weather conditions as defined by the US National 
Weather Surface (NWS/NOAA).

Value | Name
------|-----
clear | Clear
partly_cloudy | Partly Cloudy
mostly_cloudy | Mostly Cloudy
few_clouds | Few Clouds
dry_hot | Hot and Dry
humid_hot | Hot and Humid
overcast | Overcast
fog | Fog/Mist
light_rain | Light Rain
rain | Rain
heavy_rain | Heavy Rain
windy_clear | Clear and Windy
windy_mostly_cloudy | Mostly Cloudy and Windy
windy_partly_cloudy | Partly Cloudy and Windy
windy_overcast | Overcast and Windy
flurries | Snow Flurries
light_snow | Light Snow
heavy_snow | Heavy Snow

