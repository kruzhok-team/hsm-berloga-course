[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 6. Object-oriented programming

This module is devoted to *object-oriented programming*: we will see that controlling the
actions of the drones in the game "Apiary Defence" relies on exactly this approach to
modeling and programming. Before we move on to the objects in a program, let's look at the
third key element of state machines — *actions*.

## What is an action?

Let's look at the *actions* of drones in the game that are given in a state machine
diagram. The actions of a drone result from executing the *commands* of a drone's
subsystems. Commands are called on entry to or exit from states or when events occur. The
programmer who creates a state machine diagram can choose the way of describing the
actions in the program that is convenient, concise, and best suited to the problem at hand.

![The default "Stapler" program](images/stepler-program-default.png)

In state machine diagrams, we most often encounter actions *on entry* to and *on exit* from a
state (in the HSM standard, *entry behavior* and *exit behavior*). Entry actions run when
the state machine enters the state. For example, in the default program of "Apiary
Defence", entering the `Scan` state calls the command with an argument
`Scaner.FindRivalByDistance(min)` (*Сканер.ПоискПротивникаПоДистанции(мин)*). Exit actions
run when the current state is replaced by another one because an event has occurred. An
entry or exit action can consist of several commands executed one after another. Note that
in state machine diagrams, entry ![entry](images/icon-entry.png) and exit
![exit](images/icon-exit.png) — in the game, `General.Entry` (*Общие.Вход*) and
`General.Exit` (*Общие.Выход*) — are not events but special technical notations that let you
perform actions when states change.

![State machine diagram of the microwave with a grill](diagrams/6/microwave.svg)

The diagram of the microwave with a grill, which we already know, also shows commands
executed on entry to and exit from states. Here the text strings `entry/` and `exit/`
define the entry and exit actions, and the commands are written in C. On entry to the
`Heating` state, the statement `heater_on();` is executed, which turns the heater on, and on
exit from this state the heater is turned off. In the same way, on entry to and exit from
the `Door open` state, the lamp is turned on and off.

### Problem

> Create a program that makes the "Autoborder" drive to the opposite end of the field (as
> far as it can go) and then return to the base, whatever its starting position.

### Solution walkthrough

![The program that drives the drone as far as it can go](images/drive-forward-program.png)

A state machine diagram also lets you describe actions that run when events occur.
Actions can be performed on internal transitions, which are described inside states, for
example, on the `Navigation.MoveCompleted` event (*Навигация.ДвижениеЗавершено*)
![Navigation.MoveCompleted](images/icon-movement-done.png). The actions on an event can
also consist of a sequence of several commands.

In this example from the game "Apiary Defence", the program describes the drone moving
forward. On entry to the initial state, three commands are executed: the coordinates are
reset, a certain relative coordinate is set (150 units up), and the movement to the
coordinates starts. If this movement is completed, that is, the internal transition on the
corresponding event fires, the action on the event is performed: the drone lights the green
LED. If, however, the drone collides with an obstacle, the external transition on the
`Navigation.ObstacleCollision` event (*Навигация.ВстречаСПрепятствием*) fires, and the drone
goes to the `Drive to base` state, in which it returns home, and the action on the event no
longer happens.

In state machine diagrams, you can also describe actions performed on *external*
transitions when events occur. Such actions are drawn on the transition arrows after the
events and guard conditions.

Let's look at two "Stapler" programs in "Apiary Defence". In the first program (a), the
"Stapler" turns on the red LED on entry to the `Combat` state and turns it off on exit.

![Actions on entry to and exit from a state](images/stepler-led-entry-exit.png)

In the second program (b), the same actions are placed on transitions: the LED turns on when
a target is acquired and turns off when the target is lost or destroyed.

![Actions on transitions](images/stepler-led-transitions.png)

## A problem on the drone's path

### Problem
> Create a program that makes the "Autoborder" move along a rectangle.

### Solution walkthrough

![The program that moves the drone along a rectangle](images/stepler-square.png)

To write this program, you need to break the movement along a rectangle into a sequence of
four basic movements, for example, forward, right, down, left. Each of these movements can
have its own state, and the movement itself is done by the commands of the `Navigation`
module: `Navigation.SetCoordinate…` (*Навигация.ЗадатьКоординату…*) and
`Navigation.MoveToCoordinates` (*Навигация.ДвигатьсяПоКоординатам*). The sign that a
movement is over, and so that the state must change, is the `Navigation.MoveCompleted`
event.

Now let's return to the objects in "Apiary Defence". The game recreates a virtual environment 
populated by objects — autonomous systems, or drones. A drone can be thought of 
as a complex engineering device composed of subsystems, such as a weapon control subsystem 
or a navigation subsystem.

This decomposition can go further, because the subsystems themselves can also consist of
objects — instruments. For example, the subsystem responsible for the drone's orientation in
space and its movement can be arranged as in the figure:

![The drone's devices for orientation and movement](images/drone-devices.png)

For the drone to find its way in space and move purposefully, it needs a whole set of
devices:

- an accelerometer that helps keep the trajectory of movement;
- a rangefinder with a collision sensor that signals when the drone gets close to an
  obstacle;
- an engine and tracks that make it possible to change the direction of movement;
- and others.

The drone objects and their subsystems are connected to the control program. The program
contains calls to the commands of the drone's subsystems, which are represented in the
program as *module objects*.

![The Navigation module: events, commands, and parameters](images/navigation-module.png)

Let's look at the `Navigation` module of the drones in "Apiary Defence". This module can
raise events, for example, when the drone's movement is completed or when the drone collides
with an obstacle. The module also contains commands for resetting or setting coordinates,
for starting a movement towards a particular goal, or for stopping it. Besides, the
`Navigation` module can be described by a set of parameters. Some of them can be used directly 
in the program (for example, the last distance traveled, `LastMoveDistance`
(*ПоследняяДистанция*), or the speed of the drone, `Speed` (*Скорость*)), while others are 
internal parameters or constants of the drone (for example, its dimensions, which 
have to be taken into account when you create movement programs).

An example of using the `Navigation` module is a program in which the "Autoborder" drives
forward a given number of cells, for example, at the very beginning of a wave, or more
complex tactical programs in which the "Autoborder" has to move along a special path to
attract the attention of the enemy drones.

The approach to modeling and programming systems made up of objects and their interactions
that we have looked at is called *object-oriented programming*. In the game "Apiary
Defence", programming drones with state machines relies on this way of representing the
virtual world of the game and controlling the system of drones.

## A problem to solve on your own

### Problem
> Modify the program so that, if the drone's integrity is below 50 %, it returns to the base, repairs itself, and then goes back into combat.

## Notes for the teacher

This module is one of the most difficult in the course, because it involves modeling.
In Module 4, we already looked at the simplest way of modeling in programming:
naming variables, and in our case, naming the states in a state machine diagram. Behind the
name of a state lies the programmer's *idea* of what the drone should do while it is in this
state. The change of states in a state machine is the *control model* of the system: how the
programmer imagines the operation of the system changing over time.

![The state machine diagram and the object model of the drone](images/hsm-and-object-model.png)

However, a state machine diagram alone is not enough. The programmer must have an understanding of
the controlled system, in our case, of the system of drones and the virtual world they act
in. This requires another model: a model of how the world the programmer works with is
arranged, or, as it is also called, the programmer's *ontological ideas*.

The game "Apiary Defence" shows the *object-oriented approach* to modeling and programming
the game world. The object-oriented model of the world is given to the player ready-made: it
is a hierarchy of objects and their relations. Objects have properties and interactions with
each other. In this approach, the game world consists both of separate interacting drone
objects and of their subsystem objects, called modules. A drone object is controlled by
executing commands in its child module objects, by reacting to the events of the module
objects, and by changing the variables of the module objects.

An important part of object-oriented programming is a hierarchy, which makes it possible
to single out general categories and to group similar types of objects. If you look closely
at the set of available commands and events of the drone modules, you can see how similar
the weapon modules (`Weapon` (*Оружие*) and `MassWeapon` (*ОружиеМассовое*)) or the modules
of the drones' special abilities (`Repair` (*Починка*) and `Overdrive` (*Форсаж*)) are:
these groups of modules could be combined into more general categories. In object-oriented
programming, this is called *inheritance*.

Student-drawn schemes are very important for revealing the *method* of modeling being used.
We recommend not using the ready-made schemes we have looked at above,
but giving the students a task: to draw a diagram of a drone’s structure, to mark the modules used in
the programs (not only `Navigation`, but others too), and so on. This makes it possible to
understand and discuss object-oriented programming as a method, as one of the approaches to
representing reality in a program, to discuss where this method can be applied, and to discover
its limitations.
