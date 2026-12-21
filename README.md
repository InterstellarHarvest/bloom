# Strange Bloom · Unknown Soils

**Evolve one plant. Survive a strange world. Make it bloom.**

You land on an unknown planet with a single pioneer plant. Here the ground is frozen solid. Over there it's parched,
salty or scorched by radiation. Your job is to read the land, evolve a plant that can live on it, or reshape the sky itself, and spread
until most of the world is alive at once.

Strange Bloom is a strategy game about adaptation that you play in your browser, in the spirit of *Plague Inc.*, except
you're the one bringing a planet to life. There's nothing to install and no account to make.

---

## Choose your plant

Choose **Expedition** on the title screen and you first pick your pioneer: four genuinely different plant species, each with its own body,
strengths and weaknesses.

- **Organic Hybrid**: the balanced generalist. A good first expedition.
- **Cinder Rosette**: built for dry, hot ground.
- **Woolly Candle**: built for the cold, and tougher under radiation than it looks.
- **Reed Spire**: built for wet, flooded and salty ground.

None of them is the "easy" one. A specialist thrives where it fits and struggles where it doesn't.

## Choose your world


Then comes the **Destination Survey**: a sector of nine planets, each one a real globe you can spin and
study before you commit. They're sorted by how much of the land *your* plant could live on the moment it lands:

- **Favorable**: broad footholds on arrival.
- **Precarious**: refuges beside hostile ground.
- **Extreme**: little land you can live on at first. Every inch is earned.

That choice *is* the difficulty: there's no separate easy / normal / hard setting.

Each world is generated fresh and **proven winnable before it's offered**. Pick one and you descend through the clouds onto
exactly the planet you chose. Don't like this sector? Scan a new one.

| | The problem to solve |
|---|---|
| **Ocean Archipelago** | No single island is big enough to win, so your plant has to learn to cross open water. |
| **Desert World** | Water. Wet basins are your refuges, so either evolve to live dry or make it rain. |
| **Frozen World** | Cold. Geothermal pockets keep you alive. Evolve for the ice, or warm the whole sky and risk cooking your refuges. |

## Read the land


Every region on the map tells you whether your plant can live there, and if it can't, **exactly why**. Each region is graded on
four conditions:

**Temperature · Water · Soil · Hazard**

The worst of the four is the region's **limiting factor**: *too cold*, *too dry*, *too salty*. Find it and fix it, and the region
opens up. Your plant spreads on its own into any ground it can survive. Living colonies earn **Biomass**, the energy you spend on
everything else.

## Change the plant, or change the planet


Biomass buys three kinds of upgrade:

- **Adapt** changes *your plant*, everywhere it grows: Cold Tolerance, Drought Adaptation, Salt Handling, Radiation Shielding and
  more. You can see the plant itself change as it evolves.
- **Spread** changes *how it travels*: more seeds, faster growth, the ability to cross water.
- **Terraform** changes *the planet*: warm or cool the sky, add or remove rain. One purchase reshapes every region at once,
  including the ones that were already working for you.


You can also steer individual colonies: pick what each one focuses on, or spend Biomass to strengthen one for good.

Every choice is a tradeoff. Your plant only has so much room for temperature tolerance, so deep cold tolerance leaves none for heat.
Warming a frozen world might open the ice fields and scorch your geothermal refuges. Hover over any upgrade to preview what it
will do, region by region, before you spend anything.

## You don't need every region

You win by keeping **70% of the planet's land alive at the same time**. Some regions are meant to be given up. Winning is
about finding a strategy that suits *this* planet, not buying every upgrade. When you bloom, your **Field Journal** explains why your
strategy worked and which regions you gave up for it. Then you can keep growing toward 100%, play the same planet again with a
different plan, or set out for a new world.

## Challenges

Choose **Challenges** for six authored situations, each played on one hand-checked planet: survive an atmosphere that is
thinning away (**Dying World**), out-compete native vegetation (**Native Competition**), Terraform a climate that swings
when you push it too fast (**Volatile Climate**), or take on **Low Tide**, **Oasis Line** and **Thin Air**, which hand you a particular plant and a
particular kind of world. In Thin Air, blooming early isn't enough: you have to hold on until the atmosphere has finished
changing. Every Challenge planet has been proven winnable before it ships, and you can retry the same planet as often as you like.

## New to the game?

Choose **Training** on the title screen. It's about five minutes on a gentle practice world: thirteen short guided lessons that
walk you through spreading, collecting Biomass, finding a limiting factor, adapting, terraforming and reading a tradeoff.
You learn by playing, not by reading.

## Learn real science by playing

Strange Bloom was designed alongside middle-school life and earth science. The ideas aren't taught in pop-ups. They're the
rules you need to win:

- **Adaptation and tolerance ranges**: organisms survive where conditions fall inside what they can tolerate.
- **Limiting factors**: growth is held back by the single condition furthest out of range.
- **Tradeoffs**: specializing for one environment costs you in another.
- **Dispersal**: how seeds reach new ground, and why water is a barrier.
- **Planetary feedback**: life changes the atmosphere, and the atmosphere changes where life can grow.

When you win, you should be able to say: *I understood this planet, built the right plant for it, and made it bloom.*

---

## Play it

**On your computer:** download the repository (**Code → Download ZIP**, then unzip it) or clone it, and **double-click
`index.html`**. That's it: no installation, no server, no internet connection needed.

**Online:** **<https://interstellarharvest.github.io/bloom/>**.

Then choose **Expedition**, **Challenges** or **Training**. The whole game runs in that one page.

**Good to know:**

- Made for desktop and laptop browsers: Chrome, Edge and other Chromium-based browsers, and Firefox. Safari hasn't been tested itself and isn't officially supported: the whole game does run in a WebKit test build (the engine behind Safari), but that isn't a promise.
- Gameplay needs a window at least 1024 pixels wide. The menus also work on a phone, but the game itself doesn't.
- There's no sound, no difficulty setting and no unlocks or scores. Runs aren't saved: a reload returns to the title.

## What's in this repository

Only what the game needs to run:

- `index.html`: the game. Open it.
- `content/`, `planets/`, `resources/`: the game's code, data and art.
- `dist/portable/`: a prebuilt copy of the game's modules, so a double-clicked `index.html` works without a server.
- `tools/build-pages-site.mjs` and `.github/workflows/pages.yml`: publish the game to GitHub Pages on every push to `main`.

To run it from a local server instead of double-clicking, from the repository root:

```sh
python3 -m http.server 8767        # then open http://localhost:8767/
```

Development tooling, design documents and test suites were removed on 2026-12-20. They are still in the git history before that date.
