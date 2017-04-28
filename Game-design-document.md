Contains things how we have designed our document.

# 0 Consept game for pitch
Turn based strategy story game where there is 2 teams in every fights.
Turns are changed based on what character on table is first ready and hits full charge time gauge and it empties based on action.
Charge time is filled with characters own speed each loop when no one has a turn.
The fights follow the story course, discussed that moving between fights could be done using a map and/or traveling in terrain with free movement.
Game contains reality break attack, which is an ability that turns deadly world/board affinity to nothingness.
It can be used when the character has taken certain amount of damage.

The gameplay is based of Final Fantasy Tactics. [Video of gameplay](https://www.youtube.com/watch?v=SQX1fbRh6XQ).

# 1 Information about basic game desing document...

This document should contain:
* Story
* Characters
* Level/environment design
* Gameplay
* Art
* Sound and Music
* User Interface
* Game Controls

A game design document may be made of text, images, diagrams, concept art, or any applicable media to better illustrate design decisions. Some design documents may include functional prototypes or a chosen game engine for some sections of the game.

Although considered a requirement by many companies, a GDD has no set industry standard form. For example, developers may choose to keep the document as a word processed document, or as an online collaboration tool.
The purpose of a game design document is to unambiguously describe the game's selling points, target audience, gameplay, art, level design, story, characters, UI, assets, etc.[10][11] In short, every game part requiring development should be included by the developer in enough detail for the respective developers to implement the said part.[12] The document is purposely sectioned and divided in a way that game developers can refer to and maintain the relevant parts.


# 2 The document

## 2.1 Structure
* [Story](##Story)

## 2.2 Story
We recommend you look [Story page](https://github.com/JAMK-GameDev/game-development-project-2017-team-3-5/wiki/Story) for more about this
## 2.3 Characters
### 2.3.1 Main characters
#### 2.3.1.1 Children 1
Name: To be desided
Class: Hero
Alignment: Idealist
Appears: Scene 1

#### 2.3.1.2 Children 2
Name: To be desided
Class: Scholar
Alignment: Pragmatisk
Appears: Scene 1

#### 2.3.1.3 Children 3
Name: To be desided
Class: Gunslinger
Alignment: Justice
Appears: Scene 1

#### 2.3.1.4 Fantasia Fairy
Name: Dess
Class: Fantasia Fairy
Alignment: Good?
Appears: Scene 1, 2, 5, 6, 7, 10, 11, 12 ...

### 2.3.2 Kingdom
#### 2.3.2.1 Lord
Name: To be desided
Class: Lord
Alignment: Evil?
Appears: Scene 4

#### 2.3.2.2 Insiquitor
Name: To be desided
Class: Insiquitor
Alignment: Evil? Maybe Faith?
Appears: Scene 9

#### 2.3.2.3 Duke
Name: To be desided
Class: Aristocrat
Alignment: Evil?
Appears: Scene 16

#### 2.3.2.4 Crown prince
Name: To be desided
Class: Prince (variant of Lord)  (Optional?)
Alignment: Evil?
Appears: Scene 18

### 2.3.3 Regular enemies
#### 2.3.3.1 Soldiers
Name: To be desided
Class: Crossbowman, Captain, Knight, Cavalry
Alignment: To be desided
Appears: Scene ...

#### 2.3.3.2 Priests
Name: To be desided
Class: Priest, Mage, Healer, Alchemist(medic), Sorcerer
Alignment: To be desided
Appears: Scene ...

#### 2.3.3.3 Rogues
Name: To be desided
Class: Archer, Assassin, Pickpocker, Trickster
Alignment: To be desided
Appears: Scene ...

## 2.4 Level/environment design
### Scenes
Scenes are saved in Assets/Scene folder in their own Scene number folder.
When new version of the scene is made, new Scene with new number is made there.
Make a list of object you use and list of things that could happen to make it easier to arrange what to add next.
From 0.1 to 1.0 or 2.0 etc. 1.0 means its a release, 0.1 is a point where certain point of scene has been achived.

#### Scene 1: Childrens Roleplay Fight
#### Scene 2: Arrival to Fantasia
#### Scene 3: Fight to meet the lord (Optional)
#### Scene 4: Fight against lord
#### Scene 5: Return to Earth
#### Scene 6: Return of Fantasia Fairy
#### Scene 7: Back to Fantasia
#### Scene 8: Travel to meet the Insiquitor (Optional)
#### Scene 9: Fight against Insiquitor
#### Scene 10: Return to Earth II - Speculation
#### Scene 11: Fantasia Fairy Dear's return
#### Scene 12: Village next to kingdom
#### Scene 13: Travel to meet the ministers
#### Scene 14: Split up
#### Scene 15: Party of one - Here I come Duke
#### Scene 16: Justice is served!
#### Scene 17: Party of two - Here we come Crown Prince
#### Scene 18: Meeting with the crown prince
#### Scene n...: More to come. It's just so hard to get it done in time...


## 2.5 Gameplay
### 2.5.1 Assets added
#### Turn based combat framework [Unity Assetstore](https://www.assetstore.unity3d.com/en/#!/content/50282)
#### Equipment asset TODO link to be added... (Optional)

### 2.5.2 Travel gameplay
You move around, either freely in 3D space or using a map.

### 2.5.3 Fight gameplay
#### 2.5.3.1 Movement
Movement happens in a table with rows and columns.
Characters get turn when their CT fills to 100.
CT adds up when no one has a turn.
    
To move you select an action that character does from a list:
* Move
    * Allows you to move to certain position in grid, returns you back to this screen after.
* Action
    * Allows you to use powerful skills or items. Ends turn.
* Wait
    * Ends turn.
    
When you select an action, you get additional selection window:
* Attack
    * Attack with your weapon doing default damage which is amplified by attributes.
* Ability
    * Select an ability which you would like to use. Spends Imagination Power (IP).
* Reality Break
    * An ability which breaks a reality in the fight scene.

### 2.5.4 Unit detail
#### 2.5.4.1 Values
Role Level 1-99?, Gives attribute points to spend, Unlocks some class skills when level (Optional)    
Hit Points 0-100, based on Vitality and class modifiers    
Imagination Points 0-100, based on Intelligence and class modifiers    
Reality Break 0-100, regens based on damage taken.    
Charge time 0-100, regens based on Speed.    
Face, shows numerical value which way unit is facing 1 North, 2 Eeast, 3 South, 4 West. Updates when attacking or moving.    
Reputation Points (Optional)    
Gold (Optional)    
#### 2.5.4.2 Attributes
List of attributes that affect the combat values for unit.   
Vitality (Optional...?)    
Intelligence (Optional...?    
Speed    
Free attribute points (Optional)
#### 2.5.4.3 Inherent Class
Unit class, explained in more detail in [2.5.5 Class detail](#255-class-detail)
#### 2.5.4.4 Inherent abilities (Optional)
Unit own set of specialized abilities, learned with Ability Lisences.
#### 2.5.4.5 Unit inventory (Optional)
Units own inventory to show what items are in use.
#### 2.5.4.6 Ability Lisence Store (Optional)
Purchace Ability Lisences for this unit using Reputation points

### 2.5.5 Class detail
Class is a units role. It's abilities are achieved by leveling unit when unit has acquired certain requirements.
#### 2.5.5.1 Attribute modifiers
These attribute modifiers multiply the unit attributes, either make them higher or lower.
#### 2.5.5.2 Class abilities
List of class abilities
Abilities have requirements that needs to be met. (Optional)
#### 2.5.5.3 Class Reality Break skill
Unique reality break skill that class has.
#### 2.5.5.4 Preferred Weapon (Optional)
Weapon that this class prefers to use

### 2.5.6 Ability detail
Ability is a skill that unit uses to deal some kind of action to other unit.
#### 2.5.6.1 Values
Total value, based on units different values and hence they increase or decrease.    
TicksPerSecond value, how many times the value will tick in game time seconds.    
Time value, how long the ability continues in game time seconds.    
Type. List of ability types:
* Damage
* Magic damage
* Static damage, No defenses can mitigate this kind of damage
* Heal, Increases current hitpoints closer to maximum
* Buff, Increases attributes of unit
* Debuff, Decreases attributes of unit

Cost. List of value types consumed when an ability is used:
* HP, it uses hit points to use.
* IP, it uses Imagination Points to use.
* CT, Reduces next turns CT count below expected

#### 2.5.6.2 Animation cycle

## 2.6 Art
### 2.6.1 3D art
#### 2.6.1.1 Template model
##### 2.6.1.1.1 Sketch Art
##### 2.6.1.1.2 Design Art
##### 2.6.1.1.3 Animations

### 2.6.2 Pictures

## 2.7 Sound and Music
### 2.7.1 Sound effects

### 2.7.2 Background music

## 2.8 User Interface
UI could be designed in flow chart like Blizzard used in battle.net.    
Shows a list of required components for UI

### 2.8.1 Character plate
Shows:
* Character picture
* Character name
* hit points / life (HP) bar
    * Color red, regular indicator to show how healthy the character is
* imagination points (IP) bar
    * Color blue, regular indicator to show how much imagination power the character has.
* reality break (RB) bar
    * Color ---, indicator to show when the character could use a reality break. (Maybe we should just add an effect to characters? It only matters when its full.)
* charging time (CT) bar
    * Color green, Shows how close the character is to getting their turn.

Possible usage:
* Selected character
* Target
* Attack target

### 2.8.1 Fight UI
* Character Plate
    * Character Image
    * Character name
    * Template Bars (HP, IP, RB, CT)
        * Text
        * Gauge bar
* Action selection
    * Action window
        * Move (Button)
        * Action (Button)
        * Wait (Button)
    * Action window2
        * Attack (Button)
        * Ability (Button)
        * Reality Break (Button)
        * Return (Button)
* Player turn window
    * Text shows current players turn
* Floating Damage text TODO
* Floating Text for Reality Break TODO
* Damage window TODO
    * Damage text
    * Damage background image (Optional)
    * Damage arrow
    * Target = Character plate
* Ability window (Lists units current usable abilities)
    * List template
        * Ability name
        * Hover element
             * Total value
             * Ability type
             * Attack count
             * Lenght of ability
    * Select (Button)
    * Return (Button)
Help window TODO
* Lists all shortcut keys
    * Open game menu
    * Selected unit information
    * Look at a list of player units
    * Show quests
    * You cannot turn camera view...

### 2.8.2 Free move UI
* Team view TODO
    * Teammates template
        * Picture
        * Frame, is it selected
        * Opaque shield (Hide if character in camera view)
* Arrow (Shows a way to next place)
* Action text
    * Do something to something close enough
    * Talk to NPC's (Optional)

### 2.8.3 Menus TODO
* Main menu
    * Story
    * Player vs Player
    * Player vs AI
    * Exit
* Game menu
    * Continue
    * Help (Optional: Shows list of keys and what they do)
    * Options (Optional)
    * Save game
    * Exit game
* Options menu (Optional)
    * Controls (Show list of controls, cant be changed)
    * Graphics
    * Exit

## 2.9 Game Controls
### 2.9.1 Basic game controls TODO
You can go to menu using Esc key.    
You can open character screen using C key to view its information.    
You can open team view using T key to view team composition.    
You can open quest view with Q key to view additional information about quest.    
You can view help screen that shows all controls while pressing H key.    
You cannot move camera.    

### 2.9.2 Free movement controls TODO
Move in 3D space freely. You can move with WASD or arrows keys.    
Optional implementations:
* Characters can move using mouse.
* Main characters move in group of 3
    * Characters can break apart from group and move solo around area
    * Characters can join back to team
        * Requires to be nearby other members of group

### 2.9.3 Fight controls
Move in 3D grid using selection to selected action. Uses only mouse.
#### 2.9.3.1 Movement
* Select Move from menu when character has turn.
* Choose position where to move, tiles will highlight based on it.
* Select it and character moves there
* Go back to menu, move selection color is faded somehow.
#### 2.9.3.2 Action
* Select Action from menu when character has turn
* Select Action preference from Action menu
    * Attack (uses weapon to attack)
    * Ability (uses somekind of ability that character has, inherent or from class)
    * Reality Break (uses character class unique reality break skill)
    * Back (goes back to menu before)
* Deals dmg to enemy based on action attack calculator.
* Animation for attack method plays
* Damage number shows
* Turn might end, or not and goes back to menu before.
#### 2.9.3.3 Wait
* Skip turn, retains some Charge Time (CT) value and can return to fight a bit earlier than normally.

## 2.10 To be implemented in future
* Long range weapons hit in straight line, hit the first target in it and vanishes after dealing damage. If no one there, it continues until it goes out of grid and vanishes.
* Make 3D moving possible in grid, currently it is moving in 2D dimension and while trying to implement this by moving object, the unit goes to its normal position and goes through the object.
