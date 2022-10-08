:construction: **This is a work in progress!** :construction:

- [Getting started: The Game object](#getting-started-the-game-object)
  - [Requirements](#requirements)
  - [Introduction](#introduction)
  - [Object instantiation: to Singleton or not Singleton](#object-instantiation-to-singleton-or-not-singleton)
    - [Without using the singleton pattern](#without-using-the-singleton-pattern)
    - [Using the singleton pattern](#using-the-singleton-pattern)
    - [In all cases](#in-all-cases)
  - [User update (and paused update)](#user-update-and-paused-update)
    - [The basics](#the-basics)
    - [Managing the PAUSE state](#managing-the-pause-state)
    - [More controls](#more-controls)
  - [Screen management](#screen-management)
    - [Introduction to Screen](#introduction-to-screen)
    - [Managing the screen](#managing-the-screen)
  - [Game cycle management](#game-cycle-management)
  - [Real time or turn by turn](#real-time-or-turn-by-turn)
    - [Input lag](#input-lag)
  - [Partial display](#partial-display)
  - [Actuation (NPC, Projectiles) and Animations](#actuation-npc-projectiles-and-animations)
  - [Deprecated features](#deprecated-features)
  - [Documentation & Help](#documentation--help)

# Getting started: The Game object

## Requirements

The pygamelib must be installed on your computer. This tutorial apply to version 1.2.990 and above (1.3+).

You need to know how to execute a python program and/or to start the interactive Python terminal.

It is strongly advised that you read the [introduction to the Board object](Getting-started-Board.md) before reading that tutorial.

## Introduction

The [Game object](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Game.html) is one of the base and very important object in the pygamelib.

While the [Board](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Board.html) is important, it is not only possible but also very easy to write games or applications that do not use it. A good example of that is [pyscii-bird](https://github.com/pygamelib/pyscii-bird). This clone of Flappy Bird does not use the `Board` at all.

It is a bit different for the Game object. While technically, you can do without it, it does provide a lot of useful mechanics. The main features being:

 * Game loop management.
 * Input management.
 * Console state management (like restoring the console state after the game is exited).
 * Time management.
 * etc.

You can do all of that by yourself of course, but then why are you using the pygamelib? :D

In the pygamelib, the philosophy is that the Game object manage the terminal state, time and a couple other things to let the programer focus on the game logic.

To benefit from that, you must provide a reference to a function that takes exactly 3 parameters to the game object:

 1. A reference to the game object itself.
 2. The last key typed by the user (can be `None`).
 3. The time elapsed since last frame (float).

This function is called each frame by the game object. Its prototype is:

```python
def my_update_function(my_game: pygamelib.engine.Game, input_key: blessed.keyboard.Keystroke, delta_time: float) -> None:
  # Do something useful, like for example:
  if input_key == 'Q':
    my_game.stop()
```

Underneath, the pygamelib used the [blessed module](https://blessed.readthedocs.io/en/latest/intro.html) to manage the terminal. Therefor the input key that you get is a [blessed.keyboard.Keystroke](https://blessed.readthedocs.io/en/latest/api/keyboard.html#blessed.keyboard.Keystroke) object. It can be compared to any UTF8 string but has a little more available. Please read the specific documentation of that class.

Let's dig into the details of the Game object.

## Object instantiation: to Singleton or not Singleton

The first thing to know about the Game object is that you have to possibility to use it as a `singleton`. What is that? It is what is called a `design pattern` that solves a specific issue. A design pattern, is (roughly) an algorithm that as been established by other researchers/programers before you and that is a widely accepted solution to a specific problem.

In the case of the `Singleton` the problem is to always access a single instance of an object. It is practical in the context of a game: this way you always refer to the same game management instance.

You should know that the singleton pattern is somewhat contentious. Some people thinks that it is a bad solution to a real problem, other thinks that it is a perfectly decent solution.

The pygamelib does not take sides in that debate! You can instantiate a `Game` object "regularly" or use a singleton pattern. Let's see how.

  
### Without using the singleton pattern

Here we will see how to instantiate a [Game object](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Game.html) "regularly" (without singleton).

```python
from pygamelib.engine import Game
mygame = Game(
     name="A very good game",
     user_update=my_update_function,
     user_update_paused=my_update_function_when_paused,
     mode=constants.MODE_RT,
     player=board_items.ComplexPlayer(sprite=player_sprites['idle_position'], value=0),
 )
```

Now you have successfully created a Game object. For every frame it will call `my_update_function` and give it the 3 parameters (including a reference to itself). The game will work in real time, the player is a complex item represented by a sprite loaded somewhere else in our program. Finally, when the game is paused, the game object will call the `my_update_function_when_paused` function with the same 3 parameters seen earlier.

If you call the constructor again, you will create a different object that will be different from the first one created, even if you give it the same parameters.

This is a perfectly acceptable way of doing things. The only drawback is if you need to access the Game object outside of the update functions, you have to take care of passing the game object reference to everything.

If you think that it might be an issue or that you prefer to be able to have access anytime you want to the game object without necessarily passing its reference to every single function or object of your game (and this is perfectly fine too), you should use the singleton pattern.

### Using the singleton pattern

Instantiating the [Game object](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Game.html) as a singleton is not very different than the regular instantiation, you just need to use the `instance()` static method instead of calling the constructor directly. Everything else is the same:

```python
from pygamelib.engine import Game
mygame = Game.instance(
     name="A very good game",
     user_update=my_update_function,
     user_update_paused=my_update_function_when_paused,
     mode=constants.MODE_RT,
     player=board_items.ComplexPlayer(sprite=player_sprites['idle_position'], value=0),
 )
```

Please note that `Game()` was replaced by `Game.instance()`. The instance static method, takes exactly the same parameters than the constructor but behave differently. If it is the first time that it is called (for the current run), it will instantiate a Game object and return its reference. It will also keep it for itself, so next time that you call the `instance()` method it returns the same object's reference. This way, you have access to the Game object everywhere in your code, including in modules that maintain no reference to the Game object. It also makes the garbage collector's work easier (allegedly).

```python
>>> print(Game.instance().name)
A very good game
>>> print(my_game.name)
A very good game
```

In that example, `my_game` and `Game.instance()` both points toward the same object.

### In all cases

In all cases the Game object takes care of a couple of things for you:

 * It initiate the terminal and manage its states to return it to its previous state when the game exit.
 * It initiate a [Screen object](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Screen.html) accessible through `my_game.screen`. The screen represent the terminal by default but can be configured for a fixed size.
 * It manages the states of the game (start, stop, pause).
 * It initiate terminal colors.
 * etc.

## User update (and paused update)

### The basics

Now let's see how the the update function works and how you can use it in your game or application.

To do so, let's first see an example:

```python
# First the imports
from pygamelib.engine import Game
from pygamelib import constants


# Then we define a simple update function that adds the elapsed time since the last frame to a counter 
def my_update_function(game: Game, input_key, elapsed_time):
    # Add elapsed time to counter
    game.timer += elapsed_time
    # Place a string at the center of the terminal.
    game.screen.place(
        f"Total time: {game.timer}", game.screen.vcenter, game.screen.hcenter
    )
    # Update the screen
    game.screen.update()
    # if counter is over 10 we exit the program.
    if game.timer > 10:
        game.stop()


# This is a placeholder for the pause update function.
def my_update_function_when_paused(game, input_key, elapsed_time):
    pass


if __name__ == "__main__":
    # Create the Game object instance.
    mygame = Game.instance(
        name="A very good game",
        user_update=my_update_function,
        user_update_paused=my_update_function_when_paused,
        mode=constants.MODE_RT,  # It will run in real time
        player=None,  # With no player
    )
    # Add an attribute to our game object named "timer", and initialize it at 0
    setattr(mygame, "timer", 0)
    # Finally run the game. This trigger the main event loop.
    # run() will only return after Game.stop() is called.
    mygame.run()
```

The admittedly unimpressive result being:

![Game example (GIF)](img/getting-started-game-01.gif "Example #01.")


This little example will start a program full screen (in your terminal) print the accumulation of time for about 10 secondes and exit. When it exit, it restore the state of your terminal.

The logic is done in `my_update_function` where each frame we accumulate the elapsed time and display it on screen. Please refer to the [Screen management](#screen-management) section to learn more about the screen object.

This is obviously very simple but it shows the basic structure of a game with the  pygamelib (or with other engines like the [olcPixelGameEngine](https://github.com/OneLoneCoder/olcPixelGameEngine)). You have one entry point for your main game loop. It also offer a performance benefit: you can change the `Game.user_update` function depending on the operations required. For example, here is the original Game object initialization in [pyscii-bird](https://github.com/pygamelib/pyscii-bird):

```python
game = engine.Game.instance(
    name="PYSCII Bird",
    user_update=welcome_screen,
    user_update_paused=update_paused,
    mode=constants.MODE_RT,
    player=board_items.ComplexPlayer(sprite=ascii_bird_fall, value=0),
)
```

Here, the `user_update` is pointing to the `welcome_screen()` function. This one draw and manage the welcome screen of the game. It includes a menu with options and the usual controls over the game execution (start or quit).

But then, when the user hit ENTER while the start menu is selected you can see this in the code:

```python
def welcome_screen(game: engine.Game, inkey, dt: float):

    # If it's the first time that we draw the screen, we initialize it.
    if not game.welcome_screen_initialized:
        init_welcome_screen(game)

    # If the user hits the ENTER key
    if inkey.name == "KEY_ENTER":
        # And the menu is "start"
        if game.current_menu_index == 0:
            # First, we init the game
            init_game(game)
            # Then we change the user_update function
            game.user_update = update_game
    # The rest is not shown
```

This method of dynamically changing the `Game.user_update` function saves us from a big `if ... elif ... else ...` in the update function. That condition, called 30, 60 or even more times per second would hit the performances of your game with no real functional benefit or reason.

Speaking of performances, let's slightly modify our script to measure the processing time that was added by the pygamelib:

```python
from pygamelib.engine import Game
from pygamelib import constants
import time


def my_update_function(game: Game, input_key, delta_time):
    game.count += delta_time
    game.screen.place(
        f"Total time: {game.count}", game.screen.vcenter, game.screen.hcenter
    )
    game.screen.update()
    if game.count > 10:
        game.stop()


def my_update_function_when_paused(game, input_key, delta_time):
    pass


if __name__ == "__main__":

    mygame = Game.instance(
        name="A very good game",
        user_update=my_update_function,
        user_update_paused=my_update_function_when_paused,
        mode=constants.MODE_RT,
        player=None,
    )
    setattr(mygame, "count", 0)
    start = time.time()
    mygame.run()
    print(f"Accumulated time: {mygame.count}")
    print(f"Total time really elapsed: {time.time() - start}")

```

The results are:
```bash
Accumulated time: 10.01921534538269
Total time really elapsed: 10.029518627998186
```

The pygamelib added 0.01 second to the whole and this is going to scale linearly with one constructors parameter: `input_lag`. I made a test with a 100 seconds and the results are:

```bash
Accumulated time: 100.00791239738464
Total time really elapsed: 100.01923766499385
```

Again the added time is just a little more than 0.01 seconds. This is because, the `Game` constructor takes a parameter called `input_lag` that tells the `blessed` module how long it has to wait to return a keyboard input. And the default value for that parameter is 0.01. The difference is the time waited to get an input for the first frame, as there is no time elapsed yet.

### Managing the PAUSE state

Now let's improve that script by putting some code into the `my_update_function_when_paused` function:

```python
# First the imports
from pygamelib.engine import Game
from pygamelib import constants
import time

# Then we define a simple update function that adds the elapsed time since the last frame to a timer
def my_update_function(game: Game, input_key, elapsed_time):
    # Add elapsed time to timer
    game.timer += elapsed_time
    # Place a string at the center of the terminal.
    game.screen.place(
        f"Total time: {game.timer}", game.screen.vcenter, game.screen.hcenter
    )
    # Now let's process the inputs.
    # if the user press the p key
    if input_key == "p":
        # We add a little PAUSE message to the screen
        game.screen.place("PAUSE", game.screen.vcenter + 1, game.screen.hcenter)
        # And we set the game state to pause.
        game.pause()
    # Update the screen
    game.screen.update()
    # if timer is over 10 we exit the program.
    if game.timer > 10:
        game.stop()


# This is the pause update function.
def my_update_function_when_paused(game: Game, input_key, elapsed_time):
    # In pause we do nothing aside from updating the screen and processing events.
    # if the user press the p key
    if input_key == "p":
        # We delete the PAUSE message
        game.screen.delete(game.screen.vcenter + 1, game.screen.hcenter)
        # And we set the game state to RUNNING by using the start() method.
        # It has the benefit of not taking into account the time elapsed while paused.
        # If you want to take it into account just use game.state = constants.RUNNING
        game.start()
    # Screen.update() is aware of its context and since the screen has not changed
    # it is not rendering the screen and simply refresh the display.
    game.screen.update()


if __name__ == "__main__":
    # Create the Game object instance.
    mygame = Game.instance(
        name="A very good game",
        user_update=my_update_function,
        user_update_paused=my_update_function_when_paused,
        mode=constants.MODE_RT,  # It will run in real time
        player=None,  # With no player
    )
    # Add an attribute to our game object named "timer", and initialize it at 0
    setattr(mygame, "timer", 0)
    # Finally run the game. This trigger the main event loop.
    # run() will only return after Game.stop() is called.
    # But this time we had a performance timer using the time module.
    start = time.perf_counter()
    mygame.run()
    # And once the run() method exit, we compare the accumulated time to the time that
    # really elapsed.
    print(f"Accumulated time: {mygame.timer}")
    print(f"Total time really elapsed: {time.perf_counter() - start}")
```

Before going on with the explanations, here is what it looks like (when we press "p" the _game_ pause/unpause):

![Game example (GIF)](img/getting-started-game-02.gif "Example #02.")


We added 2 bits in this script, first we are now responding to keyboard events: when the user press the "p" key, we pause the game and add a little message to the screen:
```python
    if input_key == "p":
        # We add a little PAUSE message to the screen
        game.screen.place("PAUSE", game.screen.vcenter + 1, game.screen.hcenter)
        # And we set the game state to pause.
        game.pause()
```

Then, we wrote some code in the function that handle the pause state of the game:
```python
# This is the pause update function.
def my_update_function_when_paused(game: Game, input_key, elapsed_time):
    # In pause we do nothing aside from updating the screen and processing events.
    # if the user press the p key
    if input_key == "p":
        # We delete the PAUSE message
        game.screen.delete(game.screen.vcenter + 1, game.screen.hcenter)
        # And we set the game state to RUNNING by using the start() method.
        # It has the benefit of not taking into account the time elapsed while paused.
        # If you want to take it into account just use game.state = constants.RUNNING
        game.start()
    # Screen.update() is aware of its context and since the screen has not changed
    # it is not rendering the screen and simply refresh the display.
    game.screen.update()
```

In which we are not doing much: we also react to the press of the "p" key (in that case we delete the PAUSE message and start the game again) and we update the screen. Please refer to the [Screen management](#screen-management) section to learn more about the screen update cycle.

As you can see the behavior of the `Game.user_update_paused` (in our example's case `my_update_function_when_paused`) function is very similar to the `user_update` one. Except that internally it is not. When paused, the following operations are suspended by the `Game` object (if your game uses `Boards`):

 * NPC actuation.
 * Movement accumulation.
 * Projectiles actuation.
 * Items animations.

None of this is relevant if you don't use `Boards` for your game. Therefor, the only difference in that case is the update function called. It gives you the room to better organize your game.

Once the `start()` method is called, the regular game workflow is resumed and it is `Game.user_update` that is called (in this case `my_update_function`).

Please note that now the time elapsed for real is massively different than the time summed by the update function. It is perfectly normal, the "real" time elapsed account for all the time not just the time spent in the update function.

### More controls

Finally let's see how we can enhance a bit the controls through keyboard hits. The idea is to modify our little script to move the label on screen using different keys.

There is an very important detail that was repeated many times already: the input that is given to the update functions is **not a string** it is a [blessed.keyboard.Keystroke](https://blessed.readthedocs.io/en/latest/api/keyboard.html#blessed.keyboard.Keystroke) object. You should really read the documentation of that object. 

But in substance, it means that it can be compared to a UTF-8 string but has more to it. Let's take an example with our update function `my_update_function(game: Game, input_key: blessed.keyboard.Keystroke, elapsed_time: float)`. The `input_key` variable can be tested in the following ways:

```python
# We can test if it is a string (i.e: a character key)
if input_key == "a":
    pass
# Or we can test the name of the key, in that case the left arrow key. Please read the blessed Keystroke documentation for a list of key names.
elif input_key.name == "KEY_LEFT":
    pass
# We can also check for the key code directly.
elif input_key.code == 343:  # ENTER on my system
    pass
```

Let's apply that by modifying a bit our `my_update_function` function:

```python
# Then we define a simple update function that adds the elapsed time since the last frame to a timer
def my_update_function(game: Game, input_key, elapsed_time):
    # Add elapsed time to timer
    game.timer += elapsed_time

    # Now let's process the inputs.
    # if the user press the p key
    if input_key == "p":
        # We add a little PAUSE message to the screen
        game.screen.place(
            "PAUSE",
            game.screen.vcenter + 1 + game.row_offset,
            game.screen.hcenter + game.column_offset,
        )
        # And we set the game state to pause.
        game.pause()
    elif input_key == "a" or input_key.name == "KEY_LEFT":
        game.screen.delete(
            game.screen.vcenter + game.row_offset,
            game.screen.hcenter + game.column_offset,
        )
        game.column_offset -= 1
    elif input_key == "d" or input_key.name == "KEY_RIGHT":
        game.screen.delete(
            game.screen.vcenter + game.row_offset,
            game.screen.hcenter + game.column_offset,
        )
        game.column_offset += 1
    elif input_key == "s" or input_key.name == "KEY_DOWN":
        game.screen.delete(
            game.screen.vcenter + game.row_offset,
            game.screen.hcenter + game.column_offset,
        )
        game.row_offset += 1
    elif input_key == "w" or input_key.name == "KEY_UP":
        game.screen.delete(
            game.screen.vcenter + game.row_offset,
            game.screen.hcenter + game.column_offset,
        )
        game.row_offset -= 1
    elif input_key == "Q":
        game.stop()

    # Place a string at the center of the terminal + the current offset.
    game.screen.place(
        f"Total time: {round(game.timer,2)}",
        game.screen.vcenter + game.row_offset,
        game.screen.hcenter + game.column_offset,
    )

    # Update the screen
    game.screen.update()

```

So what have we done here? Well, we added a couple of `elif` to handle direction keys. We are supporting WASD and arrow keys. And when one of these keys is hit, we change the row or column offset. This offset is then used to change the position of the text on screen. In short: use the keys to move the text on screen.

We also changed the condition to exit the game, now the user needs to press Shift+q to exit.

We are using properties that do not exists in our game object yet, so we need to add them to the game object (it is obviously not a sustainable approach and we will see a better way of doing this in a moment):

```python
if __name__ == "__main__":
    # Create the Game object instance.
    mygame = Game.instance(
        name="A very good game",
        user_update=my_update_function,
        user_update_paused=my_update_function_when_paused,
        mode=constants.MODE_RT,  # It will run in real time
        player=None,  # With no player
    )
    # Add an attribute to our game object named "timer", and initialize it at 0
    setattr(mygame, "timer", 0)
    setattr(mygame, "row_offset", 0)
    setattr(mygame, "column_offset", 0)
    # Finally run the game. This trigger the main event loop.
    # run() will only return after Game.stop() is called.
    mygame.run()
```

Here is the result:
![Game example (GIF)](img/getting-started-game-03.gif "Example #03.")

This simple example, shows how to handle the inputs in the updates functions. However, the way that we offset the position of the text is not sustainable. You cannot keep adding attributes to the `Game` object. It will become a mess very quickly. The solution in that case will be to use one of the object of the `pygamelib` that is designed for that kind of things: [pygamelib.base.Text](https://pygamelib.readthedocs.io/en/latest/pygamelib.base.Text.html). Please refer to the [Screen management](#screen-management) section where we will discuss that in more details.

## Screen management

:warning: This tutorial focus exclusively on what we call the **Improved Screen Management** stack. A simplified way of managing elements on the terminal screen. If you want to know more about the **Direct Screen Management** stack please read the [documentation](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Screen.html). :warning:

### Introduction to Screen

As we said earlier, when a new instance of the `Game` object is created, it create an instance of the [Screen](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Screen.html) object. This object represent an abstraction of the console screen. It is easy to manipulate and manage. The trade of is of course performances. It is a bit slower than writing direct output to the terminal. It is however still fairly fast (60+ FPS easy) and we think that the slightly reduced performances are an acceptable price to pay for the ease of use and the general better quality of life.

When you let the `Game` object create the screen for you, it will create a screen object that has the current's terminal dimensions. If you wish, you can specify the size of the screen, regardless of the actual terminal size.

```python
myscreen = Screen()  # will have the size of the terminal.
myscreen = Screen(50, 25)  # will have a width of 50 characters and a height of 25. Regardless of the actual terminal size.
```

The `Screen` object works, internally, more like a regular graphic screen buffer than a character stream in the terminal. Without getting into details, `Screen` manages 2 numpy buffers. The first one (display buffer) is where you manipulate objects (it only store object references) and the second one (frame buffer) is the rendering buffer where the first buffer is rendered before being output to the terminal. If you want to know more about the internals of the `Screen` object please read the [documentation](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Screen.html).
 
### Managing the screen

The screen management is very easy and is done in 3 simple steps:

 1) Organize your objects on screen (place, move, remove, change colors, etc.).
 2) Render the display buffer into the frame buffer.
 3) Update the terminal with the new frame buffer (i.e: display the screen).

In term of code it could look like this:

```python
# Create a Screen object
my_screen = Screen()
# Place a string at row 5 and column 10
my_screen.place("This is a silly example!", 5, 10)
my_screen.render()
my_screen.update()
```

But in reality you can skip the call to `render()` because `update()` actually check if the buffers have changed and need to be rendered. If it is needed, it calls `render()`. If not, it just display without rendering (better performances).

Calling `render()` twice in a row will not render the screen twice. A modification needs to occur for the screen to be re-rendered. If you absolutely need the screen to be re-rendered against the `pygamelib` better judgement, you can use `force_render()`. It renders unconditionally.

On the surface, that is everything there is to know! But to exploit the `Screen` object completely, you should know a little bit more.

First, let's review the important method of the Screen class:

**Element management:**

 * `place(element, row, column, rendering_pass)`: places the `element` at the given coordinates. The element can be various things, please read the [documentation](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Screen.html#pygamelib.engine.Screen.place). The rendering pass parameter is an int that controls when the element is rendered. If you want an element to be rendered on top of another, place it with a higher `rendering_pass`. For example, [dialogs from the ui module](https://pygamelib.readthedocs.io/en/latest/pygamelib.gfx.ui.Dialog.html) are automatically placed on rendering_pass 2. It is **important** to keep in ming that `place()` will **always** trigger the rendering of the screen. So it is a good idea to place stuff on the screen **outside** of your main game loop (so the `Screen` object can try to optimize the rendering cycle).
 * `get(row, column)`: returns the element at the given position.
 * `delete(row, column)`: delete the element at the given position.

**Rendering cycle management:**

 * `render()`: Render the display buffer into the frame buffer (if needed).
 * `update()`: Update the terminal by displaying the content of the frame buffer.
 * `force_render()`: Force the immediate rendering of the display buffer into the frame buffer, regardless of the state of these buffers (i.e: it re-render even if it's useless).
 * `force_update()`: Force the immediate rendering and display of the buffers.
 * `trigger_rendering()`: Trigger the rendering for the next update cycle. This means that the next time `update()` will be called, it will call `render()` before updating the terminal's display.

Please note that the `force_update` and `force_render` method are bypassing any attempt at optimization. If you are not careful in using them, it is likely that you will render the same frame multiple times before displaying it.

This is slightly out of the scope of that introductory tutorial, but `Screen` inherits from [PglBaseObject](https://pygamelib.readthedocs.io/en/latest/pygamelib.base.PglBaseObject.html) and as such, when an element that also inherits from `PglBaseObject` is `place()`d on the screen, the `Screen` object adds itself to the observers of that element. The screen will therefor be notified of any changes in these objects and will trigger the rendering of the screen.

There is something **very** important with `PglBaseObject`: the `screen_row` and `screen_column` properties. These are maintained by the `Screen` object, it always keeps them accurate. As long as a `PglBaseObject` is placed on the screen, these 2 properties will hold the correct screen coordinates. 

To illustrate that, let's change our text moving example. First, here is the code:

```python
# First the imports
from pygamelib.engine import Game
from pygamelib import constants
from pygamelib.base import Text
from pygamelib.gfx.core import Color
from pygamelib import functions
import time

# Let's define 2 constants colors (red and green)
RED = Color(255, 0, 0)
GREEN = Color(0, 255, 0)


# Then we define a simple update function that adds the elapsed time since the last frame to a timer and
# manage some inputs to move the displayed text around.
def my_update_function(game: Game, input_key, elapsed_time):
    # Add elapsed time to timer
    game.timer += elapsed_time
    game.main_label.text = f"Total time: {round(game.timer, 2)}"

    row_offset = 0
    column_offset = 0

    # Now let's process the inputs: p for pause arrow/wasd to move test and Shift+q to quit.
    if input_key == "p":
        # We now replace the text label's text by pause (therefor, the counter is not visible anymore
        # while the game is paused)
        game.main_label.text = "PAUSE"
        # And we set the game state to pause.
        game.pause()
    elif input_key == "a" or input_key.name == "KEY_LEFT":
        column_offset -= 1
    elif input_key == "d" or input_key.name == "KEY_RIGHT":
        column_offset += 1
    elif input_key == "s" or input_key.name == "KEY_DOWN":
        row_offset += 1
    elif input_key == "w" or input_key.name == "KEY_UP":
        row_offset -= 1
    elif input_key == "Q":
        game.stop()

    # Now if any of the offset is not 0 (i.e: the user is trying to move the text)
    if row_offset != 0 or column_offset != 0:
        # We delete the text from its previous screen position.
        # Important: here we are using the screen coordinates of the PglBaseObject that is the Text object.
        game.screen.delete(
            game.main_label.screen_row,
            game.main_label.screen_column,
        )
        # Then we use pygamelib.functions.clamp to clamp the position within the screen's boundary.
        r = functions.clamp(
            game.main_label.screen_row + row_offset, 0, game.screen.height - 1
        )
        c = functions.clamp(
            game.main_label.screen_column + column_offset, 0, game.screen.width - 1
        )
        # We then calculate the distance between the text and the boundaries of the screen.
        distance = min(c, game.screen.width - c, r, game.screen.height - r)
        # As well as the maximum distance (when the text is at the center of the screen).
        max_distance = min(
            game.screen.hcenter,
            game.screen.width - game.screen.hcenter,
            game.screen.vcenter,
            game.screen.height - game.screen.vcenter,
        )
        # Now let's change the text color depending on the distance to the boundaries of the screen.
        # Green at the center and red at the boundaries (and linearly interpolate between red and green
        # depending on the distance)
        game.main_label.fg_color = RED.blend(GREEN, distance / max_distance)
        game.screen.place(
            game.main_label,
            r,
            c,
        )

    # Update the screen
    game.screen.update()


# This is the pause update function.
def my_update_function_when_paused(game: Game, input_key, elapsed_time):
    # In pause we do nothing aside from updating the screen and processing events.
    # if the user press the p key
    if input_key == "p":
        # We delete the PAUSE message
        game.main_label.text = f"Total time: {round(game.timer, 2)}"
        # And we set the game state to RUNNING by using the start() method.
        # It has the benefit of not taking into account the time elapsed while paused.
        # If you want to take it into account just use game.state = constants.RUNNING
        game.start()
    # Screen.update() is aware of its context and since the screen has not changed
    # it is not rendering the screen and simply refresh the display.
    game.screen.update()


if __name__ == "__main__":
    # Create the Game object instance.
    mygame = Game.instance(
        name="A very good game",
        user_update=my_update_function,
        user_update_paused=my_update_function_when_paused,
        mode=constants.MODE_RT,  # It will run in real time
        player=None,  # With no player
    )
    # Add an attribute to our game object named "timer", and initialize it at 0
    setattr(mygame, "timer", 0)
    # We replace our previous attributes with a text object. Its foreground color is green.
    # (and we keep only that reference in the Game object)
    setattr(mygame, "main_label", Text("Total time: 0", GREEN))
    # We place the text on screen.
    mygame.screen.place(
        mygame.main_label,
        mygame.screen.vcenter,
        mygame.screen.hcenter,
    )
    # Finally run the game. This trigger the main event loop.
    # run() will only return after Game.stop() is called.
    mygame.run()
```

And before going through the important points, here is the result:

![Game example (GIF)](img/getting-started-game-04.gif "Example #04.")

In the previous example, we added 2 attributes to our game object `row_offset` and `column_offset`. It obviously is not a sustainable way of doing things. Maintaining a catalog of objects is one thing, maintaining a catalog of objects coordinate is another one entirely. Particularly since we have no way to guarantee that the object is still at these coordinates.

In this example, we place a `Text` object on screen and forget about its coordinates. It is because most of the pygamelib's objects are inheriting from the [PglBaseObject](https://pygamelib.readthedocs.io/en/latest/pygamelib.base.PglBaseObject.html) class. And all `PglBaseObject` have a `screen_row` and `screen_column` attribute that is automatically maintained by the `Screen` object. So we don't have to manage that ourselves.

That is the reason why we do not have to maintain a specific set of coordinates. 

## Game cycle management

start, stop, pause and run

should talk about the fact that a level is actually the sum of a board and everything that needs to be managed in it (NPC, Animations, projectiles, etc.)

## Real time or turn by turn

### Input lag

## Partial display

## Actuation (NPC, Projectiles) and Animations


## Deprecated features

Menus.

## Documentation & Help

The full documentation for the Game object is available on [readthedocs](https://pygamelib.readthedocs.io/en/latest/engine.html#pygamelib.engine.Game).

If you have issues and want some help, you can either ask in the [Discussion](https://github.com/arnauddupuis/pygamelib/discussions/categories/q-a) tab of the Github repository or come ask your question on [Discord](https://discord.gg/ZtVaMqr).
