[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 3. Getting to know "Apiary Defence"

In this course, we begin learning state machine programming through practice rather than theory, 
using the game ["Berloga: Apiary Defence"](https://platform.kruzhok.org/apiary) *(content in
Russian)*. It is available on Android phones as well as on Windows and Linux computers.

## "Apiary Defence" — an educational game

![The "Apiary Defence" backstory comic, part 1 *(content in
Russian)*](images/apiary-comics-1.jpg)![The "Apiary Defence" backstory comic, part 2 *(content in
Russian)*](images/apiary-comics-2.jpg)

The game takes place in the world of Berloga, a civilization of intelligent bears from the
future. According to the backstory comic
["Cyber-Apiary"](https://platform.kruzhok.org/comics) *(content in Russian)*, one day a bear
programmer made a mistake while developing intelligent helper wasps. Because of it,
terrible cyber-insects appeared that ravage apiaries and steal the most valuable resource
of the Berloga world — energy honey.

"Apiary Defence" is a strategy game in the tower defense genre. The game has two modes:
preparation, in which you place the drones and program them, and the battle with the
enemies, during which you can help the drones in some ways but can no longer change much of
their logic.

![The "Apiary Defence" game window in battle mode](images/apiary-game-window.jpg)

The figure shows the "Apiary Defence" game window in battle mode, during a clash with the
enemy. Each drone acts independently according to its program. Drones have a visibility
area and a weapon action area, and they can also use special abilities — activated manually
or by the program.

The basic tactical task of the game is to protect the apiary from enemy drones. This can be
done by placing the drones correctly, managing their special abilities, and programming them.
Each drone already has a default program that lets it defend the apiary quite decently. As
the levels go up, it becomes harder and harder to coordinate the drones manually. There are
more enemies, they become more dangerous, and new tactics appear. At this point, the player
will need to create their own programs to advance in the game.

## Tactician and Programmer in the game

When solving problems in "Apiary Defence", we will rely on two positions — the *Tactician*
and the *Programmer*. If you play alone, you will have to combine these positions. It is
more interesting to play in pairs, dividing and switching the positions.

![The positions of the Tactician and the Programmer](images/tactician-and-programmer.png)

The Tactician is the one who solves the practical task in the game — defends the apiary. To
do this, the enemy drones must be kept away from the apiary and destroyed. The Tactician
assesses the situation on the field and makes control decisions — when placing the drones and
after the next wave of enemies is launched.

The Programmer solves the applied task of improving how the drones work and has to answer
questions such as "what makes the drone work the way we need?", "which modules are best
suited for creating a particular program?", or "how can the program be made more
universal, more efficient, more complete, so that it covers all possible situations on the
field?"

During the game, you will have to switch between these two positions and synchronize their
work. Let us see what this looks like with an example.

### Problem
> Complete the "Tutorial" level (*Обучающий*) using only "Stapler" drones (*Степлер*). The
> Tactician and the Programmer will focus on different things: the *Tactician* needs not
> only to complete the level but also to figure out the strengths and weaknesses of the
> "Stapler" and how it could be used more effectively in battle. At the first stage, the
> *Programmer* is asked to watch from the side and to figure out and write down or draw how
> the "Stapler" works, how it behaves in battle, and how it makes decisions.

## Getting to know the programming interface
After completing the "Tutorial" level, it is useful for the Tactician and the Programmer to
share their conclusions. The Tactician can formulate the requirements for proper functioning of the drones, 
and the Programmer can explain the logic of their work and 
the limitations that need to be taken into account when creating programs.

This will allow them to swap places at the second stage — the Tactician gives way to the
Programmer, who can program the first, most urgent improvements to the drone's work.
For example, the "Stapler" stops while shooting at an enemy, which often leads to losing
the drone to the enemies' close-range attacks. It does not have to stop, since the
"Stapler" has a weapon with a fairly long range.

![The card of the "Stapler" drone](images/apiary-stepler-card.jpg)

*Labels:* **ДЕЙСТВИЕ** — weapon action area; **Степлер** — "Stapler"; **Программа: СТЕПЛЕР** — Program: STAPLER; **Форсаж** — Afterburner (removes the safe pressure limiter of the compressor and significantly increases the drone’s rate of fire); **cd:/** — programming button.

Therefore, the first improvement of the drone can be a change to its program that lets the
"Stapler" *retreat while attacking*.

To do this, you need to open the programming interface, which is available in placement
mode: select the drone and press the **Programming** button ![Programming
button](images/icon-program-button.png).

![The drone programming interface](images/apiary-program-editor.png)

The programming interface lets you change the default programs of the drones and create new
programs. Besides the functions for editing state machine diagrams, the programming window
also lets you save programs for future use and load programs created earlier.

The figure shows the main elements of a state machine diagram, which we will look at in
more detail in the next modules of the course. To change the program of the "Stapler" so
that it retreats from the enemy, it is enough to select the `Attack` state and add a new
command there, `Navigation.MoveFromTarget()` (*Навигация.ДвигатьсяОтЦели()*), that runs on
entering the state (`General` (*Общие*) → `Entry` (*Вход*) → `Navigation` →
`MoveFromTarget`). After saving the program, you can try it out on one or several
"Staplers". And after that, return to the discussion between the Tactician and the
Programmer about what else needs to be improved in the drones' work.

## Notes for the teacher

Now let us look at the content of the module through the eyes of a teacher: what can be
learned from the first experience of playing and programming in "Apiary Defence"? To do
this, let us look at how we worked. This is called *reflection*.

![A shared board for reflection](images/shared-board.png)

Reflection means stepping out of a situation and looking at it from the outside. To
reconstruct the content of the module together, we need to build a shared space to which
our attention will be directed (the so-called *board*, or "display of consciousness"). A
sheet of paper or a flipchart, a board on the classroom wall, or a board in a digital
service works best for this. We will use this board to create shared schemes — a space of
shared understanding.

In this module, we introduced work from two positions — the *Tactician* and the
*Programmer* — for a reason. This *teaching technique* is needed to see the difference
between these two activities. These are not just *roles*; the point is not how they behave
(for example, the Programmer taps on the keys of a laptop, while the Tactician ponders the
map). These are *activity positions*, which differ in their view of the world, in the
socially useful activity they perform, and in the cultural patterns they rely on in their
work. How can we see this? To do so, we need to return to the situation of *control*.

![Three engineer positions in a control situation](images/engineer-positions.png)

Let us look at playing "Apiary Defence" as a situation of *control*. *What* do we control
in the game, and for what *goal*? We control a system of drones to protect the apiary from
an invasion of enemies — cyber-insects. The programmed drones are separate elements of the
controlled system, similar to chess pieces. Since this is a real-time strategy game, all
the pieces move at the same time, as in real life, so the complexity rises sharply. We will
need programming to cope with this complexity.

The first position we introduced is the Tactician, or the *control engineer*. The Tactician
must reach the set goal using the available means — a technical system of programmed
agricultural drones. The drones do not work perfectly, but the control engineer needs to
study and use their strengths and the enemies' weaknesses.

The second position, the Programmer, corresponded to the *research engineer* in the first
half of the module: the Programmer's task was to reconstruct the principles of how the
drones work. The special feature of a researcher is that they observe the system from the
outside in order to describe its work objectively, evaluate the quality of the existing
solution, and create their own model.

Finally, the third position, the *development engineer*, was taken by the same Programmer
in the second half of the module, when the drones' work had to be changed and the drones
reprogrammed according to the control engineer's specification, so that this digital
control system would be more convenient and would better fit the control engineer's tasks.

While programming autonomous systems in this course, and when creating our own
cyber-physical systems in the future, we will keep returning to these three key engineer
positions.

When teaching programming, it is very important to discuss such schemes, even if they may
seem complicated at first. It is even more important that students learn to draw such
schemes on their own. That is why in this course we will switch between modes of work:
gaining our own experience in the game and trying to make sense of this experience, turning
off the monitors and drawing schemes on paper or on a board. The modern culture of
programming and a programmer's way of thinking cannot be formed without the ability to see
the world through schemes.
