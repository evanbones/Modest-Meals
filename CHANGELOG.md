# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.9.3] - 2026-12-13

### Fixed

- Empty Cooking Pot recipes no longer show in EMI when a meal's result item is missing.

## [3.9.2] - 2026-12-13

### Fixed

- Crash on launch on Fabric 1.21.1.

## [3.9.1] - 2026-12-10

### Fixed

- Rotten Tomatoes showing an effect when eaten, even though they can only be thrown.
- Foods that cause Hunger showing and applying Drained twice when a food trait also grants Drained.

## [3.9.0] - 2026-12-01

### Added

- Meal ingredients can set a `flavour` that names the dish.

### Changed

- Leek, venison, duck, horse, frog, crab, bat wing, spider leg, arthropod, vegan patty, blindsight tongue, squashberry
  jam, ice cubes, pufferfish and tropical fish dishes are named after themselves.
- Fish other than cod and salmon name dishes after their own species instead of "Cod" or "Salmon".

## [3.8.0] - 2026-11-25

### Added

- Overflowing Bars compatibility:
    - Restored and regenerating hearts show on its single health row
    - Extra stamina stacks onto one row in new colours instead of adding rows.

## [3.7.5] - 2026-11-23

### Fixed

- Drinks say "When Drunk:" above their effects instead of "When Applied:".
- Drinks and other items that have traits but no food values show their traits in the tooltip.

## [3.7.4] - 2026-11-23

### Fixed

- Regain Time and Exhaustion Recharge Time take the same time to refill an empty bar at any stamina capacity, instead of
  longer with more stamina.

## [3.7.3] - 2026-11-23

### Fixed

- Just Enough Effect Descriptions lists foods that cause Hunger under the effect they really give.

## [3.7.2] - 2026-11-22

### Fixed

- No Man's Land pine nuts have their own sandwich, wrap, salad and pie sprites.

## [3.7.1] - 2026-11-21

### Fixed

- Food tooltips show the effect Hunger turns into (Drained or the configured replacement) instead of Hunger when the
  hunger system is disabled.

## [3.7.0] - 2026-11-19

### Changed

- Food buffs last much longer:
    - Bigger stamina bars from food last 5 to 15 minutes, and Speed, Haste, Jump Boost, Night
      Vision, Water Breathing, Dolphin's Grace, Fire Resistance, Glowing, Luck, Invisibility, and cold resistance last
      about four times as long.
    - Strength, Resistance and healing are unchanged.

### Fixed

- Cultural Delights Snags, Hot Dogs and Fish and Chips, and Farmer's Delight Barbecue Sticks heal at least as much as
  their ingredients.
- Recipe viewers no longer show dubious meals made from ingredients the meal can't take.

## [3.6.0] - 2026-11-19

### Added

- Cakes and pies are baked in the Cultural Delights oven when it's installed.
- Instant Health dish effect:
    - Bountiful Fares Elderberries heal you instantly when cooked into a dish (Instant Health II with three of them),
      and Bountiful Fares' Apple Stew and Elderberry Tart heal too.

### Fixed

- Chocolate bars, cooked rice, creamed corn, honeyed apples, and syruped pears can go into dishes again.
- Instant effects on foods (like Instant Health) apply once instead of every tick, and their tooltips no longer show a
  duration.

## [3.5.0] - 2026-11-18

### Added

- Added ParCool integration! (1.21 Neo)
    - Parkour moves take stamina in place of ParCool's own stamina bar, which is hidden.
    - An exhausted player can't start a move that costs stamina, and held moves such as hanging or wall running end
      when the bar runs out.
    - A new ParCool config tab sets the cost of each move: single moves (vault, wall jump, dodge...) take a set amount,
      held moves (hang on, horizontal wall run, slide down...) take stamina every second.
    - ParCool's Inexhaustible effect (Energy Drink) makes parkour free.
- Added a Stamina Costs config section for every stamina cost.
    - New options for how fast sprinting, sprint-swimming, elytra flight and Reliable Gliders gliding drain stamina.
        - 1.0 keeps the old rate, 0.5 drains half as fast.
    - The blocking, parry, combat roll, and hand crank options moved here. Existing configs are unchanged

### Fixed

- Fixed inconsistent vat EMI GUI.

