If you would like to know _exactly_ what terms like "long range" or "enemy" mean in the context of Dwarf Fortress, scroll down to the bottom for an explanation.

This guide is a work in progress, and some of the spell entries are incomplete or out of date with the latest version of FoER

# Alteration

## Time Discipline
Speeds up the caster or their allies.  Nifty buffs, but their utility depends on the recipient being a competent combatant.

### Time Stutter (Apprentice)
Doubles speed and boosts several other statistics (including agility and skill rolls) for 100 ticks.  The duration is long enough to charge enemies and inflict some damage quickly, but it will not last past the opening moments of a fight.
* Apprentice - Has a fairly long cooldown (2000 ticks) and is self only.
* Adept - Has a much shorter cooldown (500 ticks).
* Master - Buffs allies (also 500 ticks).

### Time Dilation (Adept)
Gives a 20% boost to speed and similar increases to several other statistics.  Much less powerful than Time Stutter, but it doesn't have a painfully short duration.
* Adept - Permanent duration buff.  Yes this is awesome, but it makes up for the Antirobotics discipline being painfully narrow.
* Master - Ally buff with a rapid casting time (100 ticks) and a long duration (1000 ticks).

### Time Stop (Master)
Extreme speed boost (500%) and massive buffs to other statistics.  Lasts 200 ticks, and has an extremely long cooldown (5000 ticks).  Cannot be used at the same time as Time Stutter - they will be cast sequentially one after the other as each duration runs out.

## Telekinetic Discipline
This school contains various kinds of slows.  The debuffs are nasty, but they do not incapacitate or kill outright.

### Aether Bind (Apprentice)
Inflicts a flat 30% decrease on speed, skill rolls and a few attributes. Lasts 300 ticks.
* Apprentice - Attack spell with a range of 5.  1000 tick cooldown.
* Adept - Targets any enemies within 20 tiles.  Can be cast every 500 ticks.
* Master - Same as adept, but can be cast every 100 ticks.

### Slow (Adept)
A much stronger version of Aether Bind, this version reduces the same statistics by 70% and lasts for 5000 ticks.
* Adept - Attack spell with a 500 tick cooldown.
* Master - Long range enemy targeting spell with a 100 tick cooldown.

### Paralyze (Master)
Reduces speed to virtually nothing, and makes all skill rolls practically guaranteed to fail. Targets enemies at long range, 300 tick duration, 100 tick cooldown.  Technically speaking, it isn't actual paralysis in the strict technical sense, so it works against robots, undead and...well...pretty much anything.  Turrets and similar creatures will still be able to fire and use other interactions, though.

## Antirobotics Discipline
The downside is that this discipline only works against robots.  The upside is that it is very, VERY effective against them.  Be aware that cyberdogs and cybernetically augmented creatures are _not_ robots, and are not affected by the antirobotics discipline (robobrains are fair game, though, although they do possess apprentice level magic immunity).

### Disrupt Robot (Apprentice)
Inflicts minor bleed, horrific debuffs to several mental attributes, as well as a debuff to speed and physical attributes roughly halfway between Aether Bind and Slow.
* Apprentice - Attack spell, Lasts 2000 ticks, 1000 tick cooldown
* Adept - Spell targets enemies, 500 tick cooldown
* Master - Spell targets enemies at long range, 100 tick cooldown

### Disable Robot (Adept)
Straight up incapacitates a robot (renders them unconscious) for 2000 ticks.  
* Adept - Attack spell.  500 tick cooldown.
* Master - long range spell that targets enemies.  100 ticks cooldown.

### Overload Robot (Master)
Massively reduces a robots skills and speed, makes them crazed (and thus hostile to any nearby enemies) and inflicts horrific bleed for an extremely long period.  Not that the duration matters - the bleed is severe enough that anything hit by it will die fairly quickly.  Targets enemies at long range, and has a cooldown of 100 ticks.

# Conjuration

### Balefire Discipline
Essentially the radiation discipline, Balefire magic inflicts a variety of unpleasant effects at once.  It is one of the more powerful disciplines in terms of raw debuffing, but a large number of immune creatures and a delay between casting and the spell applying its full effect make this discipline somewhat situational.

### Balefire Infusion
This spell inflicts a variety of minor debuffs.  It lasts an unusually long time (300 ticks), but takes 100 ticks to build up to full effect.  Anything that is reasonably resistant to radiation (<=rad_3)is immune to this spell.  It only works on creatures that are part of the class "General Poison" i.e. most normal creatures, but not robots or most mutants. 
* Apprentice - Attack spell with 1000 tick cooldown
* Adept - Affects enemies, 500 tick cooldown
* Master - Affects enemies at long range, 100 tick cooldown

### Soul Rot
This spell is a much more debilitating version of balefire infusion.  The pain inflicted is sufficient alone to incapacitate most normal adversaries.  However, it also has a build up time (200 ticks), and lasts 1000 ticks.  Affects normal creatures and some mutants (General Poison and mut_3).  High end protective gear (RAD_2, which includes hazmat suits) gives immunity.
* Adept - attack spell, 500 tick cooldown
* Master - targets enemies at long range, 100 tick cooldown

