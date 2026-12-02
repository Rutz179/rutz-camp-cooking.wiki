# 매크로와 API

API는 `game.rutzCooking`입니다(`game.modules.get("rutz-camp-cooking-lite").api`와 같은 객체). init 때 만들어집니다.

## 창
```js
game.rutzCooking.openCamp();       // GM: 야영 시작 (열린 야영이 있으면 그것을 보여 줌)
game.rutzCooking.openPot();        // 요리 창 (GM: 냄비 단계로 야영 시작)
game.rutzCooking.openRecipes();    // 요리 목록 (GM)
game.rutzCooking.openLarder();     // 재료 (GM)
```
`openCamp({ actors, region })` — 야영할 사람(액터나 id)과 지역 키: `forest`, `plains`, `mountain`, `coast`, `sea`, `swamp`, `desert`, `underground`, `city`.

## 야영
```js
game.rutzCooking.camp();                      // 열린 야영의 상태, 없으면 null
await game.rutzCooking.endCamp();             // GM: 야영 없애기
```

## 재료
```js
await game.rutzCooking.give(actor, "trout", 2);   // 목록의 재료 주기
game.rutzCooking.ingredientOf(item);              // { key, cats, quality, meal, … } 또는 null
Object.keys(game.rutzCooking.catalog);            // 모든 재료 키
game.rutzCooking.ingredientsFor("forest");        // 그 지역에서 나는 재료 키
await game.rutzCooking.buildCompendium();         // GM: 월드 컴펜디움
```

## 훅
접속한 GM의 클라이언트에서:
- `rutzCampCooking.dinner` — 요리가 나왔을 때
- `rutzCampCooking.noCook` — GM이 *요리 안 함*을 골랐을 때
- `rutzCampCooking.end` — `{ camp, finished }`; **밤 보내기** 뒤면 `finished`가 true
- `rutzCampCookingReady` — API 준비 완료 (모든 클라이언트)
