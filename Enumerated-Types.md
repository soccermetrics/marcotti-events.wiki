**Enumerated Types** enforce validation rules within the Marcotti database without having to create extra models or 
ship data files.

The `value` fields are the values of the enumerated types; for example, `BodyPartType.left_foot` represents the left 
foot.  

The `name` field represents the string associated with the enumerated type's value.  The `name` is what populates the
 validation fields in the data files that are read into the database.
 
In case the `name` field isn't descriptive enough, the `description` field contains more information.  Most of the 
time, the `name` and `description` fields are the same, so the `description` field is added only where necessary.

* [BodypartType](#bodypart)
* [CardType](#card)
* [ConfederationType](#confederation)
* [FoulEventType](#foul)
* [GroupRoundType](#group-round)
* [KnockoutRoundType](#knockout-round)
* [NameOrderType](#name-order)
* [PositionType](#position)
* [ShotEventType](#shot-event)
* [ShotOutcomeType](#shot-outcome)
* [SurfaceType](#surface)
* [WeatherConditionType](#weather)


## [Bodypart Type](#bodypart)

The **Bodypart** enumerated type describes the parts of the body used to take shots or score goals.

Value | Name | Description
------|------|-------
left_foot | Left foot |
right_foot | Right foot |
foot | Foot | Don't know which one
head | Head |
chest | Chest |
other | Other | Body part other than feet, chest, or head
unknown | Unknown | Don't know which body part


## [Card Type](#card)

The **Card** enumerated type describes the type of disciplinary card shown to a player.

Value | Name | Description
------|------|-------
yellow | Yellow | Yellow card
yellow_red | Yellow/Red | Second yellow card
red | Red | Direct red card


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


## [Foul Event Type](#foul)

The **Foul Event** enumerated type describes the foul events that led to penalties and bookings.

Value | Name
------|-----
unknown | Unknown
handball | Handball
holding | Holding
off_ball | Off-ball infraction
dangerous | Dangerous play
reckless | Reckless challenge
over_celebration | Excessive celebration
simulation | Simulation
dissent | Dissent
repeated_fouling | Persistent infringement
delay_restart | Delaying restart
encroachment | Dead ball encroachment
field_unauthorized | Unauthorized field entry/exit
serious_foul_play | Serious foul play
violent_conduct | Violent conduct
verbal_abuse | Offensive/abusive language or gestures
spitting | Spitting
professional | Professional foul
unsporting | Unsporting behavior
handball_block_goal | Handball denied obvious scoring opportunity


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


## [ShotEventType](#shot-event)

The **Shot Event** enumerated type describes the events in which a shot on goal took place.

Value | Name
------|-----
unknown | Unknown
cross_fk | Cross from free kick
cross_ck | Cross from corner kick
cross_throw | Cross from throw-in
cross_open_play | Cross from open play
olympic | Direct from corner kick
free_kick | Direct from free kick
flick_ck | Flick on from corner kick
flick_fk | Flick on from direct free kick
flick_ifk | Flick on from indirect free kick
flick_throw | Flick on from throw-in
one_v_one | Through pass creates 1-v-1
scramble | Contested scramble
redirected | Close-range re-direction
deflection | Deflected shot
shot_6_box | Shot inside goal area
shot_18_box | Shot inside penalty area
shot_outside | Shot outside penalty area
rebound | Shot following rebound
giveaway | Shot following defensive giveaway
round_keeper | Maneuver around goalkeeper


## [ShotOutcomeType](#shot-outcome)

The **Shot Outcome** enumerated type describes the outcomes of a shot on goal.

Value | Name | Description
------|------|-------
goal | Goal |
miss | Miss | Not a goal (exact outcome unknown)
save | Save | Save by goalkeeper
wide | Wide of post | 
over | Over crossbar |
post | Hit post |
bar | Hit crossbar |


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

