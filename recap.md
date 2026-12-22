# Pumpkin — Eight Months of Development

Production script — March–December 2026

Bracketed cues guide the voice performance. Italic editing directions, on-screen text, and PR references are not spoken. Chapter headings are for navigation only.

## The Hook

*→ The video opens with someone launching Pumpkin. We briefly focus on the console, highlighting the server starting in just 5 ms.*

*→ Smash cut to three friends starting a fresh Minecraft world.*

*→ A montage captures the early stages of survival: building houses, planting crops, leading cows into pens, upgrading equipment, and constructing a Nether portal.*

*→ The cuts become increasingly rapid as the players fight Blazes in a Nether fortress, barter with Piglins for Ender Pearls, and finally place the last Eye of Ender into the portal frame.*

**On-screen pop-up: Full Mob Parity**

*→ The End portal activates. Smash cut to the Ender Dragon roaring, bringing the survival montage to a dramatic close.*

*→ Cut to a fully functioning iron farm.*

**On-screen pop-up: Redstone Parity (WIP)**

*→ The music softens as the narration begins.*

*\[ecstatic\]* Good news, everyone! *\[short pause\]* *\[sheepishly\]* So... about that delay. *\[chuckles\]*

*\[reflective\]* It's been eight months since our last update. *\[dryly\]* Which, as it turns out, is quite a long time to leave a community full of developers unsupervised.

*→ Cut to a redstone-powered sheep ramming machine.*

*\[enthusiastically\]* Let's take a look at what our team and community have been up to!

*\[conversational\]* When we last left Pumpkin in March, Minecraft 26.1 was being ported, the WASM plugin API was growing, and work had begun on the Pumpkin Marketplace.

*→ Show relevant gameplay, development footage, and Marketplace previews.*

*\[playfully\]* As for the game itself, we had desert pyramids to explore, dripstone to avoid, and potions to brew.

*\[proudly\]* We even made equipment break properly! *\[short pause\]* *\[deadpan\]* Excellent news for everyone... except the person using it.

*→ Show a player discovering diamonds, only for their iron pickaxe to break immediately before they can mine them. Briefly linger on the player's reaction.*

*\[upbeat\]* Meanwhile, Redstone and the End received some much-needed fixes.

