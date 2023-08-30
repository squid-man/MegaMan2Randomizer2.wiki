This is the current step by step tutorial on how you add custom sprites to the randomizer program. 

# Table of Contents
     Helpful Programs
     Creating Custom Sprites
     YYCHR Known Graphic Address Locations
     Sprite Color Editing
     Creating a .ips File
     Adding to the Randomizer Program

# Helpful Programs
      YYCHR
      Capcom Sprite Assembler (CSA)
      flips
      FCEUX
      Microsoft Visual Studio

# Creating Custom Sprites
Make sure to make backups of your base roms.
 Open 3 instances of YYCHR. 
- In the first instance you will need to open the base rom of Mega Man 2. Click on File, Save as, make a copy and name it whatever you are going to be editing. (example: If you are going to be adding protoman over megaman, save as "protoman"). 

- In the second instance, you will open the base game once again, to use for a reference while creating art. 

- In the third instance, you will create your art, to copy paste to the first instance.

# YYCHR Known Graphic Address Locations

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

Menu Border?
024410

- Castle
025010

# Sprite Color Editing

# Creating a .ips File

# Adding to the Randomizer Program


***
