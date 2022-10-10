<!-- 
================== Before Submitting ==================

1. PLEASE make sure your implementation works in an unchanged/vanilla version of the game.

2. PLEASE try formatting your tutorial for ease of reading.

  An excellent format to follow can be seen in "Rangi's Adding a Pokémon Type & Disabling the Mystery Type": 
  https://github.com/pret/pokeemerald/wiki/Adding-a-Pok%C3%A9mon-Type-&-Disabling-the-Mystery-Type

3. Choose a place to submit your tutorial. Github is preferred, but if you can't use GitHub, 
  you can create a new post in this thread: https://www.pokecommunity.com/showthread.php?p=9962099#post9962099

================== After Submitting ==================

1. Please add your tutorial to the table below. (Or ask somebody who can, like psf on PokéCommunity, or members of #pokeemerald in the pret discord.) 
  Adding to the index will help other developers find it quickly and easily.
  
  psf: https://www.pokecommunity.com/member.php?u=930942
  #pokeemerald: https://discord.com/channels/442462691542695948/442465020291317760
  pret: https://discord.gg/jvTP6MSK

2. Publicize your work! Post about it on reddit, Twitter, or discord communities like #pokeemerald in the pret discord or #decomps-disassemblies in the PokéCommunity discord. 
  Spread the good word, & thanks for the contribution! ☺️
  
  reddit: https://www.reddit.com/r/PokemonROMhacks/submit
  #decomps-disassemblies: https://discord.com/channels/157983957902819328/369552511557697537
  PokéCommunity: https://discord.gg/KZZ6DjGbQp


Here is an example row you can copy-paste and delete any icons that do not apply:

[Example Table Row](https://url.com) | ⭐⭐⭐ | 8 | 🐛 | 📋 | 🎒 | 📝 | 🌎 | 🎨 | ⚔ | 💻

-->


# [List of Tutorials / Modifications](#list)
This is a collection of handy modifications for [pokeemerald](https://github.com/pret/pokeemerald). Modifications tend to range in both size and scope and cover all different facets of the games. The goal of this collection is to share resources among all fan-game developers while also showcasing to newer developers the ease and benefits of switching to decompilation-based projects.

This is intended to be a more sustainable version of the indexes that [Avara](https://www.pokecommunity.com/showthread.php?p=9962099#post9962099) and [Anon822](https://www.pokecommunity.com/showpost.php?p=10354961) maintained. Thank you both for all of your hard work!

If you would like to add a tutorial to this page, simply click the edit button in the top-right corner of the page. Furthur instructions will be visible there.

## Reading this list
- Difficulty
  - ⭐: Simply removing and adding particular lines OR pulling in a feature branch.
  - ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully.
  - ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.
- Gen: (Number): Originally came from Generation _ of the main series Pokémon games.
- Bug: 🐛: Fixes a bug in Pokémon Emerald.
- UI: 📋: User interface of the game, such as menus, dropdowns, options, selections, etc.
- Item: 🎒: Anything involving items.
- Script: 📝: Anything involving scripting.
- OW: 🌎: Anything involving the overworld.
- Gfx: 🎨: Look, feel, or display of the game. Has no bearing aside from visual.
- Battle: ⚔: Anything involving battles, such as stats, attacks, encounters, etc.
- Code: 💻: GBA hardware or background functionality, such as RNG seeds or palette loading.

A feature may have more than one way to implement it, in which case there will be an alternate tutorial called out under it.

Links with 📄 in front are to wiki pages, while links with 📙 in front are to pokecommunity pages. (Wiki articles can be maintained by anyone, while pokecommunity pages must be updated by the person posting.) Links with 🗂️ are to feature branches which implement the fix.

## Tutorial syntax
Tutorials may use diff syntax to show edits:

```diff
 this is some code
-delete red - lines
+add green + lines
```

## List

### Table of Contents
* [Bugs](#bugs) - Fixes a bug in Pokémon Emerald.
* [UI](#ui) - User interface of the game, such as menus, dropdowns, options, selections, etc.
* [Item](#item) - Anything involving items.
* [Scripting](#scripting) - Anything involving scripting.
* [Overworld](#overworld) - Anything involving the overworld.
* [Graphics](#graphics) - Look, feel, or display of the game. Has no bearing aside from visuals.
* [Battling](#battling) - Anything involving battles, such as stats, attacks, encounters, etc.
* [Code](#code) - GBA hardware or background functionality, such as RNG seeds or palette loading.

### Bugs
Fixes a bug in Pokémon Emerald.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📄 [Faster HP Drain](https://github.com/pret/pokeemerald/wiki/Faster-HP-Drain) | ⭐ | 5 | 🐛 | 📋 |   |   |   | 🎨 | ⚔ |  
📄 [Make space for EWRAM Data for Summary screen](https://github.com/pret/pokeemerald/wiki/Make-space-for-EWRAM-Data-for-Summary-screen) | ⭐ |   | 🐛 | 📋 |   |   |   |   |   | 💻
📄 [Not showing dex entries until getting the Pokédex](https://github.com/pret/pokeemerald/wiki/Not-showing-dex-entries-until-getting-the-Pok%C3%A9dex) | ⭐ |   | 🐛 | 📋 |   |   |   |   |   |  
📙 [Wrong Save Type Error Screen](https://www.pokecommunity.com/showpost.php?p=10449518) | ⭐ |   | 🐛 | 📋 |   |   |   |   |   |  
📄 [Implement Missing Text Function RESET_SIZE](https://github.com/pret/pokeemerald/wiki/Implement-Missing-Text-Function-RESET_SIZE) | ⭐ |   | 🐛 |   |   | 📝 | 🌎 |   |   |  
📄 [Surf Dismount Ground Effects](https://github.com/pret/pokeemerald/wiki/Surfing-Dismount-Ground-Effects) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📄 [Fix Snow Weather](https://github.com/pret/pokeemerald/wiki/Fix-Snow-Weather) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
🗂️ [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Feature Branch)](https://github.com/ghoulslash/pokeemerald/tree/snow_fix) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📄 [Keep the Camera from Making Waves](https://github.com/pret/pokeemerald/wiki/Keep-the-Camera-from-Making-Waves) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📄 [Better Reflection System](https://github.com/pret/pokeemerald/wiki/Reflections) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📙 [[Pokefirered] Snow Weather fix ported](https://www.pokecommunity.com/showpost.php?p=10320869) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📙 [Force load offscreen object events with a flag](https://www.pokecommunity.com/showpost.php?p=10410338) | ⭐ |   | 🐛 |   |   |   | 🌎 | 🎨 |   |  
📙 [Fix critical bug with wild land Pokemon encounter ratio](https://www.pokecommunity.com/showpost.php?p=10376011) | ⭐ |   | 🐛 |   |   |   | 🌎 |   | ⚔ |  
📙 [Restoring the Shred Split Battle Transition](https://www.pokecommunity.com/showpost.php?p=10449556) | ⭐ |   | 🐛 |   |   |   |   | 🎨 | ⚔ |  
📄 [Improve the Loading of Battle Terrain](https://github.com/pret/pokeemerald/wiki/Improve-the-Loading-of-Battle-Terrain) | ⭐⭐ |   | 🐛 |   |   |   |   | 🎨 | ⚔ |  
📄 [Improving the WaitForVBlank function](https://github.com/pret/pokeemerald/wiki/Improving-the-WaitForVBlank-function) | ⭐ |   | 🐛 |   |   |   |   | 🎨 |   | 💻
📙 [Fixing Battle Factory opponent IV Glitch](https://www.pokecommunity.com/showpost.php?p=10188758) | ⭐ |   | 🐛 |   |   |   |   |   | ⚔ |  
📙 [Seeding the RNG properly on startup](https://www.pokecommunity.com/showpost.php?p=10211666&postcount=155) | ⭐ |   | 🐛 |   |   |   |   |   |   | 💻
[⬆️](#list)

### UI
User interface of the game, such as menus, dropdowns, options, selections, etc.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📙 [Debug Menu](https://www.pokecommunity.com/showpost.php?p=10220970&postcount=175) | ⭐ |   |   | 📋 | 🎒 | 📝 | 🌎 |   | ⚔ |  
📙 [Register items in a list menu!](https://www.pokecommunity.com/showpost.php?p=10380770) | ⭐ |   |   | 📋 | 🎒 |   | 🌎 | 🎨 |   |  
📄 [Shop Items by Badge Count](https://github.com/pret/pokeemerald/wiki/Shop-Items-By-Badge-Count) | ⭐ | 4 |   | 📋 | 🎒 |   | 🌎 |   |   |  
📄 [Prompt for reusing Repels](https://github.com/pret/pokeemerald/wiki/Prompt-for-reusing-Repels) | ⭐ | 5 |   | 📋 | 🎒 |   | 🌎 |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=9986048&postcount=9) | ⭐ | 5 |   | 📋 | 🎒 |   | 🌎 |   |   |  
📙 [Make Poké Balls usable outside of battles](https://www.pokecommunity.com/showthread.php?p=10539730#post10539730) | ⭐ |   |   | 📋 | 🎒 |   |   | 🎨 |   |  
📙 [Change bag sound with the ones from FR](https://www.pokecommunity.com/showpost.php?p=10205757) | ⭐ |   |   | 📋 | 🎒 |   |   | 🎨 |   |  
📙 [TM Case ported from FR and custom one!](https://www.pokecommunity.com/showpost.php?p=10378278) | ⭐ |   |   | 📋 | 🎒 |   |   | 🎨 |   |  
📙 [Make reusable TMs unsellable](https://www.pokecommunity.com/showpost.php?p=10209376) | ⭐ | 5 |   | 📋 | 🎒 |   |   |   | ⚔ |  
📄 [Repeated Medicine Use](https://github.com/pret/pokeemerald/wiki/Repeated-Field-Medicine-Use) | ⭐⭐ | 7 |   | 📋 | 🎒 |   |   |   | ⚔ |  
📙 [Nature Mints](https://www.pokecommunity.com/showpost.php?p=10245635&postcount=191) | ⭐ | 8 |   | 📋 | 🎒 |   |   |   | ⚔ |  
📙 [[Pokéfirered] Remove FRLG item use animation screen](https://www.pokecommunity.com/showpost.php?p=10335920) | ⭐ | 1 |   | 📋 | 🎒 |   |   |   |   |  
📄 [Remove the extra save confirmation](https://github.com/pret/pokeemerald/wiki/Remove-the-extra-save-confirmation) | ⭐ | 5 |   | 📋 | 🎒 |   |   |   |   |  
📙 [Shops with Single Items to Buy](https://www.pokecommunity.com/showpost.php?p=10133566&postcount=55) | ⭐⭐ | 5 |   | 📋 | 🎒 |   |   |   |   |  
📙 [Move Item](https://www.pokecommunity.com/showpost.php?p=10120157) | ⭐ | 7 |   | 📋 | 🎒 |   |   |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10517557) | ⭐ | 7 |   | 📋 | 🎒 |   |   |   |   |  
📙 [Bag Sorting](https://www.pokecommunity.com/showpost.php?p=10167488&postcount=84) | ⭐ |   |   | 📋 | 🎒 |   |   |   |   |  
📙 [[Pokefirered] Bag Sort Ported](https://www.pokecommunity.com/showpost.php?p=10320837) | ⭐ |   |   | 📋 | 🎒 |   |   |   |   |  
📙 [Special that lets the Player choose an item from the bag](https://www.pokecommunity.com/showpost.php?p=10463639) | ⭐ |   |   | 📋 | 🎒 |   |   |   |   |  
📙 [Coin Pokémarts](https://www.pokecommunity.com/showpost.php?p=10196356&postcount=139) | ⭐⭐ |   |   | 📋 | 🎒 |   |   |   |   |  
📙 [[pokefirered] Skip Controls Intro, First Battle Tutorial, Viridian Old Man, Flashbacks](https://www.pokecommunity.com/showpost.php?p=10320876) | ⭐ |   |   | 📋 |   | 📝 | 🌎 |   | ⚔ |  
📙 [Increase Text Speed Beyond Fast](https://www.pokecommunity.com/showpost.php?p=10400198) | ⭐ |   |   | 📋 |   | 📝 |   | 🎨 |   |  
📙 [Use Fly/Flash from party menu if Pokémon is compatible](https://www.pokecommunity.com/showpost.php?p=10420068) | ⭐ |   |   | 📋 |   | 📝 |   |   |   |  
📙 [Allow specifying multi-choice options in scripts](https://www.pokecommunity.com/showpost.php?p=10158928) | ⭐⭐ |   |   | 📋 |   | 📝 |   |   |   |  
📙 [Multichoice2 - Improved Multichoice Command](https://www.pokecommunity.com/showpost.php?p=10521985) | ⭐⭐ |   |   | 📋 |   | 📝 |   |   |   |  
📙 [Simplistic Battle Intro](https://www.pokecommunity.com/showpost.php?p=10473117) | ⭐ |   |   | 📋 |   |   | 🌎 | 🎨 | ⚔ |  
📙 [Gender-based Field Textboxes](https://www.pokecommunity.com/showpost.php?p=10383926&postcount=286) | ⭐ |   |   | 📋 |   |   | 🌎 | 🎨 |   |  
📙 [Remove Map Popups On Maps With The Same Map Section](https://www.pokecommunity.com/showpost.php?p=10449889) | ⭐ |   |   | 📋 |   |   | 🌎 | 🎨 |   |  
📄 [Chain Fishing](https://github.com/pret/pokeemerald/wiki/Chain-Fishing) | ⭐ | 6 |   | 📋 |   |   | 🌎 |   | ⚔ |  
📄 [Adding Multi-region Support](https://github.com/pret/pokeemerald/wiki/Adding-Multi-region-Support) | ⭐ |   |   | 📋 |   |   | 🌎 |   |   | 💻
📙 [Pokémon Storage System in the Start Menu](https://www.pokecommunity.com/showpost.php?p=10127351&postcount=47) | ⭐⭐ | 7 |   | 📋 |   |   | 🌎 |   |   |  
📙 [Editing Default Options Settings](https://www.pokecommunity.com/showpost.php?p=9967853&postcount=5) | ⭐ |   |   | 📋 |   |   | 🌎 |   |   |  
📙 [Scrolling Multichoice Boxes for Scripts CHECK UPDATE](https://www.pokecommunity.com/showpost.php?p=9988938&postcount=12) | ⭐⭐⭐ |   |   | 📋 |   |   | 🌎 |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10172069&postcount=95) | ⭐⭐⭐ |   |   | 📋 |   |   | 🌎 |   |   |  
📙 [Disable Pokémon Animations](https://www.pokecommunity.com/showpost.php?p=10239948&postcount=189) | ⭐ | 4 |   | 📋 |   |   |   | 🎨 | ⚔ |  
📙 [[Pokefirered] Nature Coloured Stats](https://www.pokecommunity.com/showpost.php?p=10529826) | ⭐ | 4 |   | 📋 |   |   |   | 🎨 | ⚔ |  
📄 [Spinda Second Frame Spot Addition](https://github.com/pret/pokeemerald/wiki/Spinda-Second-Frame-Spot-Addition) | ⭐⭐ | 4 |   | 📋 |   |   |   | 🎨 | ⚔ |  
📙 [[Pokefirered] IV Rankings On the Summary Screen](https://www.pokecommunity.com/showpost.php?p=10529804) | ⭐ | 7 |   | 📋 |   |   |   | 🎨 | ⚔ |  
📙 [Improving the Pace of Battles](https://www.pokecommunity.com/showpost.php?p=10266925) | ⭐ |   |   | 📋 |   |   |   | 🎨 | ⚔ |  
📙 [Hidden Power type in summary screen](https://www.pokecommunity.com/showpost.php?p=10269132) | ⭐ |   |   | 📋 |   |   |   | 🎨 | ⚔ |  
📙 [Improved scrolling options menu with instant text, HP and EXP bar speeds and a metric unit option!](https://www.pokecommunity.com/showpost.php?p=10275248) | ⭐ |   |   | 📋 |   |   |   | 🎨 | ⚔ |  
📄 [Colored stats by nature in summary screen](https://github.com/pret/pokeemerald/wiki/Colored-stats-by-nature-in-summary-screen) | ⭐ | 4 |   | 📋 |   |   |   | 🎨 |   |  
📙 [DS-Style Party Screens](https://www.pokecommunity.com/showpost.php?p=10218092&postcount=173) | ⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📙 [Make text speed-up like holding the A/B buttons automatically](https://www.pokecommunity.com/showpost.php?p=10266385) | ⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📙 [[pokefirered] Upper To Lowercase Swap When Naming](https://www.pokecommunity.com/showpost.php?p=10461987) | ⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📙 [Make text autoscroll](https://www.pokecommunity.com/showpost.php?p=10266389) | ⭐⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📄 [Adding New Menu/Text Border Themes](https://github.com/pret/pokeemerald/wiki/New-Custom-Menu-Border-Themes-(Basic)) | ⭐⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📙 [Add a New Wallpaper to the Pokemon Storage Box](https://www.pokecommunity.com/showpost.php?p=10528227) | ⭐⭐⭐ |   |   | 📋 |   |   |   | 🎨 |   |  
📄 [Add Physical Special Split](https://github.com/pret/pokeemerald/wiki/add-physical-special-split) | ⭐⭐ | 4 |   | 📋 |   |   |   |   | ⚔ |  
📙 [Physical Special Split Icons In Battle](https://www.pokecommunity.com/showpost.php?p=10527471) | ⭐⭐⭐ | 4 |   | 📋 |   |   |   |   | ⚔ |  
📄 [Adding a Pokémon Type & Disabling the Mystery Type](https://github.com/pret/pokeemerald/wiki/Adding-a-Pok%C3%A9mon-Type-&-Disabling-the-Mystery-Type) | ⭐ | 5 |   | 📋 |   |   |   |   | ⚔ |  
📙 [Adding the Fairy Type](https://www.pokecommunity.com/showpost.php?p=10325868) | ⭐ | 6 |   | 📋 |   |   |   |   | ⚔ |  
📄 [Learn moves upon evolution](https://github.com/pret/pokeemerald/wiki/Learn-moves-upon-evolution) | ⭐⭐ | 7 |   | 📋 |   |   |   |   | ⚔ |  
📙 [Remove Low Health Beeps](https://www.pokecommunity.com/showpost.php?p=10246778&postcount=194) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Show IVs/EVs in Summary Screen](https://www.pokecommunity.com/showpost.php?p=10161688&postcount=77) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10410302) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Modifying Starter Pokémon](https://www.pokecommunity.com/showpost.php?p=9962255&postcount=3) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Nicknaming Pokémon from the Party Menu](https://www.pokecommunity.com/showpost.php?p=10120389&postcount=45) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Make the game read the dynamic type of Hidden Power in battles](https://www.pokecommunity.com/showpost.php?p=10269149) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Have the game display Hidden Power's true base power (for pre - Gen VI power calculations)](https://www.pokecommunity.com/showpost.php?p=10269828) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Shortcut to run quickly from wild battles](https://www.pokecommunity.com/showpost.php?p=10460247) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Mid-battle Evolutions](https://www.pokecommunity.com/showpost.php?p=10464666) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Move Relearner as an option in the Pokémon Party Screen](https://www.pokecommunity.com/showpost.php?p=10470602) | ⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Show Type Effectiveness In Battle](https://www.pokecommunity.com/showpost.php?p=10167016&postcount=83) | ⭐⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Change the limbo slots' hardcoded Unown cry](https://www.pokecommunity.com/showpost.php?p=10016137) | ⭐⭐ |   |   | 📋 |   |   |   |   | ⚔ |  
📙 [Change the Clock Time](https://www.pokecommunity.com/showpost.php?p=10481737) | ⭐ |   |   | 📋 |   |   |   |   |   | 💻
📙 [Recover the R-button's Letter changing function of the naming screen.](https://www.pokecommunity.com/showpost.php?p=10541258&postcount=408) | ⭐ |  |   | 📋 |   |   |   |   |   |  
📙 [Scroll Start Menu](https://www.pokecommunity.com/showpost.php?p=10540680&postcount=405) | ⭐ | 4 |   | 📋 |   |   |   |   |   |  
📄 [Make the keyboard auto-switch to lowercase after the first character](https://github.com/pret/pokeemerald/wiki/Automatically-make-the-keyboard-switch-to-lowercase-after-the-first-character/) | ⭐ | 4 |   | 📋 |   |   |   |   |   |  
📙 [Auto-switch to Lower Case in Naming Screen](https://www.pokecommunity.com/showpost.php?p=10199896&postcount=139) | ⭐ | 4 |   | 📋 |   |   |   |   |   |  
📙 [Move Pokémon as first PSS option](https://www.pokecommunity.com/showpost.php?p=10065761) | ⭐ | 6 |   | 📋 |   |   |   |   |   |  
📄 [Allow the player to nickname their Pokémon from the party menu](https://github.com/pret/pokeemerald/wiki/Nickname-your-Pok%C3%A9mon-from-the-party-menu) | ⭐ | 7 |   | 📋 |   |   |   |   |   |  
📙 [Swap party screen slots using Select](https://www.pokecommunity.com/showpost.php?p=10420662) | ⭐ | 7 |   | 📋 |   |   |   |   |   |  
📙 [XY-style Wrapping Summary Screen](https://www.pokecommunity.com/showpost.php?p=10060875&postcount=27) | ⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Remove Contest Moves Tab from Summary Screen](https://www.pokecommunity.com/showpost.php?p=10183547&postcount=120) | ⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Start menu Page turning](https://www.pokecommunity.com/showpost.php?p=10523011) | ⭐ |   |   | 📋 |   |   |   |   |   |  
📄 [Remove the functionally redundant move grammar tables](https://github.com/pret/pokeemerald/wiki/Remove-the-functionally-redundant-move-grammar-tables) | ⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Editing the Save Screen](https://www.pokecommunity.com/showpost.php?p=10248117&postcount=195) | ⭐⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Swapping Order of Genders in the Intro](https://www.pokecommunity.com/showpost.php?p=10217558&postcount=171) | ⭐⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Preset Playable Character Name](https://www.pokecommunity.com/showpost.php?p=10371002) | ⭐⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [Emerald Style Gender Select Intro, in [FireRed]](https://www.pokecommunity.com/showpost.php?p=10374094) | ⭐⭐ |   |   | 📋 |   |   |   |   |   |  
📙 [UI Helper](https://www.pokecommunity.com/showpost.php?p=10441093) | ⭐⭐ |   |   | 📋 |   |   |   |   |   |  
[⬆️](#list)

### Item
Anything involving items.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📄 [Set Up Item Balls on a Map Without Needing New Scripts](https://github.com/pret/pokeemerald/wiki/Set-Up-Item-Balls-on-a-Map-Without-Needing-New-Scripts) | ⭐ |   |   |   | 🎒 | 📝 | 🌎 |   |   |  
📙 [Plural giveitem](https://www.pokecommunity.com/showpost.php?p=10177314&postcount=107) | ⭐ | 4 |   |   | 🎒 | 📝 | 🌎 |   |   |  
📙 [DPPt 2-in-1 Bike & alternative](https://www.pokecommunity.com/showpost.php?p=10161144&postcount=74) | ⭐ | 4 |   |   | 🎒 |   | 🌎 |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10217718&postcount=172) | ⭐ | 4 |   |   | 🎒 |   | 🌎 |   |   |  
📄 [Proper Plural "giveitem" Command](https://github.com/pret/pokeemerald/wiki/Plural-Giveitem) | ⭐ | 4 |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Faster Berry Interactions](https://www.pokecommunity.com/showpost.php?p=10164065&postcount=82) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Surfboard](https://www.pokecommunity.com/showpost.php?p=10201173&postcount=140) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10407444) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Modifying the Pickup Ability's Item Table](https://www.pokecommunity.com/showpost.php?p=9987541&postcount=11) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Display Item Desciptions on First Obtain](https://www.pokecommunity.com/showpost.php?p=10126502&postcount=46) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Register Items with L/R](https://www.pokecommunity.com/showpost.php?p=10134388&postcount=56) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Checking Ash Collected in Soot Sack](https://www.pokecommunity.com/showpost.php?p=10222284&postcount=178) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Remove the Need to Water Berries on Rainy Routes](https://www.pokecommunity.com/showpost.php?p=10349397&postcount=258) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [HM Items](https://www.pokecommunity.com/showpost.php?p=10386496) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📙 [Headbutt in the overworld](https://www.pokecommunity.com/showpost.php?p=10401331) | ⭐ |   |   |   | 🎒 |   | 🌎 |   |   |  
📄 [FRLG/DP+ White Out Money Calculation](https://github.com/pret/pokeemerald/wiki/Better-White-Out-Money-Calculation) | ⭐ | 3 |   |   | 🎒 |   |   |   | ⚔ | 💻
📄 [Update Sitrus Berry's effect to Gen 4 standard](https://github.com/pret/pokeemerald/wiki/Update-Sitrus-Berry's-effect-to-Gen-4-standard) | ⭐ | 4 |   |   | 🎒 |   |   |   | ⚔ |  
📙 [Gen IV+ White Out Money Calculation](https://www.pokecommunity.com/showpost.php?p=10137272&postcount=58) | ⭐ | 4 |   |   | 🎒 |   |   |   | ⚔ |  
📙 [Gracidea Item](https://www.pokecommunity.com/showpost.php?p=10219459&postcount=174) | ⭐ | 4 |   |   | 🎒 |   |   |   | ⚔ |  
📄 [Infinite TM usage](https://github.com/pret/pokeemerald/wiki/Infinite-TM-usage) | ⭐ | 5 |   |   | 🎒 |   |   |   | ⚔ |  
📙 [Only Buy TMs & HMs Once](https://www.pokecommunity.com/showpost.php?p=10182590&postcount=117) | ⭐ | 5 |   |   | 🎒 |   |   |   | ⚔ |  
📙 [Modifying TM & HM Moves](https://www.pokecommunity.com/showpost.php?p=10140674&postcount=60) | ⭐ |   |   |   | 🎒 |   |   |   | ⚔ |  
📙 [Item field effect functions to increase/decrease Individual Values](https://www.pokecommunity.com/showpost.php?p=10469674) | ⭐ |   |   |   | 🎒 |   |   |   | ⚔ |  
📄 [Disable Bag use In Battle](https://github.com/pret/pokeemerald/wiki/Disable-Bag-Use-In-Battle) | ⭐ |   |   |   | 🎒 |   |   |   | ⚔ |  
📄 [Disable Catching Pokemon](https://github.com/pret/pokeemerald/wiki/Disable-Catching-Pokemon) | ⭐ |   |   |   | 🎒 |   |   |   | ⚔ |  
📙 [More Trainer Items](https://www.pokecommunity.com/showpost.php?p=10131863&postcount=54) | ⭐⭐ |   |   |   | 🎒 |   |   |   | ⚔ |  
📄 [Shuckle makes Berry Juice](https://github.com/pret/pokeemerald/wiki/Shuckle-makes-Berry-Juice) | ⭐ | 2 |   |   | 🎒 |   |   |   |   |  
📙 [Increase bag item capacity](https://www.pokecommunity.com/showpost.php?p=10523495) | ⭐ | 4 |   |   | 🎒 |   |   |   |   |  
📄 [Changing the Money Limit](https://github.com/pret/pokeemerald/wiki/Increase-money-limit) | ⭐ | 5 |   |   | 🎒 |   |   |   |   |  
📙 [[Pokefirered] Money Limit Ported](https://www.pokecommunity.com/showpost.php?p=10320889) | ⭐ | 5 |   |   | 🎒 |   |   |   |   |  
📄 [LGPE-Style Bonus Premier Balls](https://github.com/pret/pokeemerald/wiki/LGPE-Style-Bonus-Premier-Balls) | ⭐ | 8 |   |   | 🎒 |   |   |   |   |  
📙 [New PokéBalls with Unique Images](https://www.pokecommunity.com/showpost.php?p=9998013&postcount=18) | ⭐ |   |   |   | 🎒 |   |   |   |   |  
📙 [Editing Player PC Items](https://www.pokecommunity.com/showpost.php?p=9962254&postcount=2) | ⭐ |   |   |   | 🎒 |   |   |   |   |  
📙 [Changing the Beginning Amount of Money](https://www.pokecommunity.com/showpost.php?p=9967852&postcount=4) | ⭐ |   |   |   | 🎒 |   |   |   |   |  
📙 [Feed any number of pokéblocks](https://www.pokecommunity.com/showpost.php?p=10364627) | ⭐ |   |   |   | 🎒 |   |   |   |   |  
📄 [Change initial PC items](https://github.com/pret/pokeemerald/wiki/Change-initial-PC-items) | ⭐ |   |   |   | 🎒 |   |   |   |   |  
[⬆️](#list)

### Scripting
Anything involving scripting.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📙 [Prevent Map Fade With A Flag](https://www.pokecommunity.com/showpost.php?p=10354233) | ⭐ |   |   |   |   | 📝 | 🌎 | 🎨 |   |  
📙 [Global Field Tints](https://www.pokecommunity.com/showpost.php?p=10372778) | ⭐ |   |   |   |   | 📝 | 🌎 | 🎨 |   |  
📙 [Display Mugshots in the Overworld](https://www.pokecommunity.com/showpost.php?p=10345947&postcount=252) | ⭐⭐ |   |   |   |   | 📝 | 🌎 | 🎨 |   |  
📙 [Headbutt tree for Pokeemerald](https://www.pokecommunity.com/showpost.php?p=10193109) | ⭐ | 2 |   |   |   | 📝 | 🌎 |   | ⚔ |  
📙 [Gen. 4 Styled Deoxys Form Change in the Overworld](https://www.pokecommunity.com/showpost.php?p=10259063&postcount=197) | ⭐ | 4 |   |   |   | 📝 | 🌎 |   | ⚔ |  
📙 [Rotom Form Change in Overworld](https://www.pokecommunity.com/showpost.php?p=10214373&postcount=168) | ⭐ | 4 |   |   |   | 📝 | 🌎 |   | ⚔ |  
📙 [Resume Game After Whiting Out (Scripted Loss)](https://www.pokecommunity.com/showpost.php?p=10450219) | ⭐ |   |   |   |   | 📝 | 🌎 |   | ⚔ |  
📙 [Ability Tutor](https://www.pokecommunity.com/showpost.php?p=10196552&postcount=138) | ⭐⭐ |   |   |   |   | 📝 | 🌎 |   | ⚔ |  
📙 [New Movement Actions](https://www.pokecommunity.com/showpost.php?p=10160785&postcount=70) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10374475) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [Skipping the Poochyena Battle After Starter Choice](https://www.pokecommunity.com/showpost.php?p=9995188&postcount=16) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [Move camera to a coordinates and return camera to the player specials](https://www.pokecommunity.com/showpost.php?p=10211150) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [Get an event object's facing direction in an overworld script](https://www.pokecommunity.com/showpost.php?p=10436946) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📄 [Trigger Map Scripts By Flag](https://github.com/pret/pokeemerald/wiki/Trigger-Map-Scripts-By-Flag) | ⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [Change Object Event Movement Type in Real Time](https://www.pokecommunity.com/showpost.php?p=10163613&postcount=81) | ⭐⭐⭐ |   |   |   |   | 📝 | 🌎 |   |   |  
📙 [Custom Battle Music Via Scripting (Emerald / Firered)](https://www.pokecommunity.com/showpost.php?p=10341282) | ⭐ |   |   |   |   | 📝 |   | 🎨 | ⚔ |  
📙 [Earn battle points from trainer battles (with a variable)](https://www.pokecommunity.com/showpost.php?p=10422051) | ⭐ |   |   |   |   | 📝 |   | 🎨 | ⚔ |  
📙 [Have Berry Trees No Longer Disappear](https://www.pokecommunity.com/showpost.php?p=10142996&postcount=63) | ⭐ | 6 |   |   |   | 📝 |   | 🎨 |   |  
📄 [Implementing the “textcolor” script command from FRLG and give object events their own text colour](https://github.com/pret/pokeemerald/wiki/Implementing-the-%E2%80%9Ctextcolor%E2%80%9D-script-command-from-FRLG-and-give-object-events-their-own-text-colour) | ⭐⭐ |   |   |   |   | 📝 |   | 🎨 |   |  
📙 [IV Checker NPC](https://www.pokecommunity.com/showpost.php?p=10160888&postcount=71) | ⭐ |   |   |   |   | 📝 |   |   | ⚔ |  
📙 [Setting EVs with Scripting Specials](https://www.pokecommunity.com/showpost.php?p=10162417&postcount=80) | ⭐ |   |   |   |   | 📝 |   |   | ⚔ |  
📙 [In-game Trading with Self](https://www.pokecommunity.com/showpost.php?p=10215480&postcount=169) | ⭐ |   |   |   |   | 📝 |   |   | ⚔ |  
📙 [Give Custom Mon](https://www.pokecommunity.com/showpost.php?p=10203404) | ⭐ |   |   |   |   | 📝 |   |   | ⚔ |  
📙 [Preserve Trainer Party Order](https://www.pokecommunity.com/showpost.php?p=10192507) | ⭐⭐ |   |   |   |   | 📝 |   |   | ⚔ |  
📙 [Wonder Trade](https://www.pokecommunity.com/showpost.php?p=10357573) | ⭐ | 6 |   |   |   | 📝 |   |   |   |  
📙 [Get or Set a Pokémon's Seen/Caught flag from within a script](https://www.pokecommunity.com/showpost.php?p=10411816&postcount=302) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Check for a Specific Pokémon Species](https://www.pokecommunity.com/showpost.php?p=10213715&postcount=167) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Full National Dex](https://www.pokecommunity.com/showpost.php?p=10091614) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Use variables with setmonmove](https://www.pokecommunity.com/showpost.php?p=10237041) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Only change nicknames of self caught mons!](https://www.pokecommunity.com/showpost.php?p=10376476) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Text shortcut to print a Pokémon's nickname](https://www.pokecommunity.com/showpost.php?p=10498042) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📙 [Useful Scripting Specials+ [Pokefirered]](https://www.pokecommunity.com/showpost.php?p=10532381) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📄 [Useful scripting commands](https://github.com/pret/pokeemerald/wiki/Useful-Scripting-Specials) | ⭐ |   |   |   |   | 📝 |   |   |   |  
📄 [Dynamic Trade Names](https://github.com/pret/pokeemerald/wiki/Dynamic-Trade-Names) | ⭐ |   |   |   |   | 📝 |   |   |   |  
[⬆️](#list)

### Overworld
Anything involving the overworld.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📙 [Day/Night encounters](https://www.pokecommunity.com/showpost.php?p=10450677) | ⭐⭐ |   |   |   |   |   | 🌎 | 🎨 | ⚔ |  
📙 [Overworld Expansion](https://www.pokecommunity.com/showpost.php?p=10221532&postcount=176) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   | 💻
📄 [Dynamic overworld palette system](https://github.com/pret/pokeemerald/wiki/Dynamic-overworld-palette-system) | ⭐⭐ |   |   |   |   |   | 🌎 | 🎨 |   | 💻
📄 [Stair Warps](https://github.com/pret/pokeemerald/wiki/Stair-Warps) | ⭐⭐ |   |   |   |   |   | 🌎 | 🎨 |   | 💻
📄 [Custom Border Dimensions](https://github.com/pret/pokeemerald/wiki/Custom-Border-Dimensions) | ⭐⭐ | 3 |   |   |   |   | 🌎 | 🎨 |   |  
📙 [Fog Blending](https://www.pokecommunity.com/showpost.php?p=10222192&postcount=177) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📙 [Sideways Stairs](https://www.pokecommunity.com/showpost.php?p=10183669&postcount=121) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📙 [Adding Footprints](https://www.pokecommunity.com/showpost.php?p=10410294) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📄 [Remove Warp Fadescreen with a Flag](https://github.com/pret/pokeemerald/wiki/Remove-Warp-Fadescreen) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10372092) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📄 [Spawn an invisible Player](https://github.com/pret/pokeemerald/wiki/Spawn-Invisible-Player) | ⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📄 [Adding new overworlds](https://github.com/pret/pokeemerald/wiki/Adding-new-overworlds) | ⭐⭐ |   |   |   |   |   | 🌎 | 🎨 |   |  
📙 [Surviving Poison Outside of Battle with 1HP](https://www.pokecommunity.com/showpost.php?p=10068565&postcount=32) | ⭐ | 4 |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Implement a metatile behavior for Feebas encounters](https://www.pokecommunity.com/showpost.php?p=10343498) | ⭐ | 6 |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Let a Pokémon Forget Any Move](https://www.pokecommunity.com/showpost.php?p=10182839&postcount=119) | ⭐ | 7 |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Scripted Evolution](https://www.pokecommunity.com/showpost.php?p=10552961&postcount=414) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Pokémon with Poison Heal Unaffected by Poison in the Overworld](https://www.pokecommunity.com/showpost.php?p=10349195&postcount=256) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Changing encounter groups with map scripts](https://www.pokecommunity.com/showpost.php?p=10315616) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Curve low-leveled wild Pokemon](https://www.pokecommunity.com/showpost.php?p=10356613) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [No Whiteout After Player Loss](https://www.pokecommunity.com/showthread.php?p=10450219#post10450219) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10402238) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Randomizing the Player's party's moves](https://www.pokecommunity.com/showpost.php?p=10453539) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📄 [Speedy Pokecenter Healing](https://github.com/pret/pokeemerald/wiki/Speedy-Nurse-Joy) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📄 [Toggling Trainers "Seeing" You](https://github.com/pret/pokeemerald/wiki/Toggle-Trainer-Sight) | ⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📙 [Deactivate Wild Encounters With A Flag](https://www.pokecommunity.com/showthread.php?t=418935) | ⭐⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📄 [How to add a new ability](https://github.com/pret/pokeemerald/wiki/How-to-add-a-new-ability) | ⭐⭐ |   |   |   |   |   | 🌎 |   | ⚔ |  
📄 [Disabling Union Room check when entering Pokémon Centers](https://github.com/pret/pokeemerald/wiki/Disabling-Union-Room-check-when-entering-Pok%C3%A9mon-Centers) | ⭐ |   |   |   |   |   | 🌎 |   |   | 💻
📄 [Add a debug menu](https://github.com/pret/pokeemerald/wiki/Add-a-debug-menu) | ⭐ |   |   |   |   |   | 🌎 |   |   | 💻
📄 [Enable the Reset RTC Feature](https://github.com/pret/pokeemerald/wiki/Enable-the-Reset-RTC-Feature) | ⭐ |   |   |   |   |   | 🌎 |   |   | 💻
📄 [Triple-layer metatiles](https://github.com/pret/pokeemerald/wiki/Triple-layer-metatiles) | ⭐⭐ |   |   |   |   |   | 🌎 |   |   | 💻
📙 [Rival Nicknaming](https://www.pokecommunity.com/showpost.php?p=10211189&postcount=153) | ⭐ | 1 |   |   |   |   | 🌎 |   |   |  
📄 [Allow running indoors](https://github.com/pret/pokeemerald/wiki/Allow-running-indoors) | ⭐ | 4 |   |   |   |   | 🌎 |   |   |  
📄 [Pokecenters disregard eggs](https://github.com/pret/pokeemerald/wiki/Pokecenters-Disregard-Eggs) | ⭐ | 4 |   |   |   |   | 🌎 |   |   |  
📙 [Auto-Run](https://www.pokecommunity.com/showpost.php?p=10161076&postcount=72) | ⭐ | 4 |   |   |   |   | 🌎 |   |   |  
📙 [[Pokefirered] Auto-Run Ported](https://www.pokecommunity.com/showpost.php?p=10320873) | ⭐ | 4 |   |   |   |   | 🌎 |   |   |  
📙 [Removing Badge Checks for HMs](https://www.pokecommunity.com/showpost.php?p=10036664) | ⭐ | 5 |   |   |   |   | 🌎 |   |   |  
📙 [Flying Taxis](https://www.pokecommunity.com/showpost.php?p=10262538) | ⭐ | 8 |   |   |   |   | 🌎 |   |   |  
📙 [Fast Surfing](https://www.pokecommunity.com/showpost.php?p=10137446&postcount=59) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Running speed by default](https://www.pokecommunity.com/showpost.php?p=10541790&postcount=409) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Modifying the Start Location](https://www.pokecommunity.com/showpost.php?p=9982673&postcount=8) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Force Set Player Gender](https://www.pokecommunity.com/showpost.php?p=10036385&postcount=2) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Locktarget Scripting Command](https://www.pokecommunity.com/showpost.php?p=10346756&postcount=255) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Rock Climb](https://www.pokecommunity.com/showpost.php?p=10202403) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Grindrunning For Easier Diagonal Movement](https://www.pokecommunity.com/showpost.php?p=10202986) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Auto-read signposts](https://www.pokecommunity.com/showpost.php?p=10327708) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📙 [Allow player to change direction while moving](https://www.pokecommunity.com/showpost.php?p=10402610) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📄 [Run Custom Scripts on Trainer Sight](https://github.com/pret/pokeemerald/wiki/Trainer-Scripts) | ⭐ |   |   |   |   |   | 🌎 |   |   |  
📄 [Omnidirectional Jump Behavior](https://github.com/pret/pokeemerald/wiki/Omnidirectional-Jump) | ⭐⭐ |   |   |   |   |   | 🌎 |   |   |  
[⬆️](#list)

### Graphics
Look, feel, or display of the game. Has no bearing aside from visuals.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📄 [Forcing Battle Anims for Major fights](https://github.com/pret/pokeemerald/wiki/Forcing-Battle-Animations-for-Major-Battles) | ⭐ | 1 |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Trainer Class-Based Poké Balls](https://github.com/pret/pokeemerald/wiki/Trainer-Class-Based-Pok%C3%A9-Balls) | ⭐ | 7 |   |   |   |   |   | 🎨 | ⚔ |  
📙 [Enable the Opponent Trainers to throw Pokeball instead of dropping it directly to the battlefield.](https://www.pokecommunity.com/showpost.php?p=10546712&postcount=410) | ⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Adding a New Trainer Class](https://github.com/pret/pokeemerald/wiki/Adding-a-New-Trainer-Class) | ⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Battle music changes depending on the map the player is in](https://github.com/pret/pokeemerald/wiki/Map-Based-Trainer-Battle-Music) | ⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Trainer Backsprite Editing](https://github.com/pret/pokeemerald/wiki/Trainer-Backsprite-Editing) | ⭐⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📙 [Editing Battle Backgrounds](https://www.pokecommunity.com/showthread.php?t=419571) | ⭐⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Adding a New Trainer Image](https://github.com/pret/pokeemerald/wiki/Adding-a-New-Trainer-Front-Picture) | ⭐⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📄 [Custom Battle Transition Mugshots](https://github.com/pret/pokeemerald/wiki/Custom-Battle-Mugshots) | ⭐⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📙 [New Battle Transitions](https://www.pokecommunity.com/showpost.php?p=10085164&postcount=1) | ⭐⭐ |   |   |   |   |   |   | 🎨 | ⚔ |  
📙 [De-linking Palette Sharing Between Player Back & Front Sprites](https://www.pokecommunity.com/showpost.php?p=9961636&postcount=2) | ⭐ |   |   |   |   |   |   | 🎨 |   | 💻
📄 [Implementing ipatix's High Quality Audio Mixer](https://github.com/pret/pokeemerald/wiki/Implementing-ipatix's-High-Quality-Audio-Mixer) | ⭐⭐ |   |   |   |   |   |   | 🎨 |   | 💻
📙 [Make the Edit of the "Copyright Text" and "THE END" screen in ending credits directly done by tilemap tools](https://www.pokecommunity.com/showpost.php?p=10553303&postcount=415) | ⭐ |   |   |   |   |   |   | 🎨 |   |  
📙 [Changing Birch's Intro Pokémon](https://www.pokecommunity.com/showpost.php?p=9967857&postcount=6) | ⭐ |   |   |   |   |   |   | 🎨 |   |  
📙 [Change the title screen music](https://www.pokecommunity.com/showpost.php?p=10173627) | ⭐ |   |   |   |   |   |   | 🎨 |   |  
📙 [Remove the "Green Flash" screen of the opening's background when the pokemon logo appears](https://www.pokecommunity.com/showpost.php?p=10529424) | ⭐ |   |   |   |   |   |   | 🎨 |   |  
📙 [Skipping the Rayquaza Intro](https://www.pokecommunity.com/showpost.php?p=10170833&postcount=92) | ⭐ |   |   |   |   |   |   | 🎨 |   |  
📙 [Using Affine Animations](https://www.pokecommunity.com/showthread.php?t=419851) | ⭐⭐⭐ |   |   |   |   |   |   | 🎨 |   |  
[⬆️](#list)

### Battling
Anything involving battles, such as stats, attacks, encounters, etc.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📄 [Change Time-Based Evolution Times](https://github.com/pret/pokeemerald/wiki/Change-Time-Based-Evolution-Times) | ⭐⭐⭐ |   |   |   |   |   |   |   | ⚔ | 💻
📄 [Remove badge boosts](https://github.com/pret/pokeemerald/wiki/Remove-badge-boosts) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Set a Trainer's Pokémon's abilities](https://www.pokecommunity.com/showpost.php?p=10127338) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Make eggs hatch at level 1 instead of 5](https://www.pokecommunity.com/showpost.php?p=10154622) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Always inherit nature when holding an Everstone](https://www.pokecommunity.com/showpost.php?p=10160374) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Destiny Knot IV Inheritance Implementation](https://www.pokecommunity.com/showpost.php?p=10161151) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Power item and Destiny Knot breeding](https://www.pokecommunity.com/showpost.php?p=10488226) | ⭐ | 4 |   |   |   |   |   |   | ⚔ |  
📙 [Inherit Nature when Holding an Everstone](https://www.pokecommunity.com/showpost.php?p=10159052&postcount=68) | ⭐ | 5 |   |   |   |   |   |   | ⚔ |  
📙 [Gen 6-style Exp. Share](https://www.pokecommunity.com/showpost.php?p=10060538&postcount=26) | ⭐ | 6 |   |   |   |   |   |   | ⚔ |  
📙 [Obtain exp. points per catch [EM/FR]](https://www.pokecommunity.com/showpost.php?p=10209772) | ⭐ | 6 |   |   |   |   |   |   | ⚔ |  
📙 [Evolution moves [FireRed]](https://www.pokecommunity.com/showpost.php?p=10364471) | ⭐ | 7 |   |   |   |   |   |   | ⚔ |  
📙 [Gen. 8 Synchronize](https://www.pokecommunity.com/showpost.php?p=10097171) | ⭐ | 8 |   |   |   |   |   |   | ⚔ |  
📙 [Forced Battle Style](https://www.pokecommunity.com/showpost.php?p=9997226&postcount=17) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Managing Trainer Rematches](https://www.pokecommunity.com/showpost.php?p=10210036&postcount=151) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Switch If Specific Pokémon Has Specific Super Effective Revealed Move](https://www.pokecommunity.com/showpost.php?p=10260166&postcount=199) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Prevent Roamers From Fleeing (Emerald / Firered)](https://www.pokecommunity.com/showthread.php?p=10533514#post10533514) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Set Trainer's Levels Dynamically](https://www.pokecommunity.com/showpost.php?p=10099773) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Set Wild Pokémon's Levels Dynamically](https://www.pokecommunity.com/showpost.php?p=10100138) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10101967) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Improving Switching AI](https://www.pokecommunity.com/showpost.php?p=10263816) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Register pokémon you battle at the Battle Frontier in the Pokédex](https://www.pokecommunity.com/showpost.php?p=10271410) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Create Pokémon with Three Perfect IVs](https://www.pokecommunity.com/showpost.php?p=10410959) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Inherit moves from both parents](https://www.pokecommunity.com/showpost.php?p=10416415) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [pokeemerald: Perfect IVs while breeding](https://www.pokecommunity.com/showpost.php?p=10449489) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [[Firered] Remove the Low Health Beep](https://www.pokecommunity.com/showpost.php?p=10453039) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [REMOVING LEVEL FROM COMBAT STATISTICS EMERALD](https://www.pokecommunity.com/showpost.php?p=10521173) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📄 [Create Shiny Pokemon with a Flag](https://github.com/pret/pokeemerald/wiki/Shiny-Creation-With-a-Flag) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(Alternate Method)](https://www.pokecommunity.com/showpost.php?p=10372364) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📄 [Change Starter Pokémon](https://github.com/pret/pokeemerald/wiki/Change-Starter-Pok%C3%A9mon) | ⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Adding EVs to Trainers](https://www.pokecommunity.com/showpost.php?p=10135792&postcount=57) | ⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Improved Editing Trainer Parties](https://www.pokecommunity.com/showpost.php?p=10260418&postcount=200) | ⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Improving Switching AI #2](https://www.pokecommunity.com/showpost.php?p=10264391) | ⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
📄 [How to Create a New Regular Trainer Battle](https://github.com/pret/pokeemerald/wiki/How-to-create-a-new-regular-trainer-battle) | ⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
📄 [How to add a new Pokémon species](https://github.com/pret/pokeemerald/wiki/How-to-add-a-new-Pok%C3%A9mon-species) | ⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
📙 [Smogon Stats](https://www.pokecommunity.com/showpost.php?p=10511734) | ⭐⭐⭐ |   |   |   |   |   |   |   | ⚔ |  
[⬆️](#list)

### Code
GBA hardware or background functionality, such as RNG seeds or palette loading.

Title | <span title='⭐: Simply removing and adding particular lines OR pulling in a feature branch. ⭐⭐: Require a little more understanding of ROM hacking and pokeemerald to use successfully. ⭐⭐⭐: Can be complex and difficult to implement, should be reserved for more experienced developers.'>Difficulty</span> | <span title='Originally came from Generation _ of the main series Pokémon games.'>Gen</span> | <span title='Fixes a bug in Pokémon Emerald.'>Bug</span> | <span title='User interface of the game, such as menus, dropdowns, options, selections, etc.'>UI</span> | <span title='Anything involving items.'>Item</span> | <span title='Anything involving scripting.'>Script</span> | <span title='Anything involving the overworld.'>OW</span> | <span title='Look, feel, or display of the game. Has no bearing aside from visual.'>Gfx</span> | <span title='Anything involving battles, such as stats, attacks, encounters, etc.'>Battle</span> | <span title='GBA hardware or background functionality, such as RNG seeds or palette loading.'>Code</span>
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
📙 [Delete save file](https://www.pokecommunity.com/showpost.php?p=10264952) | ⭐ |   |   |   |   |   |   |   |   | 💻
📙 [Remove Pokemon Data Encryption](https://www.pokecommunity.com/showpost.php?p=10114674) | ⭐ |   |   |   |   |   |   |   |   | 💻
📙 [Saveblock Cleansing](https://www.pokecommunity.com/showpost.php?p=10168472) | ⭐ |   |   |   |   |   |   |   |   | 💻
📙 [[pokefirered] Remove redundant move grammar tables](https://www.pokecommunity.com/showpost.php?p=10320878) | ⭐ |   |   |   |   |   |   |   |   | 💻
📙 [[pokefirered] Native Real-Time Clock](https://www.pokecommunity.com/showpost.php?p=10391167) | ⭐ |   |   |   |   |   |   |   |   | 💻
📙 [Faster Soft Resets](https://www.pokecommunity.com/showpost.php?p=10414167) | ⭐ |   |   |   |   |   |   |   |   | 💻
📄 [Version Identification](https://github.com/pret/pokeemerald/wiki/Adding-Support-for-Connectivity-with-Other-Hacks-Whilst-Maintaining-Connectivity-with-Vanilla) | ⭐ |   |   |   |   |   |   |   |   | 💻
📄 [Enable trade with FRLG without beating the game](https://github.com/pret/pokeemerald/wiki/Enable-trade-with-FRLG-without-beating-the-game) | ⭐ |   |   |   |   |   |   |   |   | 💻
📄 [Extra save space with two lines of code](https://github.com/pret/pokeemerald/wiki/Extra-save-space-with-two-lines-of-code) | ⭐ |   |   |   |   |   |   |   |   | 💻
📄 [Uniquely Shuffle Arrays](https://github.com/pret/pokeemerald/wiki/Uniquely-Shuffle-Array) | ⭐⭐ |   |   |   |   |   |   |   |   | 💻
📄 [Debugging using printf](https://github.com/pret/pokeemerald/wiki/Debugging-using-printf) | ⭐|   |   |   |   |   |   |   |   | 💻
[⬆️](#list)