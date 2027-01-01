## Amiga Kick Off 2 Graphics Restyle ALL-IN-ONE
![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/ANCO_BILLBOARD_MOCKUP_BIG_x2-amiga.png?raw=true)
##### Based on Kick Off 2 Competition Version v1.40 by Steve Camber
##### https://kickoff2.com/#ko2cv
##### https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga
##### https://ko-gathering.com/
##### https://koney-scanlines.tumblr.com/post/811285410600960000/kick-off-2-2026-graphic-restyle-wip-screenshots
---------------------------------------------
### NEW STUFF

#### NEW SPLASH SCREEN

Based on the original 1986 photo of [Hugo Sánchez](https://ratings.kickoff2.com/boxart.php), now in **4096 colours**.

#### OTHER PITCH

A new screen for loading pitches. All the pitches from v1, v2 and v3 are now on a single **Pitch Disc**.

- Set PITCH to `RANDOM` in the usual OPTIONS screen to play on a random pitch from the Pitch Disc.
- While PITCH is set to `RANDOM`, use the OTHER PITCH screen to choose which pitches to leave out of the random selection.
- All pitches have been reworked and fixed.
- The **goal nets** look better, with fixes to their shape and colour. They now correctly cover the entire goal area.

> A World Cup Pitch Disc, with pitches from the World Cups, will probably follow.

#### KIT DESIGN

A new kit design screen. The **Program Disc** now holds all the kits from v1, v2 and v3, plus an extra one.

##### Kits

- All kits have been cleaned up, removing stray pixels and small errors.
- The Synturf pitch no longer needs a special kit with blue shadows: the shadow colour is now taken from the current pitch palette.

##### Previews

- The kit preview now shows the correct ball colour for both teams.
- Kits that borrow a colour from the other team are now previewed correctly.

##### Ball and scanner

- A new `BALL` button switches between four ball designs: KO1, KO2 and two mixed versions.
- The scanner has been improved and shows the correct ball colour again.

##### Goalkeepers

- A new `KEEPER` button switches between three goalkeeper kits. The choice is for both teams.
- **STANDARD** (default): the shirt has the shadow colour of the pitch, usually dark green, and the cuffs have Team B's secondary colour.
- **KIT COLOURS**: the shirt has Team B's secondary colour and the cuffs have Team A's primary colour.
- **INVERTED**: a black shirt with lines in Team B's secondary colour and cuffs in Team A's primary colour.

##### Changing them during a match

- Press `ESC`, then `SHIFT + B` for the next ball or `SHIFT + K` for the next goalkeeper kit.
- `SHIFT + RIGHT` or `LEFT` chooses a kit colour (Team A primary, Team A secondary, Team B primary, Team B secondary); it blinks. `SHIFT + UP` or `DOWN` changes it.
- The match stays stopped, so you can press them as often as you like. Press `ESC` again to go on.

#### STEREO MODE

Team A is on the **left**, Team B is on the **right**.

- **Ball:** when a player touches the ball, the sound comes from the left for Team A and from the right for Team B.
- **Goal:** when a team scores, the cheer comes from that team's side.
- **Own goal:** you hear a disappointed crowd on the side of the team that scored it.
- **Match won:** the winners' side celebrates with a chant and fast drums, also after a golden goal or a penalty shoot-out. The result screen waits until the chant is over. To skip it, press `ESC`, then `RETURN`.
- **Corners and free kicks:** the chants come from the side of the team taking the kick.
- **Penalty:** there is a new chant, also from the side of the team taking the kick.
- **Throw-in:** the whistle comes from the side where the ball went out.

---------------------------------------------

This HACK started with edits to graphic assets only. The ALL-IN-ONE version also changes the game code: the OTHER PITCH and KIT DESIGN screens, RANDOM pitch, STEREO MODE, the scanner, the goal nets and the splash screen all need patches to the program. As before, the team colours palette, default kits, default team colours and pitch names are changed too, and the CV option "ALL PITCHES NORMAL" is forced on.

It is BASED on CV 1.40, and the code patches work with that version only.

#### v1.1 Update
The main reason for this update is to support CV 1.39 by employing a mechanism developed by Steve Camber which enables current and future versions of this package to be updated and based on current and future CV releases in a quick and easy way. When a new CV will be published it will take literally a minute to update the restyle to be based on it, without having to hack into binary.
Secondary reasons for the update is a general fix of sprite sheets, substitution of kit 3 and 6 and re-enabling small pre-match icons.

---------------------------------------------
### KITS
We need to explain a bit how KO1 graphics are organised: the game runs on a 16-colour screen; 8 colours are reserved for the pitch and 8 for players + the ball. 
These 8 are assigned as follows:
1. Transparency
2. Player hair (Black)
3. Player skin (pink)
4. Team A primary colour (red)
5. Team B primary colour (blue)
6. Both teams' secondary colour + ball (white)
7. Goalkeeper main colour (light green)
8. Shadows (Dark Green)
   
In KO2, in order to add a secondary colour for each team, the luminosity of the ball and player skin colours were changed so that the skin was so bright and the ball so reddish their colours matched. Then the goalkeeper's light green shirt was darkened so that it matched the colour for the shadow. This way an extra colour for each team shirt was made available.  

Visually, this sucks. Every kit involving some white makes no sense, as everything is now white on white. But thinking about when this was done, it makes perfect sense from a commercial perspective. 1990 was the year of Italy WC and being able to mimic more closely any team colours was a game changer for a football game. This also opened the way to more expansion data discs, so a definitely a commercial goal. But today, we play mostly with yellow and blue shirts, so I think it’s time to restore graphics from KO1 era!

Basically player reskin logic is based on reverting back to somehow colours were managed in Kick Off 1 :) 

