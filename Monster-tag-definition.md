Monsters can have customized fight values.
Monster stat tags can be found in quest books, single quests and icon packs.
Most of it is optional. The minimum tag you can use is this one:
`
<monsterstats 
 attack="3"
 defend="4"
 de_symbol="Walrus"
 name="Monster Lych"
 move="10"
 body="5"
 mind="4"
 heroscribe_symbol_id="my_icon_id"/>`

There are many optional stats you can define; so the maximum tag is this one:

`<monsterstats 
 attack="3"
 at_symbol="Skull"
 at_number="1"
 at_dmg_type=""
 at_reroll=""
 at_options=""
 
 defend="4"
 de_symbol="Walrus"
 de_options=""
 de_reroll=""
 list_of_spells=""
 type="undead"
 name="Monster Lych"
 move="10"
 body="5"
 mind="4"
 heroscribe_symbol_id="my_icon_id"/>`

In detail:
### Attack and defense
`attack` and `defend` stats.
These are mandatory.
Give a number and the model will use that many white dice to roll. You can also use some of the customized german dice, if you do so you can define them like `attack="WWBGO"` . Every letter stands for one die; so here you have two white, one black, one green and one orange die. Today we have these dice defined:

* G or g for green
* W or w for white
* U or u for blue (sorry :-) )
* B or b for black
* P or p for purple
* O or o for orange (the newer definition)
* Y or y for yellow

### Body
`body="5"` will assign 5 Body Points to the model. If missing, the model will have one body point.

### Mind
`mind="4"` will assign 4 Mind Points to the model. If missing, the model will have one mind point.

### Move
`move="10"` gives the model 10 squares movement range. If missing, the model will have 6.

### Name
mandatory: Give your model a name.

### heroscribe_id
mandatory: Choose a symbol to display this monster on the map.


### Symbols
Optional: You can define the used symbol in `at_symbol` and `de_symbol`. If nothing is given, for attack the "Skull" will be taken, for defense the "Walrus" (black shield, bunny...).

Possible values for these are: "Skull" for the skull, 
"white shield" or "shield" to use the shield; 
"black shield" or "Walrus" or "Bunny" to use the black symbol. It is case insensitive.

### Attacking model options
`at_number="1"` decides how often a model may attack during it's turn.

`at_dmg_type=""` Some effects deal "fire" damage or "ice" or "poison" damage. Completely optional, not taken into account anywhere except on some game cards ("this potion heals 2 BP of damage from poison"). If you want to put a keyword here, "fire", "ice", "air", "magic" and "poison" are good choices.

 `at_reroll=""` Some models can reroll certain results.** This is not yet implemented.**
if it will be implemented, it can have those values. "a" meaning one die, "all" meaning all dice meeting the condition.

* reroll a success
* reroll a mishap
* reroll a skull
* reroll a shield
* reroll a walrus
* reroll a die

* reroll all successes
* reroll all mishaps
* reroll all skulls
* reroll all shields
* reroll all walruses
* reroll all dice

`at_options=""` If omitted, the monster can deal a normal attack. Possible options are "diagonal", "ranged" (both implemented); "spells", "gang", "steal" (not yet implemented).
The effects of diagonal and ranged are depending on the room and the number of monsters in the room. Generally they allow more monsters to attack during each turn.

### Defending Model options
`de_options=""`
`de_reroll=""`