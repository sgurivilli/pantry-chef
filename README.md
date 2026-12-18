<p align="center"><img src="screenshots/icon.png" width="96" alt="Pantry Chef app icon"></p>
<h1 align="center">Pantry Chef</h1>
<p align="center"><b>Cook what you have. Waste less. Shop smarter.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Pantry Chef screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Pantry Chef screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Pantry Chef screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Pantry Chef screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Pantry Chef screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Pantry Chef screen 6"></p>

## About

Pantry Chef starts from what you already have. Add the food in your kitchen, with a use-by date for anything fresh, and every recipe is scored by how ready you are to cook it, with the ones that use up expiring food shown first.

Open a recipe to see a beautiful illustration, scale the servings, check off what you have, and follow the steps. Tap “I cooked this” and the perishables you used leave your pantry. Plan the week with one tap, send every missing ingredient to your shopping list, and move what you bought straight back into the pantry.

The home screen has a 3D pot simmering with ingredients.

## Features

- Recipes ranked by what’s in your pantry
- Use-soon alerts for expiring food
- Illustrated recipes with scalable servings
- “I cooked this” updates your pantry
- One-tap weekly meal plan
- Smart shopping list that restocks the pantry
- Live 3D cooking pot

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/pantry-chef/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/pantry-chef.git
cd pantry-chef
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.pantrychef` |
| Category keywords | recipes, meal planner, pantry, food waste, shopping list, cooking |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
