[Programming autonomous systems using the game "Berloga: Apiary Defence"]: #
[Course authors: Alexey Fedoseev aleksey@fedoseev.net and Anita Khodova anita-hodova@inbox.ru]: #
[The text is distributed under the GNU Free Documentation License (version 1.3)]: #

# 8. Complex tasks

In this module, we will apply our knowledge of the HSM language to solve a difficult
practical problem. In the game "Apiary Defence" you can not only play through more and more
difficult levels with waves of enemy drones but also experiment and practice on a special
level, the "Training Arena".

## The "Training Arena"

The **"Training Arena"** allows you to freely place both your own drones and enemy drones, 
including as an endless wave. You can even place enemies of any kind and study
their behavior, even if you have not met them in the game yet. As on a normal level, the
game goes on until you destroy all the enemies or your base is completely destroyed.

![The "Training Arena"](images/apiary-polygon.jpg)

You can use the "Training Arena" to practice the tactics and programs you need to complete the
game, but in a more convenient and controllable setting. For example, you can try placing
difficult enemies and testing your best programs on them.

The "Training Arena" is also good for solving difficult programming problems without annoying
enemies distracting you. This is exactly what we are going to do. Let us look at the
following difficult problem, which we suggest solving on the "Training Arena".

### Problem

> Place several "Staplers" and one "Autoborder" on the field at random. Then create a
> program in which the "Autoborder" counts all "Staplers" and then blinks its LED as many
> times as there are "Staplers" on the field. Keep in mind that when the program ends, all
> the "Staplers" must remain on the field with full health.

Try to solve this problem on your own. We have already learned the separate elements of the
drone program it needs: movement, the timer, the LED, target search, and so on. But here
these elements have to be used together, united by a common logic. You can discuss
hypotheses about how this problem can be solved in principle and what has to be done for it.

If you are stuck, we suggest splitting the complex problem into several simpler parts, or
subproblems. This will help us understand what we still lack for the solution. Let us
single out the key stages of solving the problem:

1.  Find the friendly drones
2.  Count the drones
3.  Learn to avoid repeats — do not count a single drone twice
4.  Determine that the entire field has been explored
5.  Blink the LED as many times as the number of drones found

We suggest that you try to write each of these programs separately, and only after that
put together and test the complete solution.

## Auxiliary problems

> 1. Write a program in which the "Autoborder" repairs friendly drones during combat.
> 2. Write a program that lets the "Autoborder" mark and remember friendly drones.
> 3. Create a program in which the "Autoborder" blinks its LED blue three times and then
>    lights it green.

### Solution walkthrough for auxiliary problem 2: marking allies

This problem requires not only finding all the friendly drones, but also marking each of them only once.

![The counting program (method 1)](images/autobortnik-marking-1.png)
![The counting program (method 2)](images/autobortnik-marking-2.png)
![The "Stapler" program for method 2](images/stepler-run-away.png)

There are two fundamentally different approaches to this problem. The first approach
involves dealing a little damage to the friendly drones, so afterwards we search only
for those that have not been damaged yet. With this method, do not forget to repair all the
friendly drones after counting.

The second approach relies on coming close to a friendly drone and staying near it for a
certain time. The friendly drone must have a special program for this: it must "run away"
to a far part of the map so that it is not counted again.

## Final solution

![Solution method 1](images/sample-final-1.png)
![Solution method 2](images/sample-final-2.png)

The solution to the complex problem is assembled from all the subproblems: finding and repairing 
the allied drones, marking and counting them, and then blinking the LED the required number of times.

Did everything work out? We suggest that you do not leave this problem right away but test
the program: try placing the "Stapler" and "Autoborder" drones on the field in different
ways, including cases where the distance is greater than the detection range of the "`Scaner`" module
of the "Autoborder". Another interesting test is to use very few "Staplers" (one
or even none) and very many — dozens.

If your program (perhaps with some additions) works under all initial conditions,
congratulations, you have solved this difficult problem!

## Notes for the teacher

In this module, we encountered the most difficult problem of the course. 
What makes it especially challenging is that it is complex: it draws on many different areas 
of programming that we covered in the previous modules.

Notice the way this problem was solved. We took a deliberately difficult problem
but did not reveal its solution right away. Instead, we moved forward step by step,
introducing and solving additional, less complex problems. We have already used this technique in
our course before — it is called the *problem-based form of organizing* learning. Unlike the
information-and-knowledge approach, in which the teacher simply tells the students more and
more complex content step by step and checks how well they have learned it, the
problem-based form assumes that the students solve a sequence of problems on their own. And
these are precisely problems that the students cannot solve right away but for which they
must find a method of solving, relying on the knowledge they have or are acquiring.

![The problem-based form of organizing lessons](images/task-based-learning.png)

Let us look at the basic scheme of the problem-based form of organizing lessons. We assume
that the student already has some basic knowledge, models, and methods of working. The first
thing the teacher does is create a situation of success. A task that the student will
certainly manage, one that applies a known method, is suitable for this. In our case, this
could be using the drone programming techniques the students have already worked out against
new enemies placed on the field.

The teacher’s next step is more interesting: to give a task that looks familiar or is worded 
in the same terms as problems the students already know, yet cannot be solved 
with the methods they currently have. This provokes a situation of failure: acting out of
habit, the students cannot solve it.

A failure is not just giving up on a problem that is too difficult. It is important for the
teacher to step into a reflective position together with the students (position 1 in the
scheme) and discuss what exactly happened, what they wanted to do, what they tried to do,
which methods did not work, and which methods and knowledge are missing for the right solution.

After that, the students, supported by the teacher, can start looking for a new method of
solving. For example, they can start formulating auxiliary problems on their own, that is,
problems that they are able to solve and that will help them solve the main one.

In this module, we tried to follow this path: we formulated several auxiliary problems which,
once we had put the whole solution together, helped us solve the main problem.

In the problem-based form of organizing the learning process, the students (on their own,
though with the teacher's support) arrive at forming a new method, which they can then
transfer to other material themselves. For this, during the final reflection (position 2 in
the scheme), they need to compare the original and the new method of working, in our case,
of programming and control using state machines.

A feature of the problem-based form of organization is that we cannot guarantee that the lesson 
will follow a fixed sequence of actions or a strictly planned course. The teacher has to work with a "live"
situation and with the students' versions, not only with their planned standard answers and
hypotheses. Therefore, the problem-based form of organization is a rather difficult element
of teaching, but a necessary one if we want the students to develop generalized ways of
acting.