## [3.4.0] - 2026-11-17

### Added

- Added an Exhaustion Cooldown Delay option
    - How long an emptied stamina bar waits before it starts recharging (off by
      default).
- Added a Hide Effect Attribute Stats option (on by default) that removes the exact attribute bonuses, such as from
  Bountiful Fares' Enrichment.

### Changed

- Bountiful Fares food effects such as Enrichment are now listed under "When Eaten" with the rest of a food's effects
  instead of above the health/stamina icons.

## [3.3.2] - 2026-11-15

### Added

- Eating while exhausted now lets you sprint again right away, keeping whatever stamina has recharged.
- Added an Eating Ends Exhaustion option (on by default).

## [3.3.1] - 2026-11-13

### Fixed

- Fixed the stamina bar being too high on Fabric when another mod moves the health and hunger rows, such as Experience
  Obliterator.

## [3.3.0] - 2026-11-13

### Changed

- Holding up a shield now drains stamina without Shield Expansion installed.
    - Shield Expansion is still needed for parries to restore stamina.

### Fixed

- Fixed placed Farmer's Delight pies not giving health or other food traits when eaten on 26.x.

## [3.2.0] - 2026-11-13

### Added

- Added a Regain Time config option, which sets how long stamina takes to refill from empty when not exhausted.
    - Previously this always matched Sprint Duration.
- Added a Blocking Stamina Cost config option, which sets how fast holding up a Shield Expansion shield drains stamina
  compared with sprinting.

### Fixed

- Fixed broken mouse input on 26.3 (@cassiancc).
- Fixed Farmer's Delight's Mutton Wrap recipe disappearing without Cultural Delights installed.
- Fixed wraps being uncraftable without a mod that adds tortillas.
    - Wraps now use bread when no tortillas exist.

## [3.1.1] - 2026-11-11

### Changed

- Reliable Remover compat now requires Reliable Remover 3.9.1 or newer.

### Fixed

- Fixed world creation freezing, and dedicated servers failing to start, when Reliable Remover is installed.

## [3.1.0] - 2026-11-11

### Added

- Cultural Delights compat on Fabric (1.21.1, 26.1, 26.2, and 26.3).
    - Ice cream and ice cream bowls can be made in the Vat, and Cultural Delights foods work as meal ingredients.
    - Vat meals show up in EMI on 1.21.1.
