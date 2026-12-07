[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 5. Events

The second most important element of state machine diagrams is the *event*. While states
stand for the operating modes of a drone, events are connected with the changes of these
modes. Hence the name of this approach to programming: *event-driven*.

## What is an event?

An **event** is a change in the system and the world around it that matters to the control
program. Events set the dynamics of a program and make it possible to express in the
program the complex behavior of an autonomous system in an environment that is not known
in advance.

![The program of the retreating "Stapler"](images/stepler-program-retreat.png)

Let's look at an example we already know: the modified "Stapler" program from [Module
3](03-apiary-defence.md). In an HSM diagram, states are connected by the arrows of
*transitions*. Each transition is labeled with an event, shown here by two icons in a
yellow frame. Events have names, often phrased as a completed action, for example,
`target lost`, `timer expired`, `door_open`, and so on. The direction of the arrow shows
how the state changes when this event occurs.

Such transitions are called *external*: the event on them leads to a change of state in the
state machine. When the `Scaner` module (*Сканер*) detects a target, the drone goes from
the `Scan` state to the `Combat::Approach` state. A state cannot have two identical outgoing
transitions with the same event and no mutually exclusive conditions. Otherwise the
behavior of the state machine is undefined — it is unclear which of them will fire.
Transitions can have *guard conditions*; they are written in square brackets after the
event symbol and will be discussed later. Note that transitions whose arrow returns to the
same state they come from are external too.

There are also *internal transitions*, which let the program react to an event with actions
without changing the current state.

![The Keep balance state with internal transitions](images/bicycle-balance.png)

Imagine riding a bicycle. As you ride, you have to keep correcting your position and
course: leaning to the right and to the left to keep your balance. We could make child
states and switch between them, but it is much more concise to implement this behavior
without changing states — with internal transitions triggered by events and the handling of
these events. This way, one state, `Keep balance`, can describe a complex behavior.

In a diagram, internal transitions are drawn as an event and the corresponding commands
inside the state rectangle, below the entry and exit actions (they are covered in more
detail in the [next module](06-oop.md)). In the textual form of a diagram, 
an internal transition is written as the event name followed by a slash (/). In "Apiary Defence", 
the events of internal transitions are also shown as icons in a yellow frame.

A state machine diagram describes all the events the program can react to, but only the
transitions that belong to the *current state* fire. For example, in the default "Stapler"
program, the transition on the `Scaner.TargetAcquired` event (*Сканер.ЦельПолучена*) fires
in the `Scan` state but is ignored in all the others. Note that transitions also fire for
all the *parent* states of the current state.

### Problem

A good example of working with events is the problem of measuring the game field of
"Apiary Defence". A programmed drone can move only within the available virtual field of
the game. How big is it?

> Find out the exact length of the field using a drone as a measuring instrument.
> Hint: use the `Navigation` module (*Навигация*).

### Solution walkthrough

![The drone program that measures the field](images/stepler-field-measurement.png)

To measure the size of the game field, you can combine the `Navigation` and `LED`
(*Светодиод*) modules. The `Navigation` module can detect when the moving drone collides
with an obstacle or the edge of the field: at that moment, the
`Navigation.ObstacleCollision` event (*Навигация.ВстречаСПрепятствием*) occurs.

So you can write a program in which the drone moves up or to the right by a certain number
of distance units, and each of the two events, `Navigation.ObstacleCollision` or
`Navigation.MoveCompleted` (*Навигация.ДвижениеЗавершено*), lights the LED in its own
color. By trying different values of the movement distance
(`Navigation.SetCoordinateUp` (*Навигация.ЗадатьКоординатуВверх*),
`Navigation.SetCoordinateRight` (*Навигация.ЗадатьКоординатуВправо*)), you can find the
exact moment when the drone hits the border of the field.

To determine the exact size of the field, it is important to picture how space is organized
in the game. To do this, you can draw a scheme like the one below.

![The space of the game field](images/field-layout.png)

If you start the measuring drone from the lower left corner, the coordinates of its center
will be (5, 5), because the drone itself takes up a whole cell during placement (let's
take its size as 10 by 10 units). Then, when it moves 145 units up or to the right
(and it is easy to find out that this is the possible maximum), you can see that the center
of the drone does not go beyond the line with the coordinate 150. Running this program for
movement towards all four sides, we find that the game field extends by 5 units on each
side beyond the basic grid of 150 × 150 units, so the size of the field is 160 by 160
units.

## The `Timer` module

### Problem
> Write a program for the "Autoborder" that makes it activate its special ability
> automatically when its health drops below 50 %.

