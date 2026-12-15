[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 1. From programming in a game to cyber-physical systems. Introduction to the course

This online course is about programming autonomous systems, drawing on the video game
[*"Apiary Defence"*](https://platform.kruzhok.org/apiary) on the
[*Berloga*](https://platform.kruzhok.org/apiary-en) platform (both in Russian) — though not exclusively. 
The course lets you take the very first steps in programming and, by the end, get to working
with cyber-physical systems. Our special approach to teaching programming is built on three
principles:

1.  **Thinking matters more than a particular programming language.** We do not just teach
    a programming language: we develop [*the programmer's way of
    thinking*](https://kruzhok.org/tpost/cfgv6yn3v1-almanah-kiberfiziki-vipusk-1) *(content in Russian)* that the development of modern systems requires, including modeling, building
    distributed systems, serving many users, and applying artificial intelligence.
2.  **Programming while playing.** We let you take your first steps as a programmer in a
    computer game. Games are the most familiar form for children and teenagers, and [*they
    can be used for learning*](https://publications.hse.ru/pubs/share/direct/1034870086.pdf) *(content in Russian)*.
3.  **Industrial technologies.** School students are often taught with tools that are never
    used anywhere afterward. We take the technologies that professionals in industry really
    use to [*create smart systems*](https://www.state-machine.com/psicc2) and even [*Mars rovers*](https://embeddedonlineconference.com/session/Mars_Perseverance_Software).

Programming is a part of *management*. People do not usually talk about it, but it is essential
to our approach. Today's children and teenagers have little interaction with the physical
world and, even more so, have no experience of managing *physical* systems. Inside the
four walls of a city apartment, they usually manage only digital devices — this is the
*virtual* world that is available to them and that is their space of freedom.

Future programmers and engineers — the professionals who will use technology to change the
world — must learn to manage more complex systems, not only digital but also physical ones,
and to create such systems. In this course we talk about *cyber-physical systems*, which
bring together the digital world, the physical world, and human activity.

The figure shows how the process of control in the physical world and programming are
connected:

![The control cycle: controlling, modeling, programming](images/control-cycle.png)

1.  Any management is connected with human activity or with a physical process happening in
    reality. In today's world we often use *digital control systems* for this. For example,
    in a smart greenhouse the control system turns pumps and fans on and off.
2.  To manage a process or an object, we analyze it and build its model — we *model* it,
    that is, we pick out the parameters that really matter. In a smart greenhouse we do not
    manage the genetic makeup of our plant or the bacteria in the soil, but we can change
    the soil moisture by watering it and influence the lighting and ventilation of the
    greenhouse.
3.  To turn this model into real control actions, we need to write a *program*. Any control
    program or algorithm always relies on a model. The program itself, placed in a
    digital control device, influences reality. This closes the management cycle, in which
    programming plays a key role.

In this course we will learn to go through such management cycles, to identify the model behind
a program, and to create our own programs that manage systems in the virtual and the real
world.

## The history of managing autonomous systems

The management of technical systems and programming share a history that goes back to the
Industrial Revolution. When machines began to replace human labor, engineers started
thinking about how to manage production processes *automatically*. One of the first control
devices, created at the end of the 18th century, was the [*Watt
governor*](https://en.wikipedia.org/wiki/Centrifugal_governor), which turned the rotation
speed of a shaft into a control action that, in turn, affected the supply of oxygen to the
furnace, keeping the burning, and the rotation that depends on it, steady. Simple by modern
standards, this invention became one of the first examples of a *feedback system*, and the
best-known one.

![The Watt governor](images/watt-governor.png)

![The von Neumann architecture](images/von-neumann-architecture.png)

The next step in the management revolution was the appearance, in the middle of the 20th
century, of the *computer* with the von Neumann architecture, which is still with us today.
Such a computer is controlled by a *program*, and this made it possible to move from a
specific control system to a universal control machine — a machine that can control any
machine.

![Artificial intelligence, machine learning, neural networks, and deep
learning](images/ai-areas.png)

Now, in the 21st century, we are going through a new revolution brought about by the rapid
development of *artificial intelligence*. It is no longer only humans who can create control
programs: the machine itself starts to create new programs, including searching for optimal
control modes. This radically changes the approach to engineering. Today's engineers and
programmers must understand the history and evolution of control systems and, of course,
master all these tools, including working with artificial intelligence.

## How are autonomous systems managed today?

Building autonomous systems today relies on scientific advances related to *chaos theory*.
Our world is not as simple as it seemed to the scientists of the early modern period: a huge
number of natural phenomena involve chaos. We can observe their consequences, but influencing
them is much harder.

We can describe the behavior of individual elements (the shape of a cloud or the way leaves
grow on trees), but together they produce an unpredictable effect. This is easy to see in a
cellular automaton, [*the Game of Life*](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life), in which simple rules of
behavior for each element can lead to beautiful patterns that are very hard to predict in
advance. Engineers must learn to create autonomous systems that will work in a world of
chaotic processes.

![The Game of Life cellular automaton](images/game-of-life.png)

![The ideal representation, the virtual robot, and the real
robot](images/virtual-and-real-robot.png)

Today's engineers and programmers work not only with real objects, such as a robot, but
also with their virtual representations — digital models of such robots and systems. This
makes it possible to understand how robots can act and to teach them to work first in the
virtual world and then transfer them into reality. For this purpose, it is very important for
engineers to form *ideal representations* of how these systems work and which parameters of
their work really matter. In this course we will learn programming in a game, but we will be
able to carry these approaches over into reality, because we will rise to the level of the
ideal.

The most complex *cyber-physical systems* combine computations distributed in space and time
with various physical processes that have to be managed. Cyber-physical systems are all
around us. We see them in delivery and taxi services, in smart homes, and in satellite
internet.

![A cyber-physical system for growing plants](images/greenhouse-cps.png)

Let us take the task of growing plants as an example — in a greenhouse or on a windowsill at
home. Such a cyber-physical system can be built from uniform autonomous modules that are
configured differently depending on the task and perform the necessary functions in the
system — measuring the parameters of the environment, controlling pumps, and so on.

The developer will build the system based on *a model of the crop* — which parameters of the
plant really matter for growing it. The engineer creating the system will also rely on a
certain *ontology*, a view of the world. Depending on the chosen model and the ontology
behind it, engineers and programmers will create very different management systems. In
agriculture we can see two diametrically opposite examples that require very different
management systems:

1.  Industrial agriculture, where we need to minimize the number of living species in the
    area so that no pests or pathogenic bacteria get in the way of the plant. The quality of
    such a system will be judged by the biomass produced.
2.  Nature-friendly agriculture, or permaculture, where people grow plants by recreating
    natural ecosystems, for example, planting several varieties of the same plant together
    and attracting natural pest fighters such as birds. The quality of such a system is
    harder to judge: it requires an assessment of many factors related to sustainability.

In this course we will switch between three positions — *research engineer, control
engineer*, and *development engineer* — which let us recreate the complex picture of a real
situation, implement the model in a control device, program it, and evaluate the results of
its work.

![The skills of a programmer: construction, analysis, modeling,
control](images/programmer-skills.png)

That is why *programming* in the 21st century means not just writing code but also having
many skills and abilities:

- to *construct* a program or a system from ready-made elements, drawing on the whole wealth
  of human knowledge;
- to *analyze* real processes and understand how they work in order to manage them;
- to *model*, that is, to create ideal representations of real processes, picking out the
  characteristics that matter for their work;
- to *control and manage*, putting the solution into practice and evaluating its result.


## State machine programming

In this course we will use a special visual language and way of programming called
*extended hierarchical state machine programming* (HSM for short, from *hierarchical state
machine*) or simply *state machine* programming. This approach lets programmers, designers,
and managers create a common scheme that describes how the system works as a whole, and then
run it in some digital system or generate code for flashing a controller.

![The "Taking the course" state machine diagram](images/course-hsm.png)

The figure shows an example of a simple diagram that describes taking a course. The diagram
shows that a state machine can describe parallel processes that eventually lead to certain
results ("`Expelled`" or "`Completed`"). This approach to programming is called *event-driven*,
because the changes in the diagram are tied to the events that happen in the system
("`CREDIT`" or "`FAILED`").

A *state machine diagram* is a mathematical representation of a program based on finite
automata. That is why this approach to programming can also be called *automata-based*.

![State machine diagram of a phone with a handset](images/phone-hsm.png)

Let us look at a real engineering example: a phone with a handset, rarely seen today, on
which you have to enter the digits of the phone number one by one to make a call. The diagram
shows the complex logic of the system: the user picks up the handset, hears the dial tone,
and dials the digits of the phone number, which are then converted into a special signal sent over
the telephone line. The work of the system depends not only on the user's actions but also
on how the person at the other end of the line responds. To create a truly useful system,
developers must consider all the different *states* the system can be in and the *events*
that lead to them.

![State machine diagram of a smart greenhouse](images/greenhouse-hsm-icons.png)

Real systems and their descriptions can be quite complex. The advantage of this approach is
that a diagram can contain a hierarchy of nested states. The developer can refine the
diagram step by step, looking at the work of the system with growing complexity. State
machine diagrams can describe systems of very different levels: fairly simple ones, such as
the smart greenhouse in the diagram, and more complex ones, including those that contain
real programming languages.

![State machine diagram of a microwave with a grill](images/microwave-hsm.png)

This microwave control example shows how the C programming language can be embedded right
into the diagram to get a reliable, working program that is flashed into a controller.

State machine diagrams let you use the same tool to create systems of different complexity
and thus build up your experience, programming skills, and thinking abilities. That is why
HSM suits both beginners and experienced programmers. State machine diagrams are a
widespread tool in industry. They are described by an international standard (ISO/IEC
19505-2:2012) and by Russian preliminary national standards ([PNST
984-2024](https://docs.cntd.ru/document/1310904414) and [PNST 1044-2025](https://docs.cntd.ru/document/1315271883), both in Russian), and they are used
to program not only real devices but also drones in video games, which is exactly what we
invite you to do in this course.

![The "Autoborder" program in "Apiary Defence"](images/apiary-autobortnik-program.jpg)

State machine diagrams are a good place to start learning programming for several reasons:

1.  **The simplicity and power of the event-driven approach.** Unlike popular imperative
    programming languages (such as the visual language Scratch or the text languages Pascal
    and Python), the event-driven language of state machines combines ease of understanding
    with developing a way of thinking based on modeling and managing real processes.
2.  **Adapted for beginners.** The state machine language can be presented as simple icons
    adapted for beginner programmers and can even be used in games.
3.  **A holistic view and step-by-step refinement.** The hierarchical state machine language
    gives a holistic view of how a program works, which can be refined step by step by
    specifying the program logic in more detail.
4.  **No need to relearn.** Once programmers have learned this language, they will not have
    to relearn, because state machines are used to program controllers, robots, and smart
    systems.

As we start learning state machines, we rely on [*the Berloga National Cyber-Physical
Platform*](https://platform.kruzhok.org/apiary-en) *(content in Russian)*, a nationwide Russian project that
aims to involve school students in technology education. The platform includes four
components:

- a *setting* devoted to a bright technological future;
- *useful video games* with educational content, including the game "Apiary Defence"
  covered in this course;
- *educational events*, such as programming tournaments, tournaments for young
  cyber-physicists, or festivals, that bring school students into new technologies;
- *educational programs* for technology clubs, where kids can learn and create their own
  projects.

[*"Apiary Defence"*](https://platform.kruzhok.org/apiary) *(content in Russian)* is the first game of
the Berloga platform. It is a tower defense strategy game in which the player controls
agricultural drones sent to defend against the attacks of a sinister artificial
intelligence. The player can change the program of any drone so that the drones act more
intelligently and in better coordination, solving the ever more difficult tasks the game
throws at them. This lets you learn state machine programming right in the game.

Programming tournaments are held based on the game "Berloga: Apiary Defence", and the next
version of the game, called ["Apiary Defence: Arena"](https://platform.kruzhok.org/apiary/arena) *(content in Russian)*, lets you compete with
other programmers and take part in the intellectual esports of the future: whoever programs
better wins.

The state machine language can be used not only in "Apiary Defence". The next step could be
creating your own game with [*Ursula*](https://games.kruzhok.org/) *(content in Russian)*, a video
game constructor for beginners. Or programming your own Arduino-based smart device with the
[*Cyberiada IDE*](https://method.insitulab.pro/cyberiada) *(content in Russian)* editor. You can do this in [*cyber-physics clubs*](https://platform.kruzhok.org/toolkit) *(content in Russian)*,
gradually increasing the complexity of the systems you work with.

![Practical work, engineering competition, and project](images/engineering-formats.png)

The goal of this course is to get future programmers interested in creating autonomous and
cyber-physical systems and to guide them there: their own smart greenhouses, smart homes,
smart boiler rooms, and so on. This becomes possible thanks to these new approaches,
programming languages, and modeling methods. The most exciting thing is changing the world
with technology.

Creating any project is a [*long journey*](https://www.lektorium.tv/tutor) *(content in Russian)* from
an idea that should be useful to other people to putting the resulting solution into
practice. That is why we advise trying simpler formats before starting project work. An
engineering competition can be such a format. For example, at tournaments for young
cyber-physicists or at [*NTO Junior*](https://junior.ntcontest.ru/) *(content in Russian)* (the junior track of the National Technology Olympiad), 
you can use the same principles of system development and the same programming language, 
building "tabletop" autonomous systems and competing with other participants. 
And an even simpler, very first step can be solving specific practical problems, even in a computer game. 
This course is devoted above all to that first step: together with you, 
we will go the long way from the first acquaintance with programming 
in a game to creating your own autonomous systems.
