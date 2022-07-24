# Introduction

With version 1.2.0 the library was renamed and refactored. This obviously introduces a slew of breaking changes.
However, since the objects API remains 99% compatible it is fairly simple to migrate to v. 1.2.0.

# "Soft" Breaking changes

Theses are breaking changes but really it is mainly just a matter of renaming the imports and use the correct sub modules.

Here is the complete list:

 * gamelib.Game, gamelib.Board, gamelib.Inventory are now unified into **pygamelib.engine**.
 * gamelib.HacExceptions and gamelib.Utils are now unified into **pygamelib.base**. For exceptions, Hac prefix was replaced by Pgl but for convenience mirror classes were added to not break existing games.
 * gamelib.BoardItems, gamelib.Movable, gamelib.Immovable, gamelib.Characters and gamelib.Structures are now unified into **pygamelib.board_items**.
 * gamelib.Actuators.Actuator, gamelib.Actuators.SimpleActuators, gamelib.Actuators.AdvancedActuators are now unified into **pygamelib.actuators**.
 * gamelib.Sprites was deprecated in version 1.1.0 in favor of gamelib.Assets.Graphics.Sprites and is now removed (please continue reading).
 * gamelib.Assets is now **pygamelib.assets**.
 * gamelib.Assets.Graphics is now **pygamelib.assets.graphics**.
 * gamelib.Assets.Graphics.Sprites has been renamed to **pygamelib.assets.graphics.Models**.

The gamelib.Utils module is the one that is probably going to require the most attention. It is being exploded and removed.

 * The colored squares and rectangle are now in pygamelib.assets.graphics with the exact same name.
 * The coloring text functions have been moved to a new Text class in pygamelib.base.
 * the get_key() function was moved to **pygamelib.engine.Game**.

Again, all of this is mostly renaming imports.

# Real breaking changes

There are 2 changes that really breaks the compatibility with versions prior to 1.2.0 (therefor requires real changes in the code):

 * BoardItem.size() -> BoardItem.inventory_space(): with the introduction of pygamelib.gfx.core.Sprite and BoardComplexItem we needed to have an actual item's size. Previously size was used to calculate how much space was used in the inventory. The internals are up to date but if you were using the size attribute, you should pay attention to that change.
 * Projectile: *args replaced by callback_parameters. In the Projectile class, the extra parameters passed to the hit_callback were a mess. So it is now using the same formalism than the GenericActionableStructure.

There is also a lot of class variables that were changed into properties. Please read the documentation.
In case it was not clear Sprites (pygamelib.gfx.core.Sprite) are not describing the same thing as before (formerly pygamelib.Assets.Sprites now pygamelib.assets.graphics.Models).

# Examples of migration

A good way of seeing the real impacts is to look at the files before and after:

 * the base game: [before](https://github.com/arnauddupuis/hac-game-lib/blob/master/hgl-base_game.py) and [after](https://github.com/arnauddupuis/pygamelib/blob/master/hgl-base_game.py)
 * or for a much bigger example, have look at suparex [before](https://github.com/arnauddupuis/hac-game-lib/blob/master/examples/suparex/suparex.py) and [after](https://github.com/arnauddupuis/pygamelib/blob/master/examples/suparex/suparex.py).

# Conclusion

In most cases it's an annoying change to make once and that's it.