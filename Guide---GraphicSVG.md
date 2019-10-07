# A Beginner’s Guide to GraphicSVG
Refer to the official guide on Elm at https://guide.elm-lang.org/ for an introduction to Elm (not necessary to get started with the material in this guide, but definitely helpful later on).

## Setup
Once logged on to www.macoutreach.rocks , click on the Game Slot (the second icon from the left in the top row). You will come to a screen that looks similar to this:

![IDE Window](https://github.com/rehanayub10/graphicsvg/blob/master/img/pic1.png)

1. The **top-left** box contains the initial “boilerplate” code for your program. All the code you write will also go here.
2. The **bottom-left** box contains code that is written into the webpage so that it cannot be manipulated by the user. This accompanies the boilerplate code on the top-left screen (if you’re curious, try to guess what the numbers mean in _view model = collage 192 128 (myShapes model)_
3. All of your graphics and animations will be rendered in the **top-right** box. For now it is blank because nothing has been drawn in the code yet.
4. The **bottom-right** box has a portal for the students to communicate with a mentor. When a student enters a message, a mentor can access their code. The message box is also used for making submissions.

## Hello, World!

Now that we’re set up, writing code into the website is quick and simple. Enter the following code into your _myShapes model_, and then press “Compile”:

```elm
myShapes model =
 [ circle 10 
   |> filled blue
 ]

type Msg = Tick Float GetKeyState

init = {time = 0}

update msg model = case msg of 
                    Tick t _ -> {time = t}
```

And that’s it, a blue circle appears! Each shape, or **stencil**, takes in a defined number of parameters, and an optional number of attributes. In the case of a circle, the number next to it represents its radius. The piping symbol **|>** allows us to add an attribute. In this case, we only want to fill it with a colour, but you can also do other things, such as move or rotate the object. When you press the **Compile** button, all your code is automatically saved. You must press Compile before your graphic can be rendered on the screen.

Conversely, if you want to do a literal “Hello, World!” program replace the circle line with _text “Hello World!”_. There are several stencils built into GraphicSVG – we’ll look at a few new ones in the Shape Creator.

> Exercise: Using your knowledge of the Elm syntax, try drawing a rectangle!

## Shape Creator

Navigate to the red box at the top of your screen and click on “Shape Creator”. A screen will open in a new tab that looks like this: 

![](https://github.com/rehanayub10/graphicsvg/blob/master/img/pic2.png)

1. This is a list of (most of) the stencils in GraphicSVG, with the parameters they take. Be sure to play around and understand how each of them work. As an example, click on wedge 10 15.
2. You can choose to fill or outline your shape. If you click on solid, you can toggle through different types of outlines. Note: To fill AND outline, you will have to write your code like this: 

```elm
 wedge 10 0.75
 |> filled yellow 
 |> addOutline (solid 1) black
```
3. This is a list of built-in colours in GraphicSVG. To make your own color combination, you can write (rgb x y z). RGB stands for “red, green, blue” and each of x, y, z will be a number between 0 and 255.
4. There are different transformations which you can apply to your stencil.
    * _move_ follows a simple (x,y) coordinate system. For example, _move(20,20)_ will move your stencil to the point (20,20). A grid is visible in the background on the Shape Creator.
    * Be sure you know about how the other transformations work too!
5. There are several options to tweak your transformations without manually editing the code. **Note: Make sure you have selected the corresponding transformation before tweaking it. For example, clockwise and counter will not be responsive unless rotate has been selected.**
6. You can copy and paste the generated code directly into the editor!

> **Exercises**
> 1. There are several new stencils introduced in the Shape Creator! Experiment with the syntax so you know how wedge, ngon, and roundedRect work.

> 2. So far, we have only seen the first tab of the Shape Creator! Click on the buttons at the bottom to go to the other tabs. They should be helpful in making non-equilateral triangles, curves, and polygons. Experiment with them so you have a basic idea of how they work. (Skip the last tab – we will look at that when we get to animations)

> 3. Using your knowledge from the previous two chapters, build your own static graphic! You can be as creative as you like. Simple ideas to start with can be a house, a snowman, or a car (but really anything you like!)

## Groups and Functions

As your programs increase in size and complexity, it’s a good idea not to have all your code listed inside your myShapes model. Consider the following code segment: 

```elm
myShapes model = [
  background,
  macman
 ]

type Msg = Tick Float GetKeyState

init = {time = 0}

update msg model = case msg of 
                    Tick t _ -> {time = t}

background = group [
 rect 300 200 |> filled blue
 ]

macman = group [
 wedge 20 0.75
 |> filled darkRed
 |> addOutline (solid 1) white
 ]
```

To define a new group, all you need to write is _groupName = group [(your code here)]_. This way your code is more modular, and it’s easier to keep track of the larger code pieces inside your _myShapes model_.

> Exercise: Using your knowledge of groups, draw three macman’s side-by-side.

Now consider the following code segment (for clarity’s sake, I have removed the code for the background): 

```elm
myShapes model = [
  macman darkRed white
 ]

type Msg = Tick Float GetKeyState

init = {time = 0}

update msg model = case msg of 
                    Tick t _ -> {time = t}

macman innerCol outerCol = group [
 wedge 20 0.75
 |> filled innerCol
 |> addOutline (solid 1) outerCol
 ]
```

_macman_ is now a function that takes in two inputs (separated by a space). _innerCol_ is the color it is filled with, and _outerCol_ is the color used to outline it. Because it takes two inputs now, simply typing “macman” into _myShapes model_ will return an error. You must define the arguments that the computer will use.

> Exercises
> 1. Go back to the code you made with three _macman_’s side-by-side. Make each of them a different color. 
> 2. Make a function to define an object’s position on the screen. Hint: _yourShape x y_ will draw yourShape at (x,y).

## Making Animations in Elm

Now that we have a good idea of how static pictures work in GraphicSVG, let’s see how we can bring them to life! Take a look at the code contained below: 

```elm
myShapes model = [
 example1 model
 ]

type Msg = Tick Float GetKeyState

init = {time = 0}

update msg model = case msg of
                   Tick t _ -> {time = t}

example1 model = group [
 circle 20
 |> filled red
 -- |> scale (2*sin model.time) --Uncomment to see some of the more interesting things you can do!
 |> move (50 * sin(2*model.time),0)
 ]
 
example2 model = group [
 circle 15 |> filled yellow |> addOutline (solid 2.5) orange,
 circle 40 |> outlined (solid 1) black,
 circle 3 |> filled blue |> move (40,0) |> rotate model.time
 ]
```
Uncomment example1 model in your myShapes model. This demonstrates a ball moving side to side on the screen. Let’s look at how we can write this code step-by-step:

* Writing _|> move (model.time,0)_ would make the circle move further along the x-axis with time, until it would eventually go off the screen. Think of it as “perform this action (in our case move) with time. You can write _model.time_ in place of any number. Write the following code into your editor and see what happens:
```
circle (model.time) 
|> filled blue
``` 
* Trig functions such as sin and cos are used to make the circle move back and forth across the screen. The usual pattern 
 of writing them is (**x** * sin (**y** * model.time)) where **x** is the distance the object moves, and **y** represents the speed. For our purposes, sin and cos are mostly interchangeable.

##### Note about using move and rotate together: 

General rule of thumb: use _rotate_ first.
 
_move_, if used first, changes the position of the axis around which the object then rotates. Check the code in “example2 model” to see where this property might be useful.

> Exercises
> 1. Make a circle alternately increase and decrease in size using what you have learnt. The solution is at the end as “solution1 model”.
> 2. Make an animation where the mouth of a Pac-man goes from half-closed to fully-closed. The solution is at the end as “solution2 model”.
> 3. Animate the graphic you created at the end of the previous section! Experiment with various combinations of animations. You can be as creative as you like.
> 4. If you’re on macoutreach.rocks, feel free to peruse through the “Cool Demos” and “Examples”! You’ll get a good idea of the many different things you can create using Elm. If you want to take it a step further, try replicating an example (that isn’t a game). Or if you want to learn how to make games, head on over to the next section!


