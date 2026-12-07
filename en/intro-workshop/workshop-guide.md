[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# Hands-on workshop "Getting started with programming in Berloga"

## Lesson description

This script of a 90-minute lesson for school students in grades 5–8 helps them build a first understanding of autonomous control in practice. The students learn the basics of
event-driven programming through the video game "Berloga: Apiary Defence", where they
have to help the bears defend themselves against cyber-insects.

The materials are available under the Attribution-NonCommercial 4.0 International license
(CC BY-NC 4.0). For non-commercial use, you may download, copy, and distribute them, as
well as adapt them and create new materials based on them, provided that you refer to the
non-commercial terms and the source and indicate any changes you have made.

## Expected outcomes

- An ability to tell control apart from programming, using the game as an example: experience of
  tactical control in the game and recognizing the need for programming in a game situation
- The concept of automation in control, using the game as an example. The basics of the
  drone control algorithm in the game
- A first idea of event-driven programming: a preliminary introduction to the concepts of
  "state", "event", and "action" in the context of the game
- A first acquaintance with the setting of the Berloga world

## Required equipment, software, and supplies

To run the lesson, you need:

1.  A personal computer (one for every two students) with at least the following
    specifications:

    - processor: Intel Core i3-12 120, AMD Ryzen 3 3100, or equivalent
    - screen resolution: 1,366 × 768 or higher
    - RAM: 4 GB or more
    - storage: 256 GB
    - operating system: Windows or Linux

2.  The video game "Berloga: Apiary Defence" installed on the computer. You can download the
    game at [https://platform.kruzhok.org/apiary](https://platform.kruzhok.org/apiary) *(content in Russian)*

3.  A personal computer for the teacher and a projector

## Lesson structure

| Stage | Time | Activity |
|----|----|----|
| 0. Preparation | 10 minutes | Setting up the workstations, forming pairs |
| 1. Getting to know "Apiary Defence" | 15 minutes | Immersion in the context of the game, getting to know the game field interface, assigning the roles |
| 2. "The Tactician's era" | 25 minutes | Playing the "Tutorial" level, group discussion |
| 3. "The Programmer's era" | 25 minutes | Getting to know the program editor interface, building new programs for the drones, testing them on the field |
| 4. Reflection | 15 minutes | Group reflective discussion, summing up the lesson |

## Instructions for the mentor

### Stage 0. Preparation (10 min)

Before the students arrive, start the video game "Berloga: Apiary Defence" (English localization is available) on every computer and leave it on the character selection menu.

![The start screen of "Apiary Defence": the character selection
menu](images/apiary-start-menu.jpg)

When the students arrive, explain that today they will work in teams of two, and ask them
to sit down at the computers in pairs. If the participants don't know each other, invite
them to learn each other's names and to talk about their hobbies.

### Stage 1. Getting to know "Apiary Defence" (15 min)

*[Slide 1]*

Raise your hand if you like mobile or computer games. What games do you play?

Let's try to remember: has it ever happened that you learned something while playing a
game? What game was it, and what did you learn?

And what do you think: can a mobile game help you master advanced technologies?

Today I want to introduce you to the video game "Berloga: Apiary Defence". In the game, we
will help the bears protect their apiary from cyber-insects, and to do that we will need to
learn to program.

*[Slide 2]*

In the story of the game, trouble has struck Berloga, the world of intelligent bears: a
programmer made a mistake in the code of the cyber-insects, and now they attack apiaries to
steal the precious energy honey. We need to help the bears fight off the attacks by
programming agricultural drones.

The game has different characters; today we will play as the strong, armored Beekeeper
(*ПАСЕЧНИК*). Press the **Play** button (*ИГРАТЬ*) and then choose the "Tutorial" level
(*Обучающий уровень*).

*[Slide 3]*

![The game screen of "Apiary Defence"](images/apiary-game-window.jpg)

Here is the game screen:

- At the top are the **portals**: the locations from which the enemy cyber-insects will
  appear and head for our apiary.
- At the bottom is the **apiary**: our base, where the energy honey is stored and where we
  must not let the enemies in. You can keep track of its condition with the indicators in
  the upper left corner: the amount of energy honey we have and the health. If the
  apiary's health drops to zero, we can no longer resist the cyber-insects, and we lose.
- The apiary is defended by **units**, which are agricultural machines. Each has its own
  name (from bottom to top) — "Autoborder", "Stapler", "Smoker", and "Generator" — and its own
  features.
- In the upper right corner there are buttons that help you control the game: you can
  **start**, **restart**, and **speed up** the wave, and also exit to the menu.

*[Slide 4]*

But before we start playing, we need to divide the roles within the team. There are two
roles in our workshop:

- The **Tactician** is the manager, the "head" of the team. The Tactician decides how the
  drones should behave in the game to defend the apiary most effectively.
- The **Programmer** is the developer, the "hands" of the team. The Programmer will
  directly improve how the drones work by reprogramming them in a special language (HSM).

Decide in your teams who will be the Tactician and who will be the Programmer.

### Stage 2. "The Tactician's era" (25 min)

*[Slides 5–6]*

Now let's solve our first task in "Apiary Defence". The tasks are slightly different for
the Tactician and the Programmer.

> **Task 1-a (for the Tactician):** Complete the "Tutorial" level of the game using only
> "Stapler" drones. Explain:
>
> 1)  The strengths and weaknesses of this drone.
>
> 2)  What could be improved in how this drone works to complete the level.

