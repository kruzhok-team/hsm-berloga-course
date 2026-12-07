[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 9. Programming tournament

In this module we will learn how to organize a *programming tournament* in the game "Apiary
Defence". A programming tournament in the game can be a sporting event — essentially,
esports — with winners and prizes, but a tournament can also be seen as a special competitive
format in education, where participants can test their real knowledge in a competitive
environment.

## What kinds of tournaments are there?

Tournaments can be *individual* or *team-based*, where a team of participants shares one
device. Here we will look at examples of the team format, because it encourages discussion
inside the team and creates an environment for growth: working at a shared device, the
participants have to agree on different hypotheses and versions, draw diagrams, and come
to common decisions.

A tournament involves a common task or challenge, equal conditions for all
participants, and transparent criteria for choosing the winners. "Apiary Defence" itself
does a good job of giving everyone the same starting conditions. You only need to prepare
the environment and delete all previously created programs, so that the participants create
their programs during the tournament.

You could play the game for speed or choose the winner by the number of waves completed.
But it is much more interesting to set tasks that push the participants toward more
advanced programming in the game.

The simplest class of tournament tasks is *resource-saving tasks*. An example of such a
task: complete the first level of the game spending as little energy honey as possible. To
solve this task, the participants will have to write more complex programs that implement
more sophisticated tactics, for example, take into account the type and number of enemies
on the field, make their drones work together, and so on. With smarter drones, you can
defeat the enemy with fewer drones and thus spend less energy honey during a wave on
building new drones and replacing losses.

![Energy honey and base integrity in the game interface](images/apiary-wave-honey.png)

*Labels:* **Волна 1/15** — Wave 1/15; **Врагов 12** — Enemies: 12; **+30** — +30 energy honey; **10** (cross) — base integrity (health): 10; 
**100** (honeycomb) — energy honey: 100.

*How do you choose the winners for such a task?* The available energy honey is shown in the
upper left corner of the game interface, below the base integrity ("health") value. The
simplest way is to *compare the energy honey at the start of the very last wave of the
level*. If the energy honey is equal, you can take into account how fast the level was
completed, the remaining base integrity, or the smaller number of drones in the last wave.
This way of choosing the winner has a serious drawback: if you compare the energy honey
only in the last wave, the previous waves can be played with deliberately many drones, and
the extra drones can be sold before the last wave starts. In other words, the score will
be biased toward completing only the last wave.

Therefore, we recommend a more complex but fairer way of counting the energy honey each
participant spends: *record the amount of energy honey the participants spend in each wave, and
add up the results when the level is completed*.

The honey spent in a wave is the total cost of all the drones placed on the field in that
wave and their upgrades. This will push the participants to use as few cheap drones as
possible in all the waves, and will also make them take care of their drones and use more
sophisticated algorithms for them. Most likely, you will need a table to keep the data for
all the teams. The table lets you not only find the winners but also rank all the teams at
the end of the tournament.

## How to organize a tournament?

Now that we have looked at one tournament option in detail, let us go through the main
steps of organizing and running a tournament.

### 1. Approving the rules

The tournament rules define and approve its key parameters:

- *Participants.* School students or university students, the allowed ages, grades; other
  restrictions on the tournament participants.
- *Number of stages.* Whether the tournament has several stages, for example, a qualifying
  round and a final, or only one stage.
- *Difficulty levels and leagues.* If the participants' skill levels differ a lot, it may
  be worth splitting them into a beginner league and an advanced league that compete
  independently, with tasks of different difficulty. Here it is also important to decide
  how the participants will be assigned to the leagues — by formal requirements, by choice,
  or by the results of a preliminary selection.
- *Tournament dates.* Solving the task can take from one and a half to three hours. It is
  important to decide when the qualifying stage will take place (in person or online) and
  how much time will pass before the final task.
- *Tournament organizers.* Who is on the organizing committee and what each organizer is
  responsible for.

### 2. Choosing the task

Besides the resource-saving task discussed above, you can take one of the tasks developed
for "Apiary Defence" as the tournament task, or come up with your own one. Let us briefly look
at a few tasks from this set that suit a tournament well and can be used either on their
own or as an additional condition for the resource-saving task:

1.  **"'Staplers', forward!"** *Complete the first level of the game using only "Stapler"
    drones*. Even beginners who are just starting to modify programs in "Apiary Defence"
    can manage this task. This class of tasks is good at encouraging programming, because
    the "Stapler" is a tactically very interesting drone with a weak default program. You
    can use harder versions of this task:
    1.  *Complete the first level of the game using only three "Stapler" drones.*
    2.  *Complete the "Tutorial" level using only one "Stapler" drone.*
    3.  *Complete the second or even the third level of the game using only "Staplers".*

2.  **"A job for everyone".** *Complete the first level of the game using drones of all
    types in every wave.* This means that the participants need to use at least one drone
    of each type in every wave: "Autoborder", "Stapler", "Smoker", and "Generator". This is
    a harder task for more advanced participants. Solving it requires knowledge of the characteristics  
    of each drone type, as well as of the tactical moves needed to coordinate them.

3.  **"Decoy Drone".** *Complete the first level of the game using at least one non-combat drone  
    that draws the enemies to itself in every wave.* We already explored this
    tactic in the previous modules, here it is presented as a tournament task. Since one of
    the drones draws the enemies to itself, the other drones can attack the enemy drones
    freely. In this case the participants will need to think through and
    implement the smartest possible movement algorithm for the "Decoy Drone", including
    learning to go around obstacles, avoid damage, and so on.

### 3. Preparation

First of all, open a registration form for participants or teams. You can use 
the [*"Talent" platform*](https://talent.kruzhok.org/) *(content in Russian)* of the NTI Circle Movement 
(the network of technical clubs of the National Technology Initiative, NTI). 
This gives you automatic analytics and the ability to generate certificates for participants
and winners, which may later bring the participants extra points for individual
achievements when they apply to university (Russian universities add such points to the
admission score).

You need to arrange a suitable room and equipment for the tournament. The room must meet
the requirements of the rules. "Apiary Defence" can be run on desktop computers, tablets,
or mobile phones. Install the latest available version of the game at the participants'
workstations (the desktop version can be downloaded from the [*website with materials about
programming in Berloga*](https://platform.kruzhok.org/program) *(content in Russian)*, the mobile
versions from the [*game website or RuStore*](https://www.rustore.ru/catalog/app/org.kruzhok.apiarydefence)
*(content in Russian)* (RuStore is a Russian app store)). If the participants use their own devices,
make sure this does not break the equal conditions of participation.

Finally, make sure the participants are familiar with the tournament rules. Before the
start, hold a briefing on the rules. You can also set up a chat for quick communication
with the participants.

### 4. Recording the results

As a rule, the results are recorded manually by the members of the organizing committee.
But if your tournament is very complex, the results can be double-checked using screen
recordings of the game, which the participants should make throughout the whole
competition.

## Notes for the teacher

A tournament can be not just a bright event at your school or club, but also a tool in the
teacher's hands. Let us look at the two main ways of using a tournament in teaching.

The first way is for students to discover the limits of their knowledge through the tournament. 
During the tournament, students notice how far their solutions fall behind the
others or, on the contrary, get ahead of them. In this case it is very important to review
the best solutions after the tournament. The winning participants or teams should present
their solutions to the whole group in detail: which approaches and algorithms they used,
how they shared the roles in the team, and so on.

The second way is to use the tournament as an assessment tool. By analyzing the tournament
results and the programs the participants created, the teacher can find out how well the
participants have mastered programming, as well as special patterns typical of this
particular club. For example, whether or not the students name their states,
which modules they use most often, how well they know the system of drone modules at all,
how original the participants' programs are and how much they differ from the default
programs. Finally, the teacher can get objective statistics about the course of the
tournament: how much time each person spent in the diagram editor, which characters they
used, and which programs they created.

In the next module we will look in more detail at the format and content of such an
assessment of how well students have mastered state machine programming.