- Reliable Recipe Viewer (RRV) compat on 26.1, 26.2, and 26.3.
    - Crafting table meals show up on both NeoForge and Fabric.
    - Cooking pot meals (Farmer's Delight Refabricated) and Vat meals (Cultural Delights) show up on Fabric.

## [3.0.0] - 2026-11-09

### Added

- Fabric support.
- Support for 26.1, 26.2, and 26.3 on both NeoForge and Fabric.
    - Farmer's Delight Refabricated compat is available on every Fabric version.
    - Farmer's Delight (NeoForge), Cultural Delights, EMI, Thermoo, Cold Sweat, and Shield Expansion compat is only
      available on 1.21.1 for now.
- Stamina bar X and Y offset options in the HUD config.

### Fixed

- Fixed players being disconnected when joining a server with a large amount of food data.
- Food traits for items from mods that aren't installed no longer log errors.

## [2.3.0] - 2026-11-07

### Added

- Effects that foods grant on their own (e.g. golden apple's Regeneration, raw chicken's Hunger) now show up in the food
  editor and can be edited or removed.
- Effect traits now support a chance to apply, shown in tooltips (e.g. "Hunger (00:30) (30% chance)").
- The Health trait's tooltip preview in the food editor now shows its regeneration speed.

### Changed

- Gameplay config options (hunger, health regeneration, stamina, and food effect settings) are now controlled by the
  server.
    - On a server, they show the server's values and are greyed out in the config screen.
- Dedicated servers now reload the config file on `/reload` and send the new values to everyone online.

## [2.2.0] - 2026-11-05

### Added

- Added a config option to allow eating at any time.

### Changed

- Raised the maximum slider for sprint duration/recharge in the in-game config to 10 minutes.

## [2.1.2] - 2026-11-05

### Added

- Added a config option to toggle all food effects.

### Fixed

- Dishes no longer lose their recipe when an override's ingredient tag has no items left after Reliable Remover
  removals.

## [2.1.1] - 2026-11-05

### Fixed

- Fixed ice cream in a bowl having no Vat recipe.

## [2.1.0] - 2026-11-04

### Added

- Added an Elytra Uses Stamina option, off by default.

### Changed

- Whole pies, cakes, pizzas, and Farmer's Delight feasts now show what each slice or serving gives, instead of the
  whole thing.
- Whole rolls now take longer to eat.
- Slices are quicker to eat and milkshakes take as long to eat as Neapolitan's.
- Meals and slices can now have their eating time changed in the food editor.
- Sandwiches and wraps take longer to eat.
- Cut meat and fish from other mods are now worth the same share of the whole as Farmer's Delight's fish slices.
- Horse Steak, Cooked Billhook Bass, Pike, Smoked Ham, Ham, and Perch are worth more.
- Nerfed Cooked Venison, Cooked Hoglin Loin, and Cooked Mint Chops a little.
- Farmer's Delight tomatoes now give Strength in meals, and tomatoes are now as strong as beetroot and onions.
- Lemons, walnuts and cheese wedges from different mods are now worth the same.

### Fixed

- Fixed sprinting on a horse using stamina.

## [2.0.0] - 2026-11-04

### Added

- Added pies and cakes, which work like Farmer's Delight's.
- Added milkshakes, coloured by their flavour.
    - Neapolitan flavours make Neapolitan's own milkshakes.
- Added three-scoop ice cream bowls, made in the Cultural Delights vat.
- Soup, curry, pasta, ramen, salad, jam, and sushi rolls now show their ingredients like sandwiches and wraps do.
- Added meal art for ingredients from Tide, Upgrade Aquatic, Caverns & Chasms, Quark, Onion Onion, Incubation,
  Buzzier Bees, Berry Good, and Abundant Atmosphere.
- Quark Crab legs can now go in rolls.
- Added an Exhaustion Lockout option.
    - Turning it off makes it so running out of stamina only pauses you for the recharge cooldown.

### Changed

- Meals are now named after their main ingredient instead of their effect.
- Eating more slices of the same pie, cake, pizza or roll now adds to the effect's time.
- Ice cream is now called Ice Cream Cone (including Cultural Delights' one) and only has one flavour.
- Rebalanced meals so sandwiches are no longer the best choice for everything.
- Combat effects (Strength, Resistance) get half as much time from filler ingredients, and utility effects (Fire
  Resistance, Water Breathing, Night Vision, etc.) get twice as much.
- Cut meats and fish slices from Farmer's Delight and other mods no longer count as whole cuts in meals.
- Endurance's timer is paused while Nourishment is active.
- Meal recipes now show up in EMI's Crafting, Cooking and Aging categories, rather than in separate Meal categories.
- Sprinting Restriction now also applies when Sprinting Uses Stamina is disabled.
- Fish, fruit and modded raw meats now digest at the same rates as other food.
- Small raw foods like calamari no longer take ages to digest, and neither do a few modded desserts, salads, and soups.
- Tagged more ingredients from Abundant Atmosphere, Berry Good, Bountiful Fares, Create, Infernal
  Expansion, Nirvana, No Man's Land, Onion Onion, and Redomesticate.
- More modded sweets, desserts, and jam exclusions are recognised.

### Fixed

- Fixed temporary health from meals not being granted.
- Fixed bowl meals not giving the bowl back when eaten.

### Removed

- Removed Porridge.

## [1.2.1] - 2026-11-03

### Added

- Added a Sprinting Uses Stamina option.

## [1.2.0] - 2026-11-03

### Changed

- Renamed the Stamina Sprinting option to Enable Stamina, since turning it off disables the whole stamina system.

### Fixed

- Fixed layered meals z-fighting in item frames.
- Items removed with Reliable Remover no longer show up in the food profile editor.

## [1.1.0] - 2026-11-02

### Added

- Added Combat Roll support.
    - Each roll takes stamina, and an exhausted player can't roll.
- Added a Hand Crank Stamina Cost option for Create's hand crank and anything else in the `modest_meals:stamina_cranks`
  tag.

### Fixed

- Fixed cooking pot meals only cooking when their bowl or bottle was already in the container slot.

## [1.0.0] - 2026-11-02

- Initial release.