> **Task 1-b (for the Programmer):** Analyze how the drones controlled by the Tactician
> work. Explain their operating logic and try to draw it as a diagram.

![Where the "Stapler" drone is on the field](images/stepler-on-field.jpg)

![What the "Stapler" drone looks like](images/stepler.png)

> **NB!** To complete the "Tutorial" level, the students will need to show some managerial
> ingenuity. "Stapler" drones have a ranged attack and weak armor, so they are quickly
> destroyed on the field. If the students cannot overcome this difficulty, draw their
> attention to the following:
>
> 1.  They can always restart the last wave they played and play it again with the drones
>     placed differently. To do this, press the corresponding button ![restart
>     wave](images/icon-restart-wave.png) (the curved arrow).
>
> 2.  When placing the drones, they can take into account the visibility (*ВИДИМОСТЬ*) and
>     action (*ДЕЙСТВИЕ*) zones during combat (they are shown when you click a drone during
>     combat)
>
> 3.  They can use special buttons that help in combat:
>
>     - calling the bear character onto the field ![call the bear](images/icon-call-bear.png)
>     - activating the special ability of the drone
>       ![special ability](images/icon-special-ability.png)

*[Slide 7]*

**NB!** Discuss the possible answers to the questions with the students.

First listen to the Tacticians and write down their answers. The most likely answers are:

| Question | Possible answer |
|----|----|
| 1. What are the strengths and weaknesses of the "Stapler"? | Strength: attack range (it starts firing from far away)<br>Weakness: low health (it is quickly destroyed when attacked) |
| 2. What could be improved in how this drone works to complete the level? | • The "Stapler" is vulnerable to damage: retreat when badly damaged;<br>• The "Stapler" has a ranged attack and is vulnerable to damage: retreat from the enemy while still firing;<br>• It is hard to coordinate many "Staplers" by hand: switch on the "special ability" automatically;<br>• At the start, the drones are too far from the enemy: drive toward the enemy but keep a distance;<br>• The enemies can get around the "Staplers": fall back to the base if an enemy comes near it;<br>• The enemies vary in difficulty: concentrate the ranged fire of several "Staplers" on one target. |

Then listen to the Programmers. Identify the general patterns in how the drone works 
(reactions to enemies, the sequence of its actions, the factors that affect its behavior)
and outline the typical operation of the drone (for example, as a flowchart or a sequence
of commands).

### Stage 3. "The Programmer's era" (25 min)

Now let's try to bring one of our improvements to life — namely, retreating from the enemy
while still firing.

*[Slide 8]*

> **Task 2 (for the teams):** Change the default program of the "Stapler" so that it
> retreats from the enemy drones without letting them deal damage.

The built-in program editor is the main secret of "Apiary Defence". Here you can program
the drones so that they act differently. Let's learn how to do it.

*[Slide 9]*

