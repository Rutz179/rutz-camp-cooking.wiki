# Macros & API

The API is `game.rutzCooking` (the same object as `game.modules.get("rutz-camp-cooking-lite").api`), set at init.

## Windows
```js
game.rutzCooking.openCamp();       // GM: start a camp (or show the running one)
game.rutzCooking.openPot();        // the cooking window (GM: starts a camp at the pot)
game.rutzCooking.openRecipes();    // the dish list (GM)
game.rutzCooking.openLarder();     // the ingredients (GM)
```
`openCamp({ actors, region })` — who camps (actors or ids) and the region key: `forest`, `plains`, `mountain`, `coast`, `sea`, `swamp`, `desert`, `underground`, `city`.

## The camp
```js
game.rutzCooking.camp();                      // the running camp's state, or null
await game.rutzCooking.endCamp();             // GM: drop it
```

## Ingredients
```js
await game.rutzCooking.give(actor, "trout", 2);   // give a catalog ingredient
game.rutzCooking.ingredientOf(item);              // { key, cats, quality, meal, … } or null
Object.keys(game.rutzCooking.catalog);            // every ingredient key
game.rutzCooking.ingredientsFor("forest");        // keys found in a region
await game.rutzCooking.buildCompendium();         // GM: the world compendium
```

## Hooks
On the active GM's client:
- `rutzCampCooking.dinner` — a dish was served
- `rutzCampCooking.noCook` — the GM chose *Don't cook*
- `rutzCampCooking.end` — `{ camp, finished }`; `finished` is true after **Pass the night**
- `rutzCampCookingReady` — the API is ready (every client)
