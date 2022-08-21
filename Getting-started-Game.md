:construction: **This is a work in progress!** :construction:

- [Getting started: The Game object](#getting-started-the-game-object)
  - [Requirements](#requirements)
  - [Introduction](#introduction)
  - [Object instantiation: to Singleton or not Singleton](#object-instantiation-to-singleton-or-not-singleton)
    - [Object instantiation](#object-instantiation)
    - [Without using the singleton pattern](#without-using-the-singleton-pattern)
    - [Using the singleton pattern](#using-the-singleton-pattern)
    - [In all cases](#in-all-cases)
  - [User update (and paused update)](#user-update-and-paused-update)
  - [Screen management](#screen-management)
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
  # Do something useful
  if input_key == 'Q':
    my_game.stop()
```

Underneath, the pygamelib used the [blessed module](https://blessed.readthedocs.io/en/latest/intro.html) to manage the terminal. Therefor the input key that you get is a [blessed.keyboard.Keystroke](https://blessed.readthedocs.io/en/latest/api/keyboard.html#blessed.keyboard.Keystroke) object. It can be compared to any UTF8 string but has a little more available. Please read the specific documentation of that class.

Let's dig into the details of the Game object.

## Object instantiation: to Singleton or not Singleton

The first thing to know about the Game object is that you have to possibility to use it as a `singleton`. What is that? It is what is called a `design pattern` that solves a specific issue. A design pattern, is (roughly) an algorithm that as been established by other researchers/programers before you and that are a widely accepted solution to a specific problem.

In the case of the `Singleton` the problem is to always access a single instance of an object. It is practical in the context of a game: this way you always refer to the same game management instance.

You should know that the singleton pattern is somewhat contentious. Some people thinks that it is a bad solution to a real problem, other thinks that it is a perfectly decent solution.

The pygamelib does not take sides in that debate! You can instantiate a `Game` object "regularly" or use a singleton pattern. Let's see how.

### Object instantiation
  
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

## Screen management

## Game cycle management

start, stop, pause and run

## Real time or turn by turn

## Input lag

## Partial display

## Actuation (NPC, Projectiles) and Animations


## Deprecated features

Menus.

## Documentation & Help

The full documentation for the Game object is available on [readthedocs](https://pygamelib.readthedocs.io/en/latest/engine.html#pygamelib.engine.Game).

If you have issues and want some help, you can either ask in the [Discussion](https://github.com/arnauddupuis/pygamelib/discussions/categories/q-a) tab of the Github repository or come ask your question on [Discord](https://discord.gg/ZtVaMqr).
