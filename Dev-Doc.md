# Overview
The app is centered around two pages (`HomePage` and `RecipesPage`) separated by a `Sidebar`. The main pages are in a `HorizontalPager`, and the `RecipesPage` contains a `VerticalPager`.
At first the `HorizontalPager` is deactivated, the `Sidebar` isn't visible, and each sake vibrates the phone. This is managed with the `AdvancementState`. Like this state, all the other states have straightforward names, and they're all managed in the `GameplayViewModel`. The `MainViewModel` on the other hand is used to store the currently selected recipe or upgrade.

# Important classes
## Recipe
A recipe is the main way to get a passive income.

Attributes
| Type			 | Name		     | Purpose |
| :--------------------: | :---------------: | :-----: |
| Int (@DrawableRes)	 | `imageResourceId` | Image of the recipe |
| Int (@StringRes)	 | `name`	     | Name of the upgrade |
| Int			 | `id`		     | Id of the upgrade |
| ScalingInt		 | `generating`	     | The base amount to generate |
| ScalingCost		 | `cost`	     | See `ScalingCost` |
| MutableList\<Upgrade\> | `upgrades`	     | List of upgrades of the recipe |
| Boolean		 | `isDiscovered`    | Wether the recipe has been discovered or not |

The cost isn't necessary as there is a system to calculate it based on the id.

## ScalingCost
Attributes
| Type	     | Name	       | Purpose |
| :--------: | :-------------: | :-----: |
| ScalingInt | `basePrice`     | Base price |
| Double     | `scalingFactor` | Used because of the non-linear way the cost increases |

Member Functions
| ReturnType | Name	   | Purpose |
| :--------: | :---------: | :-----: |
| ScalingInt | GetCost	   | Returns the current cost |
| ScalingInt | GetNextCost | Returns the calculated cost of current + amount to buy |

## ScalingInt
Wrapper for BigDecimal with some added functions.

Important Member Functions
| ReturnType | Name	     | Purpose |
| :--------: | :-----------: | :-----: |
| String     | ValueAsString | Converts the ScalingInt to a string that only shows the most important digits (e.g 2k for 2000). It can also hide or not the floating point part of the number (e.g 2.1k), and add precision (e.g 2.111k) |
| Int	     | shiftNumber   | Returns a whole shifted number that clips the current number to it's highest 10^{3k} power (e.g 15 135 -> 15, 123 456 -> 123) |

Important functions
| ReturnType | Name	     | Purpose |
| :--------: | :-----------: | :-----: |
| String     | conwayGuyName | Uses the [Conway-Guy](https://en.wikipedia.org/wiki/)

Names_of_large_numbers#Extensions_of_the_standard_dictionary_numbers) naming scheme for arbitrarily big number names |

## Upgrade
Attributes
| Type		     | Name	     | Purpose |
| :----------------: | :-----------: | :-----: |
| Int (@StringRes)   | `name`	     | Name of the upgrade |
| Int (@StringRes)   | `description` | Description of the upgrade |
| Int (@DrawableRes) | `image`	     | Image of the upgrade |
| Int		     | `id`	     | Id of the upgrade |
| Array\<Int\>	     | `actions`     | Indices of the desired actions stored in `availableActions` |
| Array\<String\>    | `type`	     | Types of the desired actions stored in `availableActions` |
| Array\<Float\>     | `x`	     | Values to give to the actions |
| Int?		     | `recipeB_ID`  | Optional id to a recipe, more info in the relevant functions |
| ScalingCost	     | `cost`	     | ScalingCost of the upgrade |
| Int		     | `level`	     | Current of the upgrade |
| Map\<String, Array\<Pair\<KFunction2\<ScalingInt, Float, ScalingInt\>, KFunction2\<Int, Long, Float\>\>\>\> | `availableActions` | Map associating the `type` to an array of pairs with Kotlin's equivalent of function pointers. First is a `ScalingInt` operator taking a `float` and returning a `ScalingInt`; Second is one of the class' private functions or actions |

Member Functions
| ReturnType | Name		    | Purpose |
| :--------: | :------------------: | :-----: |
| Unit	     | `SetRelative`	    | Sets the `recipeB_ID` attribute |
| Unit	     | `setBaseCost`	    | Sets the `baseCost` part of the `cost` attribute |
| ScalingInt | `doAllActionsOfType` | Takes a `ScalingInt`, and applies to it all the upgrade's actions of a given type |
| ScalingInt | `GetNextCost`	    | See the `ScalingCost` member function of the same name |
| Float	     | `bARawCpsIncreaseByNumberOfOtherBuildings` | Used to add `x * amount * level` to the recipe's  output. Where amount is the amount of other recipes owned. To use this, set `recipeB_ID` to the recipe that owns the upgrade |
| Float	     | `bARawEffectiveness` | Same as `timesX` |
| Float	     | `timesX`		    | Used to multiply the output of the recipe by `x * level` |
| Float	     | `bACpsPortionIncreaseByNumberOfBB` | Used to multiply the output of the recipe proportionally to the amount of an other recipe owned. To use this set `recipeB_ID` to the other recipe, and set `x` as a number between 0 and 1 |
| Float	     | `decrease`	    | Used to decrease the cost of a recipe |
| Float	     | `increase`	    | Used to increase the cost of a recipe, or increase the value of the shake |
| String     | `getDynamicDescription` | Can dynamically include another recipe's name in the description |

# States
## Advancement State
Attributes
| Type		     | Name	     | Purpose |
| :----------------: | :-----------: | :-----: |
| Map<String, Boolean>   | `map`	     | Contains custom keys absent, true or false to track global progress |

## Money State
Attributes
| Type		     | Name	     | Purpose |
| :----------------: | :-----------: | :-----: |
| ScalingInt   | `current` | Current money |
| ScalingInt   | `previous` | Money before the increment, to animate properly the incrementation |
| ScalingInt   | `perSecond` | How much money you are generating per cycle |
| ScalingInt   | `perShake` | How much money you are generating per shake |

## Recipe State
Attributes
| Type		     | Name	     | Purpose |
| :----------------: | :-----------: | :-----: |
| Map<Int, Long>   | `map`	     | Contains for eache recipe ID the amount owned, as a Long |
| Int   | `mountDiscovered` | How many recipes you have discovered currently, you discover them as you get closer to being able to buy them |

## Upgrade State
Attributes
| Type		     | Name	     | Purpose |
| :----------------: | :-----------: | :-----: |
| Map<Pair<Int, Int>, Int> | `map' | Contains how many of an upgrade on a key : ID of a recipe, local ID of the upgrade you currently have|