### Baleful Spiritfire
This spell is a stronger, multi-bounding version of Soul Rot, that targets enemies at long range.  Creatures affected will begin radiating the spell to their allies after 100 ticks, at a rate of 1 victim per 20 ticks.  The spell has an enormous build up time, though (400 ticks), and doesn't begin to actually debuff the victim until the 100 tick mark.  However, the effects are so strong that virtually anything hit by it will be incapacitated once its effects are in full swing.  Cooldown of 100 ticks.  Most living creatures, mutated or otherwise (mut_3, mut_1 and general poison) can be affected.  Creatures with the best possible radiation protection (RAD_1, given by very few items and spells) are immune.

## Infusion
The infusion school focuses upon imparting undead characteristics to the caster or their allies.  Spells cast at allies last 3000 ticks, spells that apply to the caster are permanent and always on.   

### Rad Shield (Apprentice)
Protects the caster from radiation.  Very useful when fighting glowing ghouls, and protects against irradiated clouds.
* Apprentice - Gives RAD_2 (Same as a hazmat suit) permanently
* Adept - Gives RAD_1 (complete immunity to all radiation) and NOBREATHE permanently.
* Master - gives an ally RAD_1+NOBREATHE every 50 ticks

### Infused Unlife (Adept)
Gives an entire grab bag of minor undead characteristics, as well as massively boosting the caster's toughness, endurance and disease resistance.  The following tags are imparted: NO_DIZZINESS, NO_DRINK, NO_EAT, NO_FEVERS, NO_PHYS_ATT_RUST, NO_SLEEP, NONAUSEA, NOSTUN, NOBREATHE, PARALYZEIMMUNE, NOT_LIVING.  This means that the creature does not need to eat, drink or sleep, and is immune to pretty much all effects other than physical damage, fire, pain, exhaustion and nerve severance.  They can also survive (but are crippled by) having their upper spine severed, because the loss of breathing isn't fatal to them.
* Adept - Permanently buffs the caster
* Master - gives an ally the same protections every 100 ticks.

### Necrospirit (Master)
Boosts the caster's toughness, endurance and disease resistance even more. Gives the following tags: EXTRAVISION, NO_CONNECTIONS_FOR_MOVEMENT,NO_THOUGHT_CENTER_FOR_MOVEMENT, NOEXERT, NOPAIN, NOBREATHE, NOT_LIVING, NO_AGING, and removes HAS_BLOOD.  Together with Infused Unlife, this renders the caster immune to virtually all effects other than straight physical damage and fire, and removes most of the ways they can be crippled in combat (only severing, pulping and brain destruction pose any serious threat).

## Sanguimancy
This discipline focuses on manipulating the blood of foes.  It can be used to inflict massive short lasting bleed and is unusually effective at killing pony sized foes, but lacks the debuffing power of other offensive disciplines.

### Bloodlet (Apprentice)
Hits the victim with a staggeringly powerful bleed effect...for 1 tick.  An affected creature continues bleeding after the spell ends, but creatures naturally heal ongoing bleeding relatively quickly.  Only affects living creatures with blood.  Several castings are required to actually bleed a creature to death, and until a target actually dies this spell doesn't do much, but the spell duration is so short that a group of casters can land castings successively and kill a pony or griffon sized creature very quickly.  As such, it is best used en masse by groups of ponies to cull the leading waves of siege force.
* Apprentice - Short range attack spell.  1000 tick cooldown.
* Adept - Spell targets enemies.  500 tick cooldown.
* Master - Hits enemies at long range every 100 ticks.

### Crimson Gift (Adept)
Unusually, this spell gives the receiver's blood a contact syndrome that applies to the caster's enemies.  In effect, anything hostile that approaches the receiver in melee is at risk of severe bleeding and massive debuffing if they get the receiver's blood on them.  The effect is VERY powerful, but risky to utilize in practice since it involves your combat troops being wounded. Still, it makes valuable ponies more survivable, so it is worth something.  Note: this spell is experimental, and I am not sure if it even does anything.  Test it and tell me how it goes.
* Adept - Applies to the caster's blood.
* Master - gives an ally the contact syndrome in their blood every 100 ticks

### Exanguinate (Master)
Hits enemies with a much longer lasting bleed effect.  This will generally kill ponies outright, and _may_ kill griffons.  In any case, given that this will likely be followed up by a Bloodlet spell or two, most non-alicorn, non-robot sieging threats will go down quickly.  Unfortunately, this is not nearly impressive against larger creatures - something like a dragon will require about a dozen castings to kill, before which it is effectively operating at full capacity.  Has a fairly short range (5 tiles) and a moderate cooldown (250 ticks).

# Destruction

## Suffering Discipline
Inflicts pain.  Lots of it.  Unusually, this school allows for stacking castings of a spell on a single enemy.  Unfortunately, anything that is immune to pain doesn't care about this discipline.  Most spells have a buildup time before they function at full effect.