#### KITs are modified as follows. The ball gets its color from Team A secondary, the goalkeepers get theirs from Team B secondary and Team A primary when `KEEPER` is set to KIT COLOURS or INVERTED.
There are 16 KITs now, the same for Team A and Team B. The numbers follow the KIT DESIGN screen and the diagram below: 1 to 8 in the upper row, 9 to 16 in the lower row.
1. KICK OFF 1 REV.: Kick Off 1 KIT with reversed colors, secondary on the shirt and primary on the pants
2. KICK OFF 2: Primary shirt, secondary collar and pants
3. CV MONOCHROME: Standard competition default kit. Primary shirt, black pants, collar borrowed from other team's primary color
4. CONTRAST SLEEVES: Primary shirt, black and secondary sleeves, secondary pants
5. SASH + SLEEVES: Primary shirt, secondary sash and sleeves, black pants
6. STRIPES + 3RD COLOUR: Vertical stripes in both colors, collar and pants borrowed from other team's primary color
7. STRIPES: Vertical stripes in both colors, black pants
8. HOOPS + SLEEVES 1: Black and primary hoops, secondary sleeves, primary pants
9. SASH: Primary shirt, secondary sash and pants
10. SLEEVES + PANELS: Primary shirt, black and secondary sleeves, black pants with secondary panels
11. SASH + SLEEVES REV.: Secondary shirt, primary sash and sleeves, black pants with primary panels
12. NORWAY: Primary sleeves and pants, stripes in secondary and other team's primary color
13. HOOPS + SLEEVES 2: Black and primary hoops, sleeves in both colors, primary pants
14. SOCKS+SHORTS 3RD COL.: Primary shirt, secondary socks, collar and pants borrowed from other team's primary color
15. STRIPES MONOCHROME: Black and primary vertical stripes, primary pants
16. HALF SHIRT: One half secondary and one half black, primary sleeves and pants

GOALKEEPERS: Kick Off 1 sprites, in three colour versions. Choose one with the `KEEPER` button in the KIT DESIGN screen.

