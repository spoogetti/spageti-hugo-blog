---
title: 'My first experience with python'
tags: ["MongoDB", "Design Patterns", "Python"]
draft: true
date: '2021-06-04'
---

For this week, I'm going to present the project I realized as a end of course evaluation to my Python introductory class by the supreme lord of OOP [Jean-Aymeric Diet](https://github.com/Jean-Aymeric), full time teacher.

## The context of the project

It was a project that I had to complete at the end of my fourth year of university,
we had something like two months to work on it but I truly only spent the last month on it.

We had three or four courses of 4 hours, where the teacher taught us design patterns that would be useful for the project he was going to give us.

It's a wonderful idea because the syntax of python is the easiest to apprehend I ever experienced and design patterns are useful in all situations, with every language.

The indication we were given are as follows :

Python Project

---

Display a screen in which we can visualise a virtual petri dish. The petri dish is composed of:

- 200 * 200 tiles 
- The tiles on the left communicate with the cells on the right
- The tiles on top communicate with the cells at the bottom
- Inside the petri dish the microbes evolve.

Description of the microbes :  
All the microbes own the following behaviors:
- birth
- death
- eating
- reproduce
- moving

All the microbes own the following attributes:
- a color (influenced by the quantity of energy, more flashy when the energy is high
- a size (expressed in tiles)
- a shape
- an energy pool, current and max (based on size)
All the microbes consume the same amount of energy based on their actions, their size and time.

All the microbes have the same objective : mass reproduction and survival.  
Some microbes are aggressive, some necrophagous, others cannibals...  

The microbes reproduce alone, by division (mitosis).  

All the datas of the simulation should be able to be stored in a database of your choice.

There should be a part of random in the decisions taken by the microbes.

## My interpretation

We had a lot of freedom in the realization of this project.  
The teacher wasn't expecting much because we told him that we had many projects to complete in parallel.

However, most of these projects were group projects, we managed to organize ourselves to realize each a different project to concentrate on specific subjects.  
On a personal demand I asked to take on the Python project.

I started by creating a class diagram based on what the teacher showed us in class with different design patterns.

Here is the whole view of what I produced in the free UML editor Visual Paradigm :
![Full UML of the project](/images/python-petri/full-view.png)

The project follow a classic MVC pattern, I also added a strategy pattern for the behaviors of the microbes :
![The five behaviors](/images/python-petri/behaviors.png)

The choice of the strategy pattern was motivated by the idea that I wanted my microbes to change of behavior according to circumstances, but I didn't go that far. It only ended up as a very maintainable way to handle the microbe behaviors.
The use of the strategy pattern also allowed me to let the microbes mutate with a very low chance at reproduction.

### Details on the project

One part where I struggled was the circular dependencies in python, even with an initial effort put in the architecture at the root of the project I ended up spending almost 10 hours fiddling with includes in a pure state of annoyance.

A second interesting fact about the project is that I put an extra emphasis on testing my code, it probably saved me a LOT of precious hours that would have probably been spent in dumbass error debugging time (DED time).
At the beginning I was almost perfect in the execution of my TDD, but I lost a bit of momentum in the end. 

It was the first ever project in which I used GitHub actions to test my code before allowing it into the repo in order to ensure nothing is broken before sharing it with my colleague.

Everything is poorly optimized, I have very little knowledge of the tricks I could use to make everything smoother, it can handle about 500 to 600 microbes (microbe parts included) before severely lagging.

In the end coding with python was one of the smoothest experience in learning a new language that I ever had.

The end result looks a bit lame but there are some interesting behaviors and functionalities, and it's easy to extend !

![The five behaviors](/images/python-petri/end-result.png)

Most of the green dots are static food sources, some have horns, most are very short lived and only live around the food sources to mass reproduce, some are more adventurous and eat others...

## What I did to make it work

You can edit the project with the IDE of your choice, Pycharm or VSCode are advised here as there is a lot of Python.

You may need to do a pip install to make it work.
A local mongoDB installation is not mandatory to make the simulation work, only if you want to play back some simulations.
A sample configuration file is provided if you want, along with pre-configured simulations, the way all of it works is kinda intuitive I think.

The full project is accessible [here](https://github.com/spoogetti/projet-python-petri-box) (my copy of the [team repository](https://github.com/ME-JAD/projet-python-les-roms), with a README and run instructions).
 'Les roms' is the name we gave to our group of work, mainly because we are both named Romain.
