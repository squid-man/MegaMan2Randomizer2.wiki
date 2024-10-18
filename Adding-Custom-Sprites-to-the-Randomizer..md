This is the current step by step tutorial on how you add custom sprites to the randomizer program. 

There is an older youtube video of how to port custom sprites, and how to color edit and make the .ips file for sharing that can be found https://www.youtube.com/watch?v=hIA7JsbGG-Q
Check the videos description for another tutorial about NES palette swapping and color editing. 

This step by step is the more detailed version of that video, with additional tools and information, including actually adding your creations into the randomizer. 

# Table of Contents
### [Helpful Programs](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#helpful-programs-1)

### [Creating Custom Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#creating-custom-sprites-1)

### [Sprite Color Editing](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#sprite-color-editing-1)

### [Creating a .ips File](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#creating-a-ips-file-1)

### [Adding to the Randomizer Program](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-to-the-randomizer-program-1)

# Helpful Programs

 [YYCHR](https://www.romhacking.net/utilities/119/)

 [Capcom Sprite Assembler (CSA)](https://www.romhacking.net/utilities/983/) 

 [flips](https://www.smwcentral.net/?p=section&a=details&id=11474)

 [FCEUX](https://fceux.com/web/download.html)

 [Microsoft Visual Studio](https://visualstudio.microsoft.com/downloads/)

# Creating Custom Sprites
Make sure to make backups of your base roms.
 Open 3 instances of YYCHR. 
- In the first instance you will need to open the base rom of Mega Man 2. Click on File, Save as, make a copy and name it whatever you are going to be editing. (example: If you are going to be adding protoman over megaman, save as "protoman"). 

- In the second instance, you will open the base game once again, to use for a reference while creating art. 

- In the third instance, you will create your art, to copy paste to the first instance.

 ** When creating graphics swaps for Mega Man, you might want to use Capcom Sprite Assembler(CSA) to help. CSA allows you to view Mega Man, and his animations. It also allows you a better idea of what colors to change Mega Man to. More on the usage of this in the Sprite Color Editing section. 

## YYCHR Known Graphic Address Locations
These Graphics Address Locations will be found in the bottom left corner of YYCHR. This list helps find Graphic locations to edit.

Original File:
[graphics_locations.txt](https://github.com/squid-man/MegaMan2Randomizer2/files/12471259/graphics_locations.txt)


- Mega Man Weapon Get

Weapon Get Head
1B210
Weapon Get Lower Body
01DD10
Weapon Get Legs
01DF10
Weapon Get Face and Chestplate
01EE10

- Mega Man Ending Anim

Ending Screen Empty Helmet
009510
Ending Walk Anim 1
015710
Ending Helmet Flash Anim
015C10
Ending Walk Anim 2
1B210
The Rest of Ending Helmet
01DF10


- Item 1-2-3
001B10

- Heat Stage Graphics
002010

- Wily 1 Stage Graphics
002A10
003010 last 4,  yellow climb bottom right of stage
003110 first 8, yellow climb bottom right of stage


- Atomic Chicken
005010

- Telly
005310

- Proptop
005410

- Pierrobot
005610

- Monking
005810

- Pipi
005C10

- Air Stage (Mostly Platform Goblin)
006010

- Platform Goblin and Cloud/Platform Graphics (Air Stage)
006110 blocks 5-end of row
006710 blocks 13-16

- Moving Clouds Background (Air Stage)
006310 blocks 5-end of row
006510 blocks 5-end of row
006710 blocks 5-12

- Air Stage Platforms
006910 blocks 5,6,7,8'

- Wily 2/3/4 background tiles
006A10
006C10 last 8 (spikes)
006D10 1-8 (background tiles)
006E10 animated wheel/gear on wall
007210 pico wall? (not pico it'self just surrounding background)

- Fan Fiend
009010

- Neo Metall
009210

- Batton
009310

- Quick Laser Beam(end)
009410 *last 4 squares

- Ending Screen Empty Helmet
009510

- Dr Light Weapon Get
009610

- M-445
009710

- Robbit
009810

- Kerog(frog)
009B10

- Bubble Stage Platforms
009D10 - 9 spaces over

- Shrink(shrimp)
009E10

- Wood Stage Graphics
00A010
00A410 (grass, last 4)

- Wily 3 Spikes
00AB10 (last 4)

- Wily 6 Graphics
00B010

- Mole(drill)
00D010

- Sniper Joe & Armor
00D110

- Crash/Wily4 Elevator
00D510 *last 5 squares

- Shotman bullet
00D610

- Yoku blocks
00D710

- Shotman
00D810

- Crabbot
00DB10

- Claw(falling crab)
00DD10

- Blocky
00DE10

- Springer
00DF10

- Crash Wall
00DF10 (last block)

- Bubble Stage Graphics
00E010


- Bubble Spike/Weapon Get Head
011710

- Crusher/Schworm
011E10

- Quick stage
012010

- Quick Laser Beam (body)
012110 blocks 5,6,7,8

- Wily 5 sign
013010

- Changkey
011010

- Big Fish(Wily3)
011410

- Big Fish(Bubble stage)
011C10

- Splash grahpic?
011F10

- Friender(HotDog)
011810

- W5 background graphics
013010

- Boss Select Graphics
015010

- Ending Walk Anim 1
015710

- Mega Man Weapons
015810

- Ending Helmet Flash Anim
015C10

- Pico Pico
015D10

- Flashman Stage
016010 (first 2 rows, background texture. except last 4 blocks.
016210 (floor/ledges ect)


- Crashman
016E10

- Metalman
00F010
016A10

- Airman
016B10
01AA10

- Heatman
019810

- Flash
019E10
01D610
01DE10

- Metalman Stage
01A010 (Pillars)
01A110 (Conveyer 5,6,7,8)


- Woodman
01AC10


- Dragon Block's
01EE10

- Weapon Get Background Tiles
020010

- Wily Bossroom Sign
020F10 (character select)
024310               (layout --->)        1  2  3  4        1 5 2 6 3 7 4 8 9 13 10 14 11 15 12 16
                               	          5  6  7  8
                                          9 10 11 12
                                          13 14 15 16


- Weapon Get Head/Ending Anim 2
1B210

- Quickman
01D010

- Bubbleman
01D810

- Weapon Get Lower Body
01DD10

- The Rest of Ending Helmet
Weapon Get Legs
01DF10

- Crash Stage
01E010

- Weapon Get Face and Chestplate
01EE10

- Intro
019010

- Wily Emblem Castle Screen (last 5)
019610

- Castle Lines and Skulls
019710

- Boo Beams and crash gate in boobeam room (Last 7)
019710

- Ending walk anim
01B210 

- Pico Pico
015D10

- Weapon Get Background
020010

- Character Select Background
020A10

- Wily graphics locations
001C10 (Alien)
015310 (Machine)
019410 (Castle Screen)   FCEUX Hex Editor Rom File Color Location Line 035BB0
023A10 (Ending)

- Wily Machine
023010

- Bubble Spikes
011710
024110

- Ladder?
024010 

- Boss gate
024210

- Menu Border?
024410

- Castle
025010

# Sprite Color Editing

I want to start this section off by saying, the color editing can be tedious, as the addresses per item are not all known currently. This is very much a trial and error process, but it does work mostly with patience. I would also like to mention, for purposes of the randomizer, only palettes that are not randomized are worth going through this process for, or if you intend to have your .ips file used in the future with a rom hack of vanilla Mega Man 2.

NES Color Palette Hex Values:

![nes-color-palette](https://github.com/squid-man/MegaMan2Randomizer2/assets/70486726/c55e5425-04f4-4cf7-a0a5-92f0e36924f4)


## In FCEUX
Open your edited rom. You will want to open the Hex Editor and the PPU viewer under the debug menu. 
### Using the Hex Editor/PPU Viewer 
- Go to the View menu and set it to ROM FILE
- Use the PPU viewer to get a better understanding of the exact color palette in the base rom that you want to replace, by hovering over each palette and matching it to what is on the screen. To note each palette is separated to 4 colors.
- Go to the Edit menu, and use the "Find" function to find your desired colors to edit.  (This can be a tedious process full of trial and error. Make sure to save as, make backups, revert when needed, ect. )
- Use the NES Color Palette Hex Values chart above to match what color values you desire and replace them in each spot you find. Again, This is full of trial and error to pinpoint the addresses you want. Use save states to find each instance of your edits, and play through the rom thoroughly to make sure you are replacing the right colors and you are not messing up anything else in the rom. To be certain, replace one palette at a time, save, reload the rom and find your edits. Rinse. Wash. Repeat.
- Save Rom as. Backup your work. 

## Using Capcom Sprite Assembler (CSA)
Capcom Sprite Assembler is mostly used to pinpoint desired Mega Man palettes, and make small edits using color. You can also move the pieces that the assembler puts together, however this is VERY risky and can cause crashing in the game. To note, even swapping the colors in CSA, you will still need to go into the rom file using FCEUX and replace the colors in Hex using the process from above. CSA can be used in conjunction with YYCHR using a "reload" feature on both CSA and YYCHR to help create Mega Man Custom Sprites. 

- Open your edited rom.
- Select Mega Man 2 as the game you want to assemble
- Swap the colors to the desired color palettes (this will not save on your rom, but is used for reference while building custom sprites)
- Make edits as needed
- Check the "Animate" check box to see how your Custom Sprite will animate
- Save Rom as


# Creating a .ips File

## Using flips
Flips is a program that allows you to create .ips patches, or use .ips patches to patch roms. For the purposes of the randomizer we use it to create patches that can be added to the randomization.
- Open flips. Click on "Create patch"
- Select Original Unmodified rom. In this case, Mega Man 2.nes
- Select Edited rom.
- Save as YourCustomGraphicCreationName.ips

# Adding to the Randomizer Program

 To add to the randomizer program, a basic understanding of C# will help you go a long way. Microsoft Visual Studio helps, as it will allow you to create test builds to make sure your sprites are making it into randomization. The process here is a little different depending on what you are trying to add, but mostly overall the same. 

Here is a youtube video tutorial I made roughly going over the process https://www.youtube.com/watch?v=X1SKigq9V2c

 

## Section Overview
   - [Using Microsoft Visual Studio](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#using-microsoft-visual-studio)
   - [Adding Character Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-character-sprites)
   - [Adding Hud Elements (Health and Weapon Energy bars)](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-hud-elements-health-and-weapon-energy-bars)
   - [Adding Fonts](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-fonts)
   - [Adding Boss Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-boss-sprites)
   - [Adding Enemy Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-enemy-sprites)
   - [Adding Environment Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-environment-sprites)
   - [Adding Menu and Transition Screens](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-menu-and-transition-screens)
   - [Adding Pickup Sprites (Item/Health Refills)](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-pickup-sprites-itemhealth-refills)
   - [Adding Weapon Sprites](https://github.com/squid-man/MegaMan2Randomizer2/wiki/Adding-Custom-Sprites-to-the-Randomizer.#adding-weapon-sprites)
   
Original Editing Instructions .txt File [RandomizerEditingInstructions.txt](https://github.com/squid-man/MegaMan2Randomizer2/files/12471924/RandomizerEditingInstructions.txt)

### Using Microsoft Visual Studio
First of all, You are going to want to download/open the dev build of the randomizer in visual studio.
![1](https://github.com/user-attachments/assets/b935208c-e120-4c60-a301-15adb931b432)
![2](https://github.com/user-attachments/assets/97e29178-a9c1-4266-8692-caa90c7ae476)
![3](https://github.com/user-attachments/assets/0487cc82-444d-4540-9cac-a9187826d090)

Once you do this You will want to set RandomizerHost.csproj to your startup item.  This will be where you click to launch your build of the Randomizer for testing.
![4](https://github.com/user-attachments/assets/20861d8e-7e42-4e22-80ec-e7898966fd69)

You might have to set it by "configuring startup project" the first time.
![5](https://github.com/user-attachments/assets/93811a33-973e-4997-97c9-5f03ce868c1e)

To do this, click the dropdown menu on the side of the button
![6](https://github.com/user-attachments/assets/b56cc341-6a71-4ee9-bf7a-44034ddc8c56)

To note, I usually rebuild when adding new code before launching to help refresh all the newly added code
![7](https://github.com/user-attachments/assets/72210118-acfa-4154-a944-c995968962a2)

Using the Solution Explorer, you will want to navigate to what you are adding, and open the files.  You will copy/paste/change code as necessary to add in your creations. To note, You might not need to manually code everything, as some items when adding to the resource folders will code themselves. You will still need to manually add (copy/paste/change) to the randomization list, after you upload your file in most cases, so the randomizer will add your file into randomization.

### Adding Character Sprites

 - MM2RandoLib>Resources>SpritePatches>Characters - add ips patch
![RandoEditInstructions](https://github.com/user-attachments/assets/fe6b2911-8e59-4445-8af1-e504f26753ad)

 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

 None Remove="Resources\SpritePatches\Characters\Example\PlayerCharacter_Example.ips" /
![image](https://github.com/user-attachments/assets/bf00377f-5eba-4d5c-aab7-708ba1b2e8dd)

- MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Characters\Example\PlayerCharacter_Example.ips" /
![image](https://github.com/user-attachments/assets/bc72ed8f-28cc-486e-8a36-c13959bb6bd2)

 - MM2RandoLib>Settings>Options>PlayerSpriteOption.cs - add code (copy/paste/change)
![Character2](https://github.com/user-attachments/assets/295a22f3-d6df-4b74-a0de-dcf22ff37c57)

 - Add PlayerCharacter_XXXXX.png to RandomizerHost>Assets>PlayerCharacterSpritePreview
![RandoEditInstructions2](https://github.com/user-attachments/assets/42087b9b-82d9-4c34-99ad-ef64d05fc5c7)

 - Adjust .png file to 168x168 (using a photo editing program)
![Character3](https://github.com/user-attachments/assets/c0ed40d7-0ce8-485e-b515-cae7284c2d2d)

 - RandomizerHost>RandomizerHost.csproj - add code (copy/paste/change)
![image](https://github.com/user-attachments/assets/41ec39b6-ed82-4d9a-90df-d7d3511e1a65)


### Adding Hud Elements (Health and Weapon Energy bars)
 
 - MM2RandoLib>Resources>SpritePatches>HudElements - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\HudElements\HudElements_Example.ips" /
![image](https://github.com/user-attachments/assets/24298422-e46f-4470-8a9b-08a1f937e1fa)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\HudElements\HudElements_Batman.ips" /
![image](https://github.com/user-attachments/assets/7c9ed4e8-9b57-4a9c-adc9-7da9a3ee7fa6)

 - MM2RandoLib>Settings>Options>HudElementOption - add code (copy/paste/change)
![image](https://github.com/user-attachments/assets/7fd459ce-340b-4c8d-a69a-d624a0d34450)


### Adding Fonts 

 - MM2RandoLib>Resources>SpritePatches>Fonts - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Fonts\Font_Example.ips" />
![image](https://github.com/user-attachments/assets/5d0335a4-9063-4263-8690-780fe5f373cb)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Fonts\Font_Example.ips" /
![image](https://github.com/user-attachments/assets/a4543f07-c178-41a6-a4d8-55ac1112179d)

 - MM2RandoLib>Settings>Options>FontOption - add code (copy/paste/change)
![image](https://github.com/user-attachments/assets/e936d78b-2999-4cb5-a46c-6f176db44fc4)


The Following sections should all be the same process, with different paths 

### Adding Boss Sprites
 - MM2RandoLib>Resources>SpritePatches>Bosses - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Bosses\AirMan\AirMan_Example.ips" /
![Bosses](https://github.com/user-attachments/assets/7ff1e4bb-acf1-48fe-a8c6-0d17273d51fa)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Bosses\AirMan\AirMan_Example.ips" /
![image](https://github.com/user-attachments/assets/1b461469-e4d6-49f8-9f35-a173ffdfbecc)


### Adding Enemy Sprites

 - MM2RandoLib>Resources>SpritePatches>Enemies - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

<None Remove="Resources\SpritePatches\Enemies\FlyBoy\FlyBoy_Example.ips" />
![Enemies](https://github.com/user-attachments/assets/1bd67e68-dee6-4955-818c-dc4a0eca461f)

- MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Enemies\FlyBoy\FlyBoy_Example.ips" /
![image](https://github.com/user-attachments/assets/adfa0500-226e-4900-b55f-89517b7c6639)


### Adding Environment Sprites
 
 - MM2RandoLib>Resources>SpritePatches>Environment - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Environment\BossDoors\BossDoors_Example.ips" /
![Environment](https://github.com/user-attachments/assets/5266d151-5b65-47c1-8d75-d54e1423e6bc)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

 EmbeddedResource Include="Resources\SpritePatches\Environment\BossDoors\BossDoors_Example.ips" /
![image](https://github.com/user-attachments/assets/6ae9779f-4066-4358-9f47-ad507c584bc5)



### Adding Menu and Transition Screens

 - MM2RandoLib>Resources>SpritePatches>MenuAndTransitionScreens - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\MenusAndTransitionScreens\CastleScreen\Castle_Example.ips" /
![Menus](https://github.com/user-attachments/assets/323f92d6-f369-4e36-a047-782ff3762b8d)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\MenusAndTransitionScreens\CastleScreen\Castle_Example.ips" /
![image](https://github.com/user-attachments/assets/4794689a-0262-4f6e-a912-278c32d5ef1c)



### Adding Other Sprites

 - MM2RandoLib>Resources>SpritePatches>Other - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Other\Example.ips" /
![Other](https://github.com/user-attachments/assets/de32ca8c-3d06-40ac-8b96-19f4ac06ff80)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Other\Example.ips" /
![image](https://github.com/user-attachments/assets/ca92c9f1-4c7d-4a01-b2ee-171953d020a0)



### Adding Pickup Sprites (Item/Health Refills)

 - MM2RandoLib>Resources>SpritePatches>Pickups - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Pickups\HealthAndWeaponEnergy\HealthAndWeaponEnergy_Example.ips" /
![Pickups](https://github.com/user-attachments/assets/a6cf8a6d-6605-4390-bc77-bb4614f22943)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Pickups\HealthAndWeaponEnergy\HealthAndWeaponEnergy_Example.ips" /
![image](https://github.com/user-attachments/assets/c1ffdeff-d2a4-4ab2-bd5c-0c2cd91714e2)



### Adding Weapon Sprites

 - MM2RandoLib>Resources>SpritePatches>Weapons - add ips patch
 - MM2RandoLib>MM2RandoLib.csproj - add "None Remove" code (copy/paste/change)

None Remove="Resources\SpritePatches\Weapons\AirShooter\AirShooter_Example.ips" /
![Weapons](https://github.com/user-attachments/assets/eb034cbb-e3b4-41d0-a591-421641ed639f)

 - MM2RandoLib>MM2RandoLib.csproj - add "Embedded Resource" code (copy/paste/change)

EmbeddedResource Include="Resources\SpritePatches\Weapons\AirShooter\AirShooter_Example.ips" /
![image](https://github.com/user-attachments/assets/8a61345d-a606-4def-bb1f-838ace966a83)




