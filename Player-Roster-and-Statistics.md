## Player Roster
The Player Roster will be an array that consists of a maximum of **(MAX)** Player objects.

## Player
* name (Editable string)
  * Taken from one of two lists of names based on gender.
* gender (int)
  * Randomly selected, used for model.
* age (int)
  * Incoming freshmen are 14.
* skill (Skill)
  * Randomly generated Skill object that contains skills for all instruments.

## Skill
Skill contains all instrument skill values from 0.0-max (capped at 1.0)
* snare (float)
* snare_max (const float)
* tenor (float)
* tenor_max (const float)
* bass (float)
* bass_max (const float)
* cymbal (float)
* cymbal_max (const float)
* marimba (float)
* marimba_max (const float)
* vibraphone (float)
* vibraphone_max (const float)
* xylophone (float)
* xylophone_max (const float)
* glockenspiel (float)
* glockenspiel_max (const float)
* synth (float)
* synth_max (const float)

***

[Previous Page](Game-Overview) |
[Next Page](Rehearsal,-Skill,-and-Morale)