Real systems, as well as the drones in "Apiary Defence", have a handy tool for generating
events: the *timer*. Anyone who uses a digital watch or a smart speaker knows the timer
well: it generates an event after a given time. A timer can be used once ("set a timer for
5 minutes" or "turn off the oven in 10 minutes") or repeatedly ("add a drop of the solution
to the test tube every hour").

"Apiary Defence" offers three ways of using the timer, implemented in the `Timer` module
(*Таймер*):

- Starting the timer explicitly with the `Timer.Start(interval)` command
  (*Таймер.Пуск(интервал)*), with the interval given in seconds. The timer event
  `Timer.Elapsed` (*Таймер.Истёк*) occurs when the set time has passed. This event can
  trigger either an external transition or an internal one, which does not change the
  state. If the event has to be repeated, the timer must be started explicitly again.
- The `Timer.Tick1S` event (*Таймер.Тик1Секунда*), which the timer generates continuously
  every second; it can be handled or ignored.
- A similar generated event, `Timer.Tick` (*Таймер.Тик*), which occurs 5 times a second,
  every 200 ms. This event is useful when a quick, near-instant reaction is needed.

The timer can be a good tool for solving tactical problems in the game. In the previous
module, we came across the weaknesses of the modified "Stapler" program. For example, if
the enemies drive a drone into a corner, it will have a hard time getting out. One of the
reasons is that the program we developed does not control the distance to the target, so
a drone may retreat too far.

Using timer events, you can write a better program for the "Stapler" that keeps its
distance to the target. To do this, you can add one more child state to the `Combat` state,
in which the drone retreats from the target, and call it `Distance`. The transitions between
the `Attack` and `Distance` states can be triggered by the `Timer.Tick` event with guard
conditions that check the distance to the target: `TargetAnalyser.DistanceTo`
(*АнализаторЦели.ДистанцияДо*) must stay within certain limits.

This example shows that guard conditions make it possible to ignore events when the
condition is not met. In state machine diagrams, it is convenient to combine guard
conditions with the regular timer events to perform actions when some parameter of the
drone reaches a threshold value (the distance to the target, the drone's integrity, the
distance traveled, and so on).

## Notes for the teacher

In this module, we got to know the second fundamental element of state machines — the event.
It allows you to create complete state machine diagrams. But state machine programming
differs from the familiar *imperative* programming found in block-based programming and in
many text-based programming languages. It is very important to see this difference. Let's
sum up the key differences in a table:

|  | **Imperative approach** | **Event-driven approach** |
|----|----|----|
| **Programming logic** | Commands are executed one after another | Commands are executed when states change or events occur |
| **Execution** | Runs continuously | Waits for events most of the time |
| **Metaphor** | Conveyor belt | Elevator (lift) |
| **Graphical notation of the program** | Flowchart | State machine diagram |
| **Where it is used** | Block-based programming (Scratch); programming languages: assembly, C, Pascal, Python, etc. | State machines; libraries for autonomous control, graphical user interfaces, networking, etc. |

The *imperative approach* (from the word *imperative*, that is, expressing a command) means
programming through a strict sequence of commands: a computer or an autonomous system will
do only what the running program tells it to do. Event-driven programming, on the contrary,
describes only the situations in which changes in the system happen and a reaction is
needed. That is why the imperative approach works well for programs that carry out specific known steps, 
while the event-driven approach is better suited for controlling autonomous systems 
in a loosely defined environment — for example, when they interact with people or other autonomous systems.

A good metaphor for imperative programming is a *conveyor belt* in a factory. A conveyor
works by strictly defined logic, processing parts one after another and assembling the
final product. Event-driven programming is better pictured as an *elevator*: its operation
is limited by given rules, but in the end it is determined by the behavior of the people
who use it.

The difference between the approaches becomes clear when you compare flowcharts and state
machine diagrams. At first glance, these schemes look alike and consist of the same
elements, but as ways of describing programs they are opposite in meaning. Let's look at a
state machine diagram for greenhouse control and the corresponding flowchart.

![The Greenhouse control state machine](images/greenhouse-hsm-text-2.png)

![The greenhouse control flowchart](images/greenhouse-flowchart.png)

In a flowchart, the actions are described one after another; the logic is controlled by
conditions, which set up branches, and loops, which repeat the execution — the logic of the
program is defined by the very sequence of commands. The transitions in a flowchart carry no
meaning of their own; they only show the order of the command blocks. The blocks themselves
have no names; only their content matters. A flowchart is always being executed: you have
to keep following its blocks and transitions.

In a state machine, actions happen when events occur (on transitions or on entry to and exit
from states), the logic of the program is defined by events, and transitions are just as
meaningful as states. The names of the states and their hierarchy make it possible to define
more complex program logic. At the same time, the state machine is idle most of the time,
waiting for events that need handling.

Imperative programming and flowcharts suit trivial programs with simple execution logic
well. When you program any system of reasonable complexity, flowcharts, which have no
hierarchy, grow larger and larger and become inconvenient to use. State machines and
event-driven programming are a concise way of describing complex systems.

Imperative programming became widespread along with text-based programming languages.
Over time, it was complemented by functional, object-oriented, event-driven programming,
and other approaches. Modern general-purpose programming languages like C++ or Python can
implement any of these approaches. Event-driven programming is often used to create complex
programs: embedded systems and electronics, graphical user interfaces, server applications
that implement network protocols, and autonomous systems.

The event-driven approach is a good choice for teaching programming, because it shows more
vividly what programming as part of control is, and what role the choice of a model plays
in programming. At the same time, you master an approach and a technology used to create
truly complex programs.
