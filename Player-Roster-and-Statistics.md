## School Roster

The school roster contains every student currently available to the indoor percussion program. The roster has a maximum capacity of `30` students.

At the beginning of each season, returning members age up, graduating seniors leave, and new freshmen and transfers join the roster.

## Active Line

The active line contains the students currently assigned to an owned instrument. Students who are not assigned to an instrument remain on the roster and may be moved onto the line later.

## Student

* name
  * A randomly generated, editable name selected from the game's name lists.
* gender
  * Used to select an appropriate character model and presentation details.
* grade
  * Students enter as freshmen and graduate after their senior season.
* [skill](#skill)
  * Contains the student's current skill and maximum potential on every instrument.
* morale
  * Represents the student's current satisfaction, motivation, and willingness to perform.
* relationships
  * Tracks meaningful connections with other students. **TBD**

## Grade

Students have four possible grades:
* Freshman
* Sophomore
* Junior
* Senior

Most students will enter as freshmen and leave after their senior year. However, some new students will arrive as other grades, and some will quit before they graduate.

It is preferable that students arrive as freshmen, so you can spend all four years increasing their skill level to as high as possible. 


## Skill

Each instrument has a current skill value from `0.0` to `1.0` and a potential value that caps how far that student can improve on that instrument.

* snare / snare_potential
* tenor / tenor_potential
* bass / bass_potential
* cymbal / cymbal_potential
* marimba / marimba_potential
* vibraphone / vibraphone_potential
* xylophone / xylophone_potential
* glockenspiel / glockenspiel_potential
* synth / synth_potential
* aux / aux_potential
* drumset / drumset_potential

## Preference

Each instrument has a preference value from `0.0` to `1.0`. It is initially randomly generated (with influence from skill), but can adjust up or down based on time spent on a certain instrument. For example, if a player has a low aux preference score, assigning them to aux will lower their morale score. However, practicing and performing on these instruments will increase their skill, which will slightly raise their preference.

* snare_preference
* tenor_preference
* bass_preference
* cymbal_preference
* marimba_preference
* vibraphone_preference
* xylophone_preference
* glockenspiel_preference
* synth_preference
* aux_preference
* drumset_preference