### Pain (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Torment (Adept)

* Adept - 
* Master - 

### Agony (Master)

## Disease Discipline
Very long lasting, delayed effect minor debuffs.  Only affects normal living creatures and some mutants (general poison and mut_3).  The Adept and Master versions are multi-bouncing - affected hostiles can spread the effects to their nearby allies (and those hostiles can also spread the effects). 

### Fever (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Affliction (Adept)

* Adept - 
* Master - 

### Plague (Master)


## Ruin Discipline
Spells of the ruin discipline attack their victim with raw destructive energy.  Spells of the ruin discipline work against all creatures who do not have magic immunity and impart a wide variety of relatively severe effects for their spell level.  However, they all have very short durations. 

### Sunder (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Rend (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Implosion (Master)

# Illusion School
Note - all offensive illusion spells only work against living creatures with a mind

## Trickery Discipline
Spells of the trickery school inhibit the ability of hostiles to harm allies and defend themselves by confusing their senses.  The effects of this discipline are inconsistent but powerful and long lasting.

### Disorientate (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Shadow Form (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Confusion (Master)


## Manipulation Discipline
Directly alters a victim's mind in order to weaken or incapacitate them.  They are relatively powerful, but have a short duration

### Daze (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Slumber (Adept)

* Adept - 
* Master - 

### Rage (Master)


## Horror Discipline
Imparts overwhelming negative emotions to a creature, and reduces their mental capacity.  A creature's ability to resist this discipline is partly dependent on training - a combatant with merely adequate level combat skills will be "gripped with mortal fear" or similar from even the weakest spell.  Elite combatants will usually have sufficient skill to shrug this discipline off (yes, even Cloak of the Nightmare).  Warning - griffons are highly trained bad-asses, and will not be phased by horror magic beyond the mental attribute debuffs.

### Frighten (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Fear (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Cloak of the Nightmare (Master)

# Restoration School

## Rejuvenation Discipline
Gives extreme recuperative abilities to a pony.

### Heal (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Tides of Wellbeing (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Regeneration (Master)
Hits whoever is targeted by it with a full-heal script.  It is somewhat unreliable in combat because casters won't prioritize wounded ponies, but still, free full healing (including limb regrowth).

## Vigor Discipline
Generally buffs the physical capabilities of ponies.

### Stoicism (Apprentice)

* Apprentice - 
* Adept - 
* Master - 

### Heroism (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Titan's Physique (Master)


## Protection Discipline
Protects things you like from dying to things you don't.

### Spell Guard (Apprentice)
Gives an adept level antimagic shield.  This is the only reliably available general purpose source of antimagic immunity you have.
* Apprentice - Gives the caster a permanent adept level antimagic shield
* Adept - 
* Master - 

### Steadfast Ward (Adept)

* Apprentice - 
* Adept - 
* Master - 

### Life Shield (Master)


## _Boring details of how spellcasting FFID works and some terminology stuff_
Fallout Equestria Redux has a fortress mode orientated Friend/Foe Identification (FFID) script that gives the AI a limited ability to distinguish allies from enemies for the purpose of spellcasting.  When the script runs each 20 ticks, all creatures are assigned dummy syndromes with the syndrome tags FFID_ALLY, FFID_ENEMY, FFID_NOT_ALLY and FFID_NOT_ENEMY.  All creatures will have either FFID_ALLY or FFID_NOT_ALLY *and* FFID_ENEMY or FFID_NOT_ENEMY. Fortress members (including mercs and pets) have FFID_ALLY and FFID_NOT_ENEMY. Creatures given the FFID_ENEMY and FFID_NOT_ALLY tags include siegers and attacking megabeasts. Wildlife and other neutral creatures get FFID_NOT_ALLY and FFID_NOT_ENEMY. Creatures that are given the ALLY tag also get an FFID tag interaction that they use against creatures they are fighting, marking those creatures as enemies (thus marking neutral creatures as enemies while in combat with them), and creatures marked thus are not assigned the FFID_NOT_ENEMY tag the next time the script runs.

For the purpose of spellcasting interactions, enemies are any creatures without the FFID_ALLY and FFID_NOT_ENEMY syndrome types, and Allies are any creatures without the FFID_NOT_ALLY and FFID_ENEMY tag.  Anything else is treated as neutral, and will not be targeted by either buffs or offensive spells that target enemies.

Attack spells use the [CDI:USAGE_HINT:ATTACK] token, which makes the AI only use the spell against creatures they are directly attacking.  Thus, they will not use it on anything they are not directly engaging, even if the spell is off cooldown.  They do *not* use the FFID system in any way, and may be used by hostile creatures (ranger scribes use a variation of adept disable robot, for example).  Unless specified otherwise, attack spells have a range of 5.

Unless specified otherwise, spells that target enemies have a range of 10 tiles.  Higher tier spells are sometimes described as long range - these have a 20 tile range.