*PR references: (#1815, \#1824, \#1708, \#1670, \#1848, \#1812, \#1855)*

*\[impressed\]* All of that amounted to 48 pull requests. *\[emphatically\]* In just three weeks.

*\[mischievously\]* And because March apparently hadn't had enough features yet... *\[energetic\]* we squeezed in a few more before the month was over.

## March — Where We Left Off

*Footage: Fly toward a stronghold. Cut to chunk generation and a performance graph.*

*\[wryly\]* Now, getting a stronghold to generate is one thing. Getting the server to stop generating one is quite another. *\[matter-of-factly\]* AndreSugu resolved world generation deadlocks, optimized structure references and added a global stronghold cache. ChocoDev11 also stopped Pumpkin from randomly ticking blocks that don't need to be ticked.

*PR references: (#1888, \#1856)*

*\[upbeat\]* RoosterBooster007 added disk features to world generation, GreenedDev brought us weeping vines, and thanks to Mrpupsik228, landing with an Elytra became a little less complicated. The End portal and its island setup got more fixes, while the WASM player API and command system continued to expand.

*PR references: (#1879, \#1892, \#1928, \#1945, \#1921, \#1924)*

*\[intrigued\]* With the groundwork in place, April brought us quite a lot more things to bump into.

## April — Filling Out the World

*Footage: A player flies through a basalt delta, past icebergs and ice spikes, and into a jungle temple. The sequence ends at the outer End islands.*

*\[brightly\]* RoosterBooster007 spent much of April giving the world some scenery: basalt columns and pillars, forest rocks, snow and ice, ice spikes and icebergs. *\[thoughtfully\]* And if the Nether looked a little peculiar before, its noise sampling got a fix too.

*PR references: (#1882, \#1884, \#1885, \#1886, \#1887, \#1890, \#1982, \#1983)*

*\[curiously\]* Out in the End, things were looking a little less empty, with chorus plants and small End islands. Meanwhile, GreenedDev gave jungle explorers an actual temple to get lost in.

*PR references: (#2021, \#2023, \#2054)*

*Footage: Fire a bow, then fight a Shulker and step on a big dripleaf.*

*\[excited\]* We finally had bows and arrows, courtesy of RoosterBooster007! *\[playfully\]* And Shulkers, in case you needed something to shoot at. GreenedDev added cactus flowers, golden dandelions, twisting vines and both varieties of dripleaf. *\[short pause\]* Mind your step.

*PR references: (#1594, \#2061, \#1954, \#1964, \#1894, \#2007, \#2009)*

*Footage: Several mobs pathfind around a maze; overlay measured before-and-after data if available.*

*\[thoughtful\]* Of course, the more creatures we add that wander around, the more work the server has to do figuring out where they should go. *\[impressed\]* WhiteProject1's pathfinding optimization reported a reduction of around 70 to 85 percent in pathfinding CPU usage.

*PR references: (#1794)*

**On-screen pop-up: Pathfinding CPU usage: reported 70–85% reduction**

*\[matter-of-factly\]* GreenedDev also reduced asynchronous calls in our blocks, and Laptop59 gave us crash reports and graceful shutdowns. *\[dryly\]* If the server does decide to take a break, at least it can tell us why.

*PR references: (#2018, \#1790, \#2035)*

*\[upbeat\]* The plugin API gained more player functions and permission controls, the command system expanded, and QuantumSegfault updated Bedrock support to 26.10. *\[amused\]* Not bad for a month that started with a pile of rocks.

*PR references: (#1988, \#2059, \#2046, \#1925, \#1967, \#1968, \#1971, \#2067)*

*Transition: Cut from a player leaving the End to an unopened chest in a newly generated structure.*

## May — Making Exploring Worthwhile

*Footage: A player enters a desert pyramid, opens a chest, then explores a coral reef, mangrove swamp and amethyst geode.*

*\[curiously\]* But now that we had all these lovely places to explore, there was the small matter of why you'd bother going there. *\[brightly\]* In May, RoosterBooster007 added chest loot tables. You could finally go to the trouble of finding a structure and actually leave with something.

*PR references: (#2084)*

*\[warmly\]* The world picked up a few more details, too. AurelienFT added mangrove roots and vines on leaves, while GreenedDev implemented amethyst blocks and coral plants and fans. *\[playfully\]* A particularly good month for anyone who finds the bottom of the ocean more interesting than their own base.

*PR references: (#2137, \#2136, \#2145, \#2025)*

*Footage: A sticky piston moves a slime-block assembly and pushes a player. Cut to a Java and Bedrock player standing together.*

*\[energetic\]* Back on dry land, AurelienFT improved sticky pistons and added vanilla-style entity pushing. *\[mischievously\]* So now your contraption can move not only blocks, but unsuspecting players as well.

*PR references: (#2142, \#2172)*

*\[conversational\]* For our Bedrock friends, Snowiiii added command suggestions, and QuantumSegfault implemented network NBT support. On the Java side, ChocoDev11 and NicolaiVdS worked on remapping sounds, items, blocks and entity metadata between client versions. *\[dryly\]* Apparently, agreeing on what a block is called is a whole project in itself.

*PR references: (#2096, \#2148, \#2103, \#2185)*

*Footage: A custom plugin makes a simple HTTP request to a controlled test endpoint; show a custom player skin and server tick event.*

*\[upbeat\]* Plugin developers had plenty to get stuck into as well. QuantumSegfault integrated WASI HTTP and enabled WasmGC. Samolego made it possible to change player skin properties, and topi-banana added events for both the start and end of a server tick.

*PR references: (#2128, \#2131, \#2130, \#2099, \#2100)*

*\[intrigued\]* And in June, our attention turned to those little boxes Minecraft likes to put in the corner of your screen.

## June — Giving Survival a Sense of Progress

*Footage: A player opens the advancement screen, completes an objective and returns after reconnecting. Show the tree and recorded progress.*

*\[excited\]* Advancements! *\[short pause\]* Or rather, all the work that happens before you get a little notification telling you you've punched a tree. *\[explaining\]* Aure31 built the foundations: data generation, saving and loading, progress tracking, the advancement tree layout and the advancement command.

*PR references: (#2236, \#2251, \#2257, \#2261, \#2256, \#2282, \#2304)*

**On-screen pop-up: Advancement System — Foundations**

*\[quietly\]* The proper vanilla triggers weren't all there yet. Keep that in mind. We'll be coming back to those in October.

*Footage: Generated fossil, opening a naturally generated chest, using an Ender Pearl, leaving and rejoining a world with a dropped item.*

*\[brightly\]* ZlordHUN added fossils, AurelienFT made generated chests openable, and gloryrunner improved Ender Pearl logic and cooldowns. CompileRider also made dropped items survive reconnects. *\[relieved\]* A welcome improvement for those of us who've ever thrown something on the ground and immediately regretted it.

*PR references: (#2319, \#2187, \#2189, \#1987)*

*\[thoughtful\]* Behind the scenes, GreenedDev limited certain packets to players actually tracking the relevant chunk, ChocoDev11 updated our world generation benchmark, and QuantumSegfault laid the first pieces of the Bedrock inventory system. *\[building anticipation\]* And with more of survival taking shape, July gave us some rather ambitious places to explore.

*PR references: (#2241, \#2216, \#2215)*

*Transition: Camera descends into a deep dark cave as the music changes.*

## July — Bigger Worlds, Less Work

*Footage: Reveal an ancient city, cut to a pillager outpost, then slowly approach a woodland mansion.*

*\[dramatically\]* In July, ZlordHUN made exploration considerably more dangerous. Ancient cities, pillager outposts and woodland mansions all made their way into Pumpkin. *\[lightly\]* And if you'd rather hide underground, ChocoDev11 improved cave carving and surface material sampling.

*PR references: (#2329, \#2470, \#2654, \#2242)*

*\[thoughtfully\]* The trouble with adding more world is that someone has to do the work of keeping it running. *\[deadpan\]* Ideally, not all of it at once.

*Footage: A wide view of loaded terrain with an active-chunk overlay; show a farm inside an active chunk, then a distant unloaded area. Follow with a real generation benchmark if recorded.*

*\[explaining\]* TheDarkSword limited entity and block entity ticking to active chunks instead of having the server look through everything. He also sped up world generation by improving structure starts and the lighting engine. *\[amused\]* In other words, a sheep several chunks away can be left to its own devices.

*PR references: (#2341, \#2340, \#2335)*

*\[upbeat\]* JamieLittle16 improved how we build chunk palettes. And if you'd rather see what the server is doing than take our word for it, Andbix45 implemented the F3 plus 2 tick debug chart.

*PR references: (#2492, \#2636)*

**On-screen pop-up: Active-Chunk Ticking**

*Footage: Ride through a bubble column, use a dispenser, enchant a tool and show naturally equipped mobs.*

*\[playfully\]* HookWoods gave us bubble columns, BouncingElf10 expanded dispenser behavior, and JamieLittle16 added a data-driven system for equipping mobs. Yhypno also fixed enchantment offers and lapis validation. *\[wryly\]* So the enchanting table behaves a little more like the mysterious piece of furniture we're used to.

*PR references: (#2633, \#2495, \#2454, \#2374)*

*\[satisfied\]* More to explore, less unnecessary work for the server. *\[mischievously\]* And by August, we finally had someone to sell all that stuff to.

## August — Villages and Two Editions, One Server

*Footage: Approach a village, watch villagers at work, open a trading screen, trade for an item, then cut to a mineshaft, ocean monument and End city.*

*\[excited\]* Villagers! *\[short pause\]* They weren't much use as shopkeepers without trades, but ZlordHUN implemented villager trading and professions in August. *\[pleased\]* And so the humble emerald finally had a proper job to do.

*PR references: (#2408)*

**On-screen pop-up: Villager Trading & Professions**

*\[animated\]* Apparently, giving villagers jobs wasn't enough. ZlordHUN also added End cities, mineshafts, ocean monuments and four more minecart variants: chest, furnace, hopper and TNT. *\[deadpan\]* Perhaps not the best option for transporting your villagers, that last one.

*PR references: (#2761, \#2740, \#2737, \#2376)*

*Footage: Show a Java client and a Bedrock client connecting to the same Pumpkin server. Both players place blocks, open a chest and exchange items. Cut to Bedrock with Vibrant Visuals.*

*\[enthusiastically\]* August was also a big month for Bedrock. ZlordHUN updated support to 1.26.40, added NetherNet transport and support for Vibrant Visuals. *\[building excitement\]* Crafting, block breaking, inventories and player positions all got fixes. And, rather importantly, Java and Bedrock players could join the same server together.

*PR references: (#2797, \#2888, \#2859, \#2915, \#2889, \#2844, \#2962)*

**On-screen pop-up: Java + Bedrock Cross-Play**

*\[impressed\]* While two editions were learning to get along, BjornTheProgrammer reported chunk generation running roughly 1.27 times as fast. *\[explaining\]* BryanFRD batched entity ticks, and MegalithOfficial moved packet and chunk CPU work away from asynchronous workers.

*PR references: (#2847, \#3008, \#3171)*

*Footage: Item frame attached to a comparator circuit, a lectern powering redstone, then a crop being fertilized.*

*\[playfully\]* Item frames gained comparator output, lecterns gained interactions and redstone signals, and bone meal gained interactions of its own. It's becoming increasingly difficult to put a block down without discovering it does something.

*PR references: (#2461, \#2759, \#2873)*

*\[reflective\]* QuantumSegfault also started working on inter-plugin communication. By this point, things were beginning to look familiar. *\[curiously\]* But did they behave familiarly too?

*PR references: (#2788)*

## September — Getting the Details Right

*Footage: Switch between Pumpkin and Vanilla in the same survival situations: hunger, saplings, a zombie villager being cured, mob collisions and a campfire.*

*\[conversational\]* September was all about those little differences. TheDarkSword revisited mob AI goals and the hunger system. RoosterBooster007 added mob collisions and pushing, ydw1904 implemented curing zombie villagers, and MegalithOfficial added sapling growth and improved leaf decay drops.

*PR references: (#3095, \#3134, \#3180, \#3226, \#3248)*

*\[brightly\]* JamieLittle16 made it possible to cook food on campfires, MegalithOfficial brought spear combat, and BouncingElf10 made Shulker boxes keep their contents when broken and placed. *\[dryly\]* Which is rather the point of a Shulker box.

*PR references: (#2488, \#3191, \#3451)*

*Footage: Run a GameTest structure, show a test passing, and compare generated terrain on both servers.*

*\[energetic\]* MidnightDoes ported Pumpkin to Minecraft 26.3, ZlordHUN updated Bedrock to 26.51, and KairuDeibisu introduced something especially useful for parity: the GameTest framework, complete with a runner and in-game commands.

*PR references: (#3495, \#3472, \#3091)*

**On-screen pop-up: Minecraft 26.3 • GameTest Framework**

*\[playfully\]* So instead of punching a block, looking at it and saying... *\[hesitantly\]* well, that seems about right... *\[confidently\]* we can write a test that checks the same behavior again and again.

*\[matter-of-factly\]* MegalithOfficial ported parts of the 26.3 density and noise sampling system and reduced per-tick chunk work. Phoenixxo introduced global domain scheduling, and zinedinp aligned our Java network flush with the vanilla 20 TPS cadence.

*PR references: (#3195, \#3199, \#3208, \#3213, \#3176, \#3453, \#3249)*

*\[intrigued\]* Wiflow introduced the vanilla brain framework, which the mobs would be needing quite a lot over the next couple of months. QuantumSegfault also began work on version 0.2 of the plugin API. *\[short pause\]* But first, a little unfinished business.

*PR references: (#3490, \#3766)*

## October — From Foundations to Systems

*Footage: A player earns an advancement through a real gameplay action, then enables a data pack and tests a changed recipe or loot table.*

*\[curiously\]* Remember those advancements we started back in June? *\[short pause\]* No? *\[chuckles\]* That's alright. It's been a few minutes. *\[upbeat\]* In October, Snowiiii implemented criteria triggers with loot predicate evaluation, bringing more of the actual gameplay into our advancement system.

*PR references: (#4369)*

*\[explaining\]* He also implemented dynamic registries with runtime data pack loaders. Rather useful in a game where so much of the behavior we're trying to replicate is defined by data.

*PR references: (#4370)*

**On-screen pop-up: Advancement Criteria & Runtime Data Pack Loading**

*Footage: Compare region saves or chunk generation using an actual recorded benchmark.*

*\[impressed\]* MegalithOfficial gave world saving some attention, keeping region files open and only writing chunks that have changed. He also reported cutting chunk generation CPU usage by about a quarter.

*PR references: (#4062, \#4401)*

*\[thoughtfully\]* Zinedinp moved stronghold ring calculations into the background at startup and separated the server lifecycle from the process, making Pumpkin easier to embed.

*PR references: (#3764, \#3771)*

*Footage: An Allay gathers items and dances, followed by underwater shots of cod, salmon, pufferfish and tropical fish.*

*\[cheerfully\]* And now for something a little less technical! MegalithOfficial got Allays collecting items, delivering them and dancing. *\[amused\]* Considerably more than a blue flying inventory. He also worked on parity for cod, salmon, pufferfish and tropical fish.

*PR references: (#4174, \#4284, \#4291, \#4302, \#4303)*

*\[matter-of-factly\]* On the Bedrock side, Snowiiii brought inventory transactions, combat and player movement closer to parity, updated support to 1.26.60 and moved ping handling to NetherNet.

*PR references: (#4397, \#4407, \#4427)*

*\[conversational\]* Phoenixxo continued working on the asynchronous version 0.2 plugin API. *\[building anticipation\]* But our little blue friends offered a hint of what was coming in November.

*PR references: (#3713, \#3852, \#4098)*

*Transition: Match cut from the Allay to a bee leaving its nest, then to a village full of animals.*

## November — Bringing the Mobs to Life

*Footage: A bee enters a hive, a copper golem transports an item, a sniffer searches the ground, an axolotl swims and a panda performs its behaviors. Use close-up demonstrations instead of only a lineup of mobs.*

*\[curiously\]* It turns out spawning a bee is the easy part. *\[short pause\]* *\[dryly\]* Convincing it to be a bee is where things get complicated. *\[enthusiastically\]* And in November, Pumpkin's contributors took on an entire menagerie of those problems.

*\[animated\]* MegalithOfficial worked on bees and hive occupancy, copper golems transporting items, and parity for pigs, spiders and cave spiders. AdmerPRO was busy getting bats, endermites, Endermen and snow golems up to scratch.

*PR references: (#4616, \#4663, \#4683, \#4682, \#4304, \#4481, \#4490, \#4578)*

*\[upbeat\]* Brkerg worked on axolotls and pandas, ydw1904 on parrots, and The-Hypnos on cats. Royvortex implemented behavior for sniffers, striders and happy ghasts, while WooChuck-dev worked on armadillos and polar bears. *\[incredulous\]* We're beginning to suspect there might be quite a lot of animals in Minecraft.

*PR references: (#4502, \#4482, \#4486, \#4493, \#4652, \#4706, \#4655, \#4661, \#4594)*

**On-screen pop-up: Vanilla Mob Behavior**

*\[amused\]* By the end of November, Blazes, ocelots, drowned, nautiluses and zombie nautiluses had all received further parity work. Never let it be said that our contributors aren't equal-opportunity mob enthusiasts.

*PR references: (#4562, \#4684, \#4789)*

*Footage: A working railway, a hopper-based storage system and a real profiler capture.*

*\[conversational\]* Away from the petting zoo, zinedinp continued fixing minecart behavior, hopper transfers and dropped-item stacking. JamieLittle16 improved encrypted writes and switched Java compression to zlib-rs, while paddor optimized more of the world generation and compression pipeline.

*PR references: (#4698, \#4742, \#4054, \#2482, \#2489, \#4617, \#4618, \#4621, \#4627)*

*\[thoughtful\]* Phoenixxo added the version 0.2 guest SDK and borrowed resources for events, QuantumSegfault redesigned the event API, and KairuDeibisu kept improving GameTest. *\[anticipatory\]* All of this work was about to come in rather handy.

*PR references: (#4606, \#4607, \#4609, \#4480)*

*\[dramatically\]* Because in December, it was time to go through the mob list properly.

## December — The Survival Loop Comes Together

*Footage: Players defending a village against a raid. Show a pillager, vindicator, evoker, vex and ravager each doing something characteristic in gameplay.*

*\[emphatically\]* Each mob. One at a time. *\[energetic\]* December saw a dedicated pass on mob parity, starting with the illagers. MegalithOfficial worked on pillagers, evokers, vexes and ravagers; WooChuck-dev on vindicators; Tertosie21 on witches; and Q2297045667 on illusioners. *\[wryly\]* A decidedly unfriendly bunch to find outside your house.

*PR references: (#4854, \#4860, \#4862, \#4801, \#4393, \#4841)*

*\[explaining\]* MegalithOfficial also added patrol spawning and the shared raid lifecycle, along with improvements to natural and structure-specific spawning. *\[dryly\]* A raid full of individually well-behaved mobs is nice, but getting them all to agree they're participating in a raid is rather important too.

*PR references: (#4874, \#4802, \#4942)*

**On-screen pop-up: Raids & Mob Spawning**

*Footage: A Piglin barters, a Ghast fires a fireball, a creeper approaches, and a player explores the deep dark with a Warden nearby.*

*\[animated\]* Elsewhere, royvortex worked on Piglins and goats. Migno took on Ghasts, slimes and magma cubes; craftavianet, skeleton variants and Blazes; and Devidence7, the Breeze, Creaking and Warden.

*PR references: (#4811, \#4796, \#4916, \#4945, \#4798, \#4816, \#4817, \#4628, \#4630, \#5001)*

*\[building excitement\]* The pass also covered creepers, wolves, guardians, elder guardians, Shulkers, hoglins, zoglins, Piglin Brutes... and even the Wither. *\[short pause\]* *\[deadpan\]* A few friends, and rather a lot of things that would prefer you weren't there.

*PR references: (#4389, \#4956, \#4912, \#4636, \#4993, \#4968, \#4972, \#4974)*

*Footage: Return to the Ender Dragon shot from the opening. Follow it with flight, combat and, if tested, the respawning sequence.*

*\[dramatically\]* And last, but by no means least... the Ender Dragon. *\[proudly\]* MegalithOfficial worked on its flight, combat and respawning. *\[warmly\]* Which brings us rather neatly back to the three friends who wandered through an End portal at the start of this video.

*PR references: (#5036)*

**On-screen pop-up: Ender Dragon Behavior**

*Footage: A piston contraption moving honey and slime blocks, a sculk sensor reacting to an event, and a light source placed and removed.*

*\[thoughtful\]* With so much work going into the creatures of Minecraft, there was still the matter of the blocks. Zinedinp added honey and slime interactions and basic piston dragging. Snowiiii fixed piston spitting and tick scheduling, and Devidence7 implemented vanilla vibration behavior for sculk sensors and their calibrated counterparts.

*PR references: (#4810, \#4995, \#4996)*

*\[impressed\]* Zinedinp also implemented major parts of the lighting engine: flood propagation, shape occlusion and sky cut height. *\[dryly\]* Because even placing a torch in Minecraft is apparently more complicated than it looks.

*PR references: (#3238)*

**On-screen pop-up: Redstone Parity (WIP)**

*Footage: Version selection, world loading, exploration map and a custom world generation plugin demonstration.*

*\[conversational\]* While all of that was happening, MidnightDoes ported Pumpkin to Minecraft 26.4 and wrote a converter for the PUMP world format. Snowiiii followed with 26.4.1, the key-based PUMP 1.1 chunk format, a vanilla data fixer and improvements to map and loot behavior.

*PR references: (#4872, \#4907, \#5100, \#5051, \#5053, \#5054, \#5056)*

*\[brightly\]* And not to leave our Bedrock players out of it, xRookieFight added support for 1.26.70.

*PR references: (#4873)*

**On-screen pop-up: Java 26.4.1 • Bedrock 1.26.70**

*\[enthusiastically\]* Remember the version 0.2 plugin API? It took several big steps forward too. Snowiiii added a native WIT runtime and expanded the interfaces. MegalithOfficial and Phoenixxo worked on synchronous WASM world generation workers and Rust and C SDKs, and Phoenixxo bumped the WIT API to 0.2.1.

*PR references: (#4748, \#4750, \#4922, \#5003, \#5006)*

*\[mischievously\]* So if vanilla world generation isn't quite weird enough for you, plugin developers now have more tools to make it their own.

## Where We Are Now — December Showcase

*Footage: Return to the three friends from the opening. Show the completed survival base, a village trade, a mob encounter, the iron farm, Nether travel and the End.*

*\[reflective\]* And that brings us to the present day. We've covered quite a few things, from a cactus flower to a dragon. But there's one thing the server has been doing throughout this entire video: generating a world. *\[excited\]* So let's put it next to vanilla and see what happens.

*→ The screen splits into a side-by-side comparison of Pumpkin and Vanilla, with players flying at full speed in Creative mode, generating chunks from the same seed.*

**On-screen pop-up: 1:1 Seed Parity and Blazingly Fast!**

*Editing direction: Use the same Minecraft version, seed, dimension, starting coordinates, flight path, flight speed, view distance and hardware. Use fresh worlds or equivalent fresh chunk paths. Display actual chunks generated per second or time to generate an identical area if measured. Show the terrain side by side before cutting to higher-speed footage.*

*\[measured\]* Same seed. Same starting point. Two players flying in the same direction. *\[confidently\]* The idea is to give you a world that feels like the Minecraft you know, with a little less time spent waiting for it to appear.

*→ Cut to the startup console again, then a short showcase of tested mob behaviors and working redstone.*

## What’s Next

*Footage: A montage of mobs behaving as they would in vanilla. Cut to block interaction tests, pistons, sculk sensors, and an increasingly complicated redstone contraption.*

*\[thoughtfully\]* After spending most of December bringing mobs closer to their vanilla counterparts, we're moving on to the other half of Minecraft: the blocks. *\[amused\]* And considering that a seemingly innocent lump of redstone can be responsible for an entire working computer... *\[short pause\]* we've certainly got our work cut out for us.

*\[optimistic\]* Much like our pass on mobs, we'll be going through blocks individually, working to match vanilla behavior and interactions. *\[playfully\]* Hopefully those of you who enjoy building unnecessarily complicated farms have plenty to look forward to. *\[sincerely\]* And if you spot something that doesn't behave quite right, please do let us know.

*Smash cut: A ridiculously large redstone contraption. Leave a beat for the visual joke.*

## Closing

*Footage: Return to the three friends at their base. Pull back into a wide shot. Fade to the Pumpkin logo, GitHub and Discord.*

*\[warmly\]* And that's it for our rather overdue Pumpkin update. *\[sincerely\]* A huge thank you to everyone who's contributed over the last eight months, whether you've been writing code, testing changes, reporting bugs or just following the project. *\[upbeat\]* If you'd like to try Pumpkin, the GitHub is linked below, and you're very welcome to join us on Discord. *\[friendly\]* I'm Anna, and I'll see you in the next Pumpkin update. *\[short pause\]* *\[sheepishly\]* Hopefully a little sooner this time.

**On-screen: GitHub — github.com/Pumpkin-MC/Pumpkin**

**On-screen: Discord — use the current official invite**

**On-screen: Website — pumpkinmc.org**

*→ Fade to black.*