When you placed a "Stapler" on the field, you may have noticed that a special panel opens
in the lower right corner. It shows important descriptions and characteristics of the unit
that we might have missed in the game itself. But right now we are interested in the
**Programming** button (*cd:/*), which opens the program editor of the "Stapler".

![The information panel of the "Stapler" drone](images/stepler-info-panel.jpg)

*Labels:* **ДЕЙСТВИЕ** — weapon action area; **Степлер** — "Stapler"; **ОЗ** — health; **Программа: СТЕПЛЕР** — Program: STAPLER; **cd:/** — programming button; **На максимум** — To the max (removes the safe pressure limiter of the compressor and significantly increases the drone’s rate of fire).

*[Slide 10]*

We are now in the program editor.

![The default program of the "Stapler" drone](images/stepler-program-default.jpg)

**(if the participants are familiar with programming) Question:** Doesn't the way the
program is shown here seem unusual to you? What looks unfamiliar?

In the world of Berloga, systems are programmed in a special language: the language of
state machines. Each rectangle with rounded corners is a particular state of the drone.
States describe the behavior of the unit: a "mode of operation" in which only certain
actions are performed. The default program of the "Stapler" has four states: `Scan`, in
which it searches for a target, and the composite state `Combat`, which contains two more
nested states, `Approach` and `Attack`.

For the "Stapler" to move from one state to another, some event must occur. In the editor,
these events are shown as yellow frames on the arrows. For example, the transition from the
`Scan` state to the `Approach` state happens when the `Scaner.TargetAcquired` event
(*Сканер.ЦельПолучена*) occurs.

Let's take a closer look at the editor interface so that we can change the program on our
own.

*[Slide 11]*

![The elements of the program editor interface, using the program of the "Stapler" as an
example](images/program-editor.png)

- In the center is the body of the program, which contains all the states and events.
- To edit it, we use the panel on the right side of the screen: there you can edit events,
  add new states and commands, and delete commands.
- On the left side of the screen we can save the edited program to transfer it to other
  units, and also load programs we created earlier.
- At the top of the screen you can exit the editor, rename the program you are working on,
  and save the changes.

Now let's try to edit the program so that the "Stapler" keeps its distance from the enemy.

*[Slides 12–13]*

**Steps to create the program**

1.  Create a new state in which the drone will retreat

2.  Using the pop-up menu (press and hold the state), rename it to `Distance`, and then drag
    it into the `Combat` state, since the drone will have to retreat during combat

3.  Now add an event and a command that make the drone retreat from the target

4.  First choose the event that will trigger the actions of the drone: in the `General`
    module (*Общие*), the `Entry` event (*Вход*) fires every time the drone enters this
    state

5.  Choose the command that will be executed on this triggering event: `MoveFromTarget`
    (*ДвигатьсяОтЦели*) of the `Navigation` module (*МодульДвижения*). The `Distance` state
    now means that the drone moves away from the target

6.  Drag the plus sign to draw a transition arrow from the `Attack` state to the `Distance`
    state

7.  Select the transition arrow (it turns yellow) and press the **Edit** button
    (*Редактировать*) to choose a suitable event. When the other modules offer no
    ready-made events, it is convenient to use an event of the `Timer` module (*Таймер*).

    In the `Timer` module, choose the `Tick` event (*Тик*), which fires 5 times per second.
    Set the condition (*Условие*) under which the event will change the state.

    In the `TargetAnalyser` module (*АнализаторЦели*), choose the value `DistanceTo`
    (*ДистанцияДоЦели*) ≤ 20, i.e. when the enemy is no more than 2 cells away from the
    drone

8.  After that, create the reverse transition: if your drone has moved too far away
    (> 25), return it to the `Attack` state

9.  Save the program so that you can change it later and apply it to other "Staplers".
    Give the program a new name so that you don't lose it later

10. Ready to play!

*[Slide 14]*

> **Final task:** Now try to complete the "Tutorial" level to the end, placing "Staplers"
> with the updated program on the field (now in any number). Try to keep as much energy
> honey as possible by the end of the game.

### Reflection (15 min)

For the final reflection, the teacher can ask the following questions:

- How do the positions of the Tactician and the Programmer differ in the game? What do they
  work with? What tools do they use?
- What did you control in the game? What were the goals and conditions of control?
- How does direct control of a drone differ from autonomous control? What examples of
  autonomous control in real life can you give?
- What difficulties did you face while playing the game? While reconstructing the logic of
  the program?

## Materials for mentors

- [Presentation](slides/workshop-slides.pdf)

Other recommended materials for a deeper dive:

- Programming in Berloga — <https://platform.kruzhok.org/programming> *(content in Russian)*
- Online course "Programming autonomous systems using the game 'Berloga: Apiary
  Defence'" — <https://www.lektorium.tv/programmirovanie-avtonomnyh-sistem> *(content in Russian)*

## Materials for participants

Additional materials:

- The comic "Cyber-Apiary" — <https://platform.kruzhok.org/comics> *(content in Russian)*. You can
  print it and hand it out to the students during the lesson.
- A guide to programming in "Apiary Defence" — <https://disk.yandex.ru/i/0wbqD1ulqyujCA> *(content in Russian)*. You can print it and hand it out to the students after the lesson.