However these descriptions should not be taken as absolute because a lot of "creativity" was added to designs. Some kit may have a few differcences between Team A and B. Use the following diagram as a reference.

#### KITS diagrams
![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/kits.png?raw=true)


---------------------------------------------
### TEAM COLORS
Available colours from which to choose have been updated. Some colours changed and others were replaced with new ones.
#### new KIT colour palette
![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/Team_Colors.png?raw=true)


---------------------------------------------
### BALL
There are four ball designs. Choose one with the `BALL` button in the KIT DESIGN screen:
+ NO SPOTS: the original sprite from KO1. The old design was much cleaner and made better sense.
+ WITH SPOTS: the KO2 ball, with spots at any height. This is the default ball.
+ MIXED MODE V1: the KO1 ball near the ground, the KO2 ball with spots when it is high in the air. At ground level, we assume spots are too small to be seen.
+ MIXED MODE V2: same idea as V1, but with redrawn spots.

Colours working nicely for ball are canonical white, light grey, yellow, orange and brown (early soccer leather balls).  
It's technically possible to have a green ball, maybe not a good idea :)

![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/new_ball2x.png?raw=true)


---------------------------------------------
### PITCHES
**CV Option ALL PITCHES NORMAL is _ENABLED_  by default.**  
New designs are for visuals only; different behaviours of pitches are unwanted. 

All designs were made on a real Amiga with CRT, to ensure the best visual results for the real world. Because you're not using an emulator, right?!!!

The **Program Disc** has eight pitches, and the **Pitch Disc** has 20.

#### Program Disc: normal pitches become: 
+ Competition Version v1
+ Horizontal Stripes
+ Soggy restyle
+ Player Manager restyle

#### Program Disc: Final Whistle pitches become:
+ Competition Version v2
+ Amiga billboards :)
+ Wembley restyle
+ Competition Version v3

#### Pitch Disc: the eight pitches above, plus:
+ Pitch 13 (from KO2 online)
+ Squares (Player Manager based)
+ Pitch 18 (from KO2 online)
+ Dried (Soggy after a sunny Summer :)
+ Classic restyle
+ Muddy
+ Bright
+ Synturf (blue pitch)
+ Oslo 2026
+ Wornout
+ Vertical Stripes
+ Tidy


![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/pitch_tiles.png?raw=true)

KickOff2Online version of these designs will also be available. 


------------------------------------------------------------
### OTHER ASSETS
+ Corner selectors are taken from KO2. Again, the old design made much more sense.
+ A newly designed loading screen.


------------------------------------------------------------
### TOOLS USED
* KO2PitchEditor 1.0 by Steve Camber
* DINO DINI FILE SYSTEM TOOLS v1.1.0 (needed to compile to .ADF files from this repo)
* Online Tileset Extractor by André Michelle
* IRA V2.11 ReAssembler (Amiga)
* Cloanto Personal Paint (Amiga)
* IFF-Arranger (Amiga)
* Photoshop CS6
* Vasmm68k_mot
* rndPdat.py
* combine_iff.py
* addDefHeaders.py
* applySineSlice.py
* generateGrassTexture.py
* findUnusedTilesPdat.py
* generateUnusedTilesMask.py
* pp2copper.rexx
* WinUAE 6.0.3

------------------------------------------------------------
### THANKS TO
Alkis Polyrakis, which can be only described as a KickOff veteran, for betatesting the game and giving importat feedback.
Steve Camber, which can be only described as a KickOff hero, for all the collaboration and support.


------------------------------------------------------------

![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/three-colors-kit.png?raw=true)

![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/KO2CV137_GFX_012.png?raw=true)

![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/KO2CV137_GFX_001.png?raw=true)

![alt text](https://github.com/KONEY/ko2-gfx-restyle-v1-adf-amiga/blob/main/imgs/KO2CV137_GFX_014.png?raw=true)








