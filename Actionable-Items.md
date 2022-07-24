:construction: **This is a work in progress!** :construction:


- [Actionable items](#actionable-items)
  - [Requirements](#requirements)
  - [Introduction](#introduction)
  - [Generic concepts](#generic-concepts)
  - [Coding with actionables](#coding-with-actionables)
    - [Actionable](#actionable)
    - [GenericActionableStructure](#genericactionablestructure)
    - [ActionableTile](#actionabletile)
  - [Documentation & Help](#documentation--help)
  - [Next](#next)

# Actionable items

## Requirements

This tutorial is written for the pygamelib 1.3.0 and greater.

Please [install the pygamelib](Getting-started-installation.md) before starting.

## Introduction

Actionable items are a type of board items that can be triggered by movable items (like the player or an NPC for example).

In the pygamelib, you will find 3 actionable items:

 - `Actionable`: the base class for all actionable.
 - `GenericActionableStructure`: a GenericStructure that is also an Actionable.
 - `ActionableTile`: a complex (multi-characters) GenericActionableStructure.

In this tutorial we will discuss the concept of actionable items and we'll see examples of implementations.

## Generic concepts

At its core an actionable item is an immovable board item. In term of inheritance, the graph looks like that:

```
                                        GernericActionableStructure
                                      /
  BoardItem -> Immovable -> Actionable
                                      \
                                        ActionableTile

```

The only meaningful difference between `GenericActionableStructure` and `ActionableTile` is the ability for the later to be represented with a [Sprite](https://pygamelib.readthedocs.io/en/latest/pygamelib.gfx.core.Sprite.html).

Otherwise all `Actionable` objects share the same base behavior: you give them a callback function when you construct the object and this function will be called automatically by the [Board](https://pygamelib.readthedocs.io/en/latest/pygamelib.engine.Board.html) when an item collides with it.

In general, you want to use an `Actionable` item when you want something to be done when a player or NPC collide with it.

A couple simple examples are:

 - A door or a portal to another level,
 - A trap that needs to inflict damages upon activation.
 - A healing spot (that needs to heal the user upon activation).
 - A mechanism that needs to be activated for further progression.
 - A zone that activate a cut scene.
 - etc.

A more convoluted example could be:

  If you have a companion system and some pickable items should go to their inventory and not the player's one. Instead of instantiating a [Treasure](https://pygamelib.readthedocs.io/en/latest/pygamelib.board_items.Treasure.html), you use an `Actionable` to trigger the correct actions (the engine does not support these use cases by default). In that case, the item to put in the companion inventory will be store in the `Actionable.extra_parameters` list.

In any case it is a simple but versatile system.

Depending on when you read this document, the callback system might be optional as `Actionable` might already be using the [observer system](https://pygamelib.readthedocs.io/en/master/pygamelib.base.PglBaseObject.html#pygamelib.base.PglBaseObject.attach) and send a signal when it's activated.

In that case, just think of the [handle_notification()](https://pygamelib.readthedocs.io/en/master/pygamelib.base.PglBaseObject.html#pygamelib.base.PglBaseObject.handle_notification) as the callback method that we are using in the rest of this tutorial. Just be careful of the method's parameters as `handle_notification()` is a class method not a stand-alone function.

Now let's see some code!

## Coding with actionables

### Actionable

As we talked about earlier, `Actionable` is the base class of all this system. But in reality, you will rarely use it directly. Its main use is to be subclassed for specific purpose.

Anyway, let's code a simple portal system with it. The code is very straightforward: when the portal is activated, the level change. We will set 2 boards with different colors for easy identification.

Here is the code:

```python
from pygamelib import engine, constants, board_items
from pygamelib.gfx import core


# Here is our callback
def change_level_callback(action_parameters):
    # We set the game object as the first extra_param, so let's get it back
    game = action_parameters[0]
    # Now we just oscillate between two levels
    if game.current_level == 1:
        game.change_level(2)
    else:
        game.change_level(1)

    # Once, the level is changed, we need to update the screen
    game.screen.delete(0, 0)
    game.screen.place(game.current_board(), 0, 0)


# This is the update function that will be called every frame.
# The parameters are: a reference to the game object, the last input (can be None) and
# the elapsed time since the last frame.
def main_game_update(game: engine.Game, input_key, elapsed_time: float):

    # Here we just handle the inputs (Q for quit and arrows to move)
    if input_key == "Q":
        game.stop()
    elif input_key.name == "KEY_RIGHT":
        game.move_player(constants.RIGHT)
    elif input_key.name == "KEY_LEFT":
        game.move_player(constants.LEFT)
    elif input_key.name == "KEY_DOWN":
        game.move_player(constants.DOWN)
    elif input_key.name == "KEY_UP":
        game.move_player(constants.UP)

    # And we need to update the screen at each frame.
    # update() will only redraw the screen if something changed, whereas force_update()
    # will redraw the screen regardless of its state.
    game.screen.update()


if __name__ == "__main__":
    # Now let's create a game object.
    game = engine.Game(
        # MODE_RT tells the game to run in real time.
        mode=constants.MODE_RT,
        # The player will be a cyan "@"
        player=board_items.Player(
            sprixel=core.Sprixel("@", fg_color=core.Color(255, 0, 0))
        ),
        # Finally we set the update function. It will be called every frame.
        user_update=main_game_update,
    )
    # Now let's create our 2 boards.
    b1 = engine.Board(
        # We set the size of the board to be 20 columns by 10 rows.
        size=[20, 10],
        # This controls the background color of the board. This one will be blue-ish
        ui_board_void_cell_sprixel=core.Sprixel(
            " ", bg_color=core.Color(125, 125, 200)
        ),
    )
    b2 = engine.Board(
        # We set the size of the board to be 20 columns by 10 rows.
        size=[20, 10],
        # This controls the background color of the board. This one will be green-ish
        ui_board_void_cell_sprixel=core.Sprixel(
            " ", bg_color=core.Color(125, 200, 125)
        ),
    )

    # Now we add the boards to the game.
    game.add_board(1, b1)
    game.add_board(2, b2)

    # Change level to level 1
    game.change_level(1)

    # The only thing remaining is to set up the Actionable objects.
    a1 = board_items.Actionable(
        # The actionable will be a black "A"
        sprixel=core.Sprixel("A", fg_color=core.Color(0, 0, 0)),
        # The callback action will be the change_level_callback function
        action=change_level_callback,
        # The action_parameters will be the game object
        action_parameters=[game],
    )
    # We add the actionable to the board at row 2 and column 10
    b1.place_item(a1, 2, 10)

    # And the second one
    a2 = board_items.Actionable(
        # The actionable will be a white "A"
        sprixel=core.Sprixel("A", fg_color=core.Color(255, 255, 255)),
        # The callback action will be the change_level_callback function
        action=change_level_callback,
        # The action_parameters will be the game object
        action_parameters=[game],
    )
    # We add the actionable to the board at row 9 and column 2
    b2.place_item(a2, 9, 2)

    # Now we create our actionable.

    # Place the board on screen (the Game object automatically creates a screen of the
    # size of the terminal). You can create your own screen if you want.
    game.screen.place(b1, 0, 0)  # Top left corner

    # And finally run the game
    game.run()

```

The result looks like that:
![Actionable example 01 (GIF)](img/actionable-example-01.gif "Actionable example 01")

### GenericActionableStructure

### ActionableTile

## Documentation & Help

he full documentation for the Actionable objects is available on [readthedocs](https://pygamelib.readthedocs.io/en/latest/board_items.html):
 - [Actionable](https://pygamelib.readthedocs.io/en/latest/pygamelib.board_items.Actionable.html)
 - [GenericActionableStructure](https://pygamelib.readthedocs.io/en/latest/pygamelib.board_items.GenericActionableStructure.html)
 - [ActionableTile](https://pygamelib.readthedocs.io/en/latest/pygamelib.board_items.ActionableTile.html)

If you have issues and want some help, you can either ask in the [Discussion](https://github.com/arnauddupuis/pygamelib/discussions/categories/q-a) tab of the Github repository or come ask your question on [Discord](https://discord.gg/ZtVaMqr).

## Next

The next page that you should consult is the [Game object](Getting-started-Game).