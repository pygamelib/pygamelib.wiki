# Migration from version 1.2.x to 1.3.0
- [Migration from version 1.2.x to 1.3.0](#migration-from-version-12x-to-130)
  - [Introduction](#introduction)
  - [Important but non-breaking changes](#important-but-non-breaking-changes)
    - [Partial display with the new Improved Screen Management stack](#partial-display-with-the-new-improved-screen-management-stack)
    - [Attributes moved from a subclass to BoardItem](#attributes-moved-from-a-subclass-to-boarditem)
    - [BoardItem graphic representation](#boarditem-graphic-representation)
    - [Void cells know where they are now](#void-cells-know-where-they-are-now)
    - [Observers/notification system](#observersnotification-system)
    - [UI module](#ui-module)
  - [Real breaking changes](#real-breaking-changes)
    - [BoardItem.type](#boarditemtype)
    - [Actuators' next_move() no longer returns None](#actuators-next_move-no-longer-returns-none)
    - [BoardItem.inventory_space is no longer a method.](#boarditeminventory_space-is-no-longer-a-method)
    - [Let's talk about Color](#lets-talk-about-color)
  - [Conclusion](#conclusion)

## Introduction

While version 1.3.0 does not break as many things as the 1.2.0, there is still a couple of breaking changes.

## Important but non-breaking changes

Let's start easy with changes that are not breaking anything (mostly because they are new features) but using them may have an impact on your code and the way it is written.

### Partial display with the new Improved Screen Management stack

When using the new Improved Screen Management stack and partial display at the same time, you now have to set ``Board.partial_display_focus``. It is not breaking anything in existing code but it will not behave as you want if you just ``Screen.place()`` your board (that uses partial display) without setting the `partial_display_focus` to the player first.

Let's say that your code look something like that:

```python
from pygamelib.engine import Game
from pygamelib.board_items import Player

# Some init code.
game = Game(
    player=Player(model="@"),
)

board = game.load_board("data/levels/level_01.json", 1)
game.change_level(1)

# Then you proceed to detect if you should activate partial display or not
if board.width >= game.screen.width or board.height >= game.screen.height:
    board.enable_partial_display = True
    board.partial_display_viewport = [
        (game.screen.height - 2) // 2,
        (game.screen.width - 2) // 4,
    ]

# And somewhere else in your code you have a line to display the current board.
game.display_board()
```

First of all, if you don't need the new stuff (UI module, particle system, etc.) this code will keep working. Nothing to change here.

But if you want to convert it to the 1.3.0 style, you need to change a couple of things:

```python
from pygamelib.engine import Game
from pygamelib.board_items import Player

# Init code stay the same, even if we could use Game.instance() instead of the constructor
game = Game(
    player=Player(model="@"),
)

board = game.load_board("data/levels/level_01.json", 1)
game.change_level(1)

# Somewhere we need to place the board on screen, here we place it at line 5 and column 0.
game.screen.place(board,5,0)

# Then you proceed to detect if you should activate partial display or not
if board.width >= game.screen.width or board.height >= game.screen.height:
    board.enable_partial_display = True
    board.partial_display_viewport = [
        (game.screen.height - 2) // 2,
        (game.screen.width - 2) // 4,
    ]
    # Now for the partial display to work correctly you need to set a focus point.
    # Here the partial display will be centered on the player but it could be centered on a Camera or NPC
    # or any object that has a row and column attribute.
    board.partial_display_focus = game.player

# And somewhere else in your code you have a line to update the screen
game.screen.update()
```

### Attributes moved from a subclass to BoardItem

In version 1.2.x, only a couple of board items had the possibility to change the `overlappable`, `restorable`, `pickable` and `can_move` attributes.  
With version 1.3.0, all subclasses of BoardItem now have the ability to set/get the value of `overlappable`, `restorable`, `pickable` and `can_move`.

Following the same philosophy, the `value` attribute was also moved into BoardItem.

Finally, it means that the `Player` object can now be overlapped! At long last, the player can now go under bridges or flying stuff...

### BoardItem graphic representation

There is another significant change of behavior in BoardItem and all of its subclasses: the `model` attribute is now superseded by the `sprixel` attribute.  
This means that if both are provided to a board item constructor, the `sprixel` attribute now has priority and `model` will be ignored.

As a matter of fact, the `BoardItem.model` property is an alias to `BoardItem.sprixel.model` now.

```bash
$ python
Python 3.10.7 (main, Sep  7 2022, 00:00:00) [GCC 12.2.1 20220819 (Red Hat 12.2.1-1)] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> from pygamelib import board_items
>>> from pygamelib.gfx import core
>>> i = board_items.BoardItem(model='#', sprixel=core.Sprixel('@'))
>>> i
@
>>> i.model
'@'
```

It is not a breaking change because not changing anything to your code will not result in any break. The BoardItem constructor automatically create a sprixel if you use `model` in the constructor:

```bash
>>> i2 = board_items.BoardItem(model='#')
>>> i2
#
>>> i2.sprixel.model
'#'
>>> i2.model
'#'
```

The good point of all of that is that you can use this to enhance your game/application with very little changes to the code. For example:

![Migration example](img/migration-12x-to-130-01.png "Example #01.")


### Void cells know where they are now

Small but meaningful change: when a `BoardItemVoid` is initialized on a board, it now knows (and retain) its own position (like the other items).

### Observers/notification system

The observers and notification system should be considered in beta version, most of it is done but we still need to iron out some bugs. We also need to transition some objects from a callback system to a notification/event based system.

Some restrictions exists. The most significant so far is the fact that the notifications are not cascading down the objects/observers tree. This means that changing a specific attributes might not trigger the notifications that you expect. For example:

```python
    screen = Game.instance().screen
    text = base.Text("This is an example", fg_color=core.Color(125,125,125))
    screen.place(text, screen.vcenter, screen.hcenter)
    # The screen will be updated
    screen.update()

    # In that case the screen will also be updated because Text (as all PglBaseObject objects) notify
    # Screen from all it's direct changes.
    color = text.fg_color
    color.r = 255
    text.fg_color = color
    screen.update()

    # In that case however you have to use Screen.force_update() as the change notification is not
    # passed down (or up) from Color to Text to Screen.
    text.fg_color.r = 255
    screen.update()  # Screen is NOT repainted
    screen.force_update()  # Screen is going to be repainted

    # You can manually attach the color to the screen to force the behavior
    text.fg_color.attach(screen)
    # And in that case, changing a color element will have the intended effect.
    text.fg_color.g = 255
    screen.update()  # Here the screen is going to be repainted.
```

### UI module

For the moment the UI module is mostly in `alpha` stage, there's still a lot of things missing. One of the limitation is that the `Screen` might not know that it needs to be re-rendered. So it is a good idea for the moment to call `Screen.trigger_rendering()` when updating a UI component. Another more extreme option is to call `Screen.force_update()` instead of `Screen.update()`.

## Real breaking changes

There are few real (or hard) breaking changes in this release, but they are seriously breaking backward compatibility.

### BoardItem.type

`pygamelib.board_items.BoardItem.type` has been renamed to `pygamelib.board_items.BoardItem.item_type` because it was creating issue and conflicts for obvious reasons.

This is not hard to fix but it might be long and annoying. Sorry for that. In practice, it means changing the constructor's parameter from `type` to `item_type`. For example:

```python

# This code (pygamelib 1.2.x)
npc = board_item.NPC(
    name='Idiot Mc Stupid',
    sprixel=Sprixel("@", fg_color=CYAN),
    type='random_seeker',
)

# Needs to be change to that (pygamelib 1.3.0+):
npc = board_item.NPC(
    name='Idiot Mc Stupid',
    sprixel=Sprixel("@", fg_color=CYAN),
    item_type='random_seeker',
)
```

It is one these changes that is not hard to make but is annoying.

### Actuators' next_move() no longer returns None

In `pygamelib.actuators` for all actuators, the `next_move()` method must return `pygamelib.constants.NO_DIR` if there's no direction available. It returns NO_DIR even if the Actuator does something else than moving.

If you use actuators and directly check the result of `next_move()` or if you override Actuator, this change will break your code. If you are just using the default actuators to move NPC, you will be fine and have nothing to do.

Consider the following example:

```python
class TurretBehavior(actuators.Actuator):
    def __init__(
        self,
        parent,
        shooting_rate: int = 1.0,
        hit_callback=None,
        hit_damages=10,
        projectile_model="-",
        shooting_direction=base.Vector2D(0, -1),
    ):
        super().__init__(parent)
        self._shooting_timer = time.time()
        self.shooting_rate = shooting_rate
        self._shooting_timer = time.time()
        self.hit_callback = hit_callback
        self.hit_damages = hit_damages
        self.projectile_model = projectile_model
        self.shooting_direction = shooting_direction

    def next_move(self):
        if time.time() - self._shooting_timer >= self.shooting_rate:
            direction = self.shooting_direction
            game = self.parent.parent.parent
            # Create a projectile to shoot.
            p = board_items.Projectile(
                direction=direction,
                range=30,
                movement_speed=0.05,
                model=self.projectile_model,
                hit_model="*",
                hit_callback=self.hit_callback,
                callback_parameters=[self.hit_damages],
            )
            # Define where to place it on the Board.
            col_offset = 0
            row_offset = 0
            if direction.column > 0:
                col_offset = self.parent.width - 1
            if direction.row > 0:
                row_offset = self.parent.height - 1
            # Add the projectile to the Game's current level.
            game.add_projectile(
                game.current_level,
                p,
                self.parent.row + direction.row + row_offset,
                self.parent.column + direction.column + col_offset,
            )
            # Reset the shooting timer.
            self._shooting_timer = time.time()
        # We don't care about actually moving, our "move" was to shoot!
        return constants.NO_DIR
```

This actuator is used for static turrets that fire in a fix direction. The `next_move()` method is doing the firing job. However that turret is static, so it does not move. Therefor, it always returns `constants.NO_DIR`. In the 1.2.x version it would have returned `None`.

### BoardItem.inventory_space is no longer a method.

There was a conflict with `pygamelib.board_items.BoardItem.inventory_space`: it was both a class attribute and a method. The conflict has been solved by removing the method and changing the attribute into a proper Python's property.

Practically speaking, if your code uses code like this:

```python
from pygamelib.board_item import Treasure
from pygamelib.gfx.core import Sprixel

t = Treasure(name='coin', sprixel=Sprixel('o'))

## ...

if t.inventory_space() <= myplayer.inventory.available_space():
    myplayer.inventory.add_item(t)
```

You will see a crash that says:

```bash
TypeError: 'int' object is not callable
```

The only change required is to remove the parenthesis, as `inventory_space` is now a property:

```python
from pygamelib.board_item import Treasure
from pygamelib.gfx.core import Sprixel

t = Treasure(name='coin', sprixel=Sprixel('o'))

# ...

# Just remove the () to t.inventory_space
if t.inventory_space <= myplayer.inventory.available_space():
    myplayer.inventory.add_item(t)
```

### Let's talk about Color

In version 1.3.0, we introduced a new ``pygamelib.gfx.core.Color`` object to unify and simplify the color representation of the terminal's characters. The rational is that the color is always the same, wether you use it for foreground or background coloring. These are notions specific to the terminal. Therefor, we let the `pygamelib` handle the formatting and concentrate on just the color.

This has some implication because before that, you add to use ``Terminal.on_color_rgb()`` and ``Terminal.color_rgb()`` (`Terminal` comes from the blessed module) to express the colors of a character. The new system is much easier to use but the drawback is that it requires to change the initialization of every Sprixel and Text of your game (sorry...).

This means that when you had the following code:

```python
from pygamelib.gfx.core import Sprixel

sprixel=Sprixel(
    '#',
    screen.terminal.on_color_rgb(128,56,32),
    screen.terminal.color_rgb(255,255,0),
)
```

You will need to change it to:

```python
from pygamelib.gfx.core import Sprixel, Color

sprixel=Sprixel(
    '#',
    Color(128,56,32),
    Color(255,255,0),
)
```



## Conclusion

The 1.3.0 version is a massive update, much much bigger than any previous release. Despite that and despite deeply changing a lot of underlying mechanisms there's not that many breaking changes.

It might means that we are slowly converging towards some sort of stability!

Have fun with this release!