# Technical Document

## Index

[Introduction](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#introduction)

[UML](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#uml)

[Code Style](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#code-style)

[Target Hardware](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#target-hardware)

[Performance Bugdgets](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#performance-bugdgets)

[Branching Policy](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#branching-policy)

[Version List](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#version-list)

[Changelist](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#changelist)

[Build Delivery Method](https://github.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/wiki/Technical-Document#build-delivery-method)


## Introduction
Welcome to Technical Document, the purpose of this document is to have a clear and well-structured code. For this, you will have to follow the style that will be shown below and so any person on the team who does not know or have doubts about how to put a variable, can access this document and resolve the doubt.

## UML
Link imatge-> [UML Zelda ](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI%20IMAGES/UML/UML_zelda.png)
![](https://raw.githubusercontent.com/NontendoSL/Zelda-a-Link-to-the-Past-TRIBUTE/master/WIKI%20IMAGES/UML/UML_zelda.png)

## Code Style
### Function
- When create a function is necesary put on top a description the funcionalty of function.
- The frist letter need mayuscula. Also, if the function contain 2 works the second need must be capitalized.
- The claudators will have to be aligned.
```cpp
Test.h

//This is the test
bool Function_Test();
```
```cpp
test.cpp

#include "Test.h"

bool Function_Test()
{
    return true;
}
```
### Variables
All variables must be in lower case, except those with 2 words:
- Verb + variable, the second in capital letter.
```cpp
bool canBlit;
```
- No verb + variable, the second separated by a dash and lower case. Also, you have to go first the action of the variable i after the type.
```cpp
class Collider* collision_enemy;
class Animation link_walk_east;
```
### defines and enums
- All defines and enums must be capitalized.
```cpp
#define TEST_STYLE
```
- If an enum is very long it will have to be placed in different rows.
```cpp
enum Direction{1,2,3,4};
enum Direction_v2{... 100, 101,
102, 103, 104, 105, 106, 107
108, 109, 110, 111, ...};
```

### Struct of .h
- The name of the .h will have to have the first letter of each word in capital letters.
- Anything not used outside the class should be kept private.
- In addition, the structure should be:
    - Public functions.
    - Private functions.
    - Public variables.
    - Private variables.
```cpp
class TestCodeStyle
{
public:
    //Load all info before the frist frame
    bool Start();

    //if the player dead, this function will make that he return to home
    void Player_Respawn();

private:
    //With this, the link will can Move
    void Move_player();

public:
    iPoint position;
    std::list<Item*> bag;
    Direction direction;

    uint hp;

private:
    uint speed;
    bool canAttackM

};
```



## Target Hardware

Our game need a Pc 32Bits and at least Windows 7.

| Requirements        |       dd     
| ---|---| 
| CPU      | (not yet)  
| Video Card | Integret
| Sound Card | yes     
| RAM | 150 MB        
| Free Disk Space | 200 MB        


CPU: 

RAM: 150 MB
Free Disk Space:

## Performance Bugdgets

We decided to make the game work at 60 fps. So, we have a total of ~ 17 milliseconds in each Update, so we will distribute this time for all modules:
```cpp
Time in ms:
    Collision: '3ms'
    EntityElementsScene: 'Total 14ms'
        Player: '4ms'
        DynObjects: '3ms'
        NPCs: '5ms'
    Scene: '2ms'
```

We will use **Brofiler** to check the performance of all modules/classes in our game.

[Web Brofiler](http://brofiler.com/)

[Github Brofiler](https://github.com/bombomby/brofiler)


## Branching Policy

We only use the branches for testing. All the builds that we get both Alpha and Beta will be the main. Also fixes bugs.


## Version List
Style:
**[Big Update].[minor Update].[fixed bug]**

Now you can see all versions:

**0.1**
```
Map Drawing (Zelda Area)
Link Movement
```
**0.2**
```
Static Enemies with collisions (can drop items)
DynObjects Implmented
SceneIntro
```
**0.3**
```
Zelda UI & Console functional
Gamepad Interaction
Link Normal Attack
DynObject Interaction implemented
```
**0.4**
```
Pokemon combat demonstation
```
**0.5**
```
Victory Road Map Drawing
Victory Road Core mechanics & items (Bombs, Hook, Bow)
Victory Road Pokémon implemented ( sudowoodo, golems, geodudes, golbats, wailords)
Miniboss implemented (Ball & Chain Trooper)
Pokémon menu
```
**0.6**
```
Elite Four Map Drawing
Pokémon combat
Basic Animations (pokémons, enemies, trainers)
Pokémon menus UI
Pokémon items (Potions, elixirs)
```
**0.7**
```
Cutscenes implemented (with Dialogues)
All enemies AI
Pokémon InCombat UI
Final Boss (Ganon)
```
**0.8 - ALPHA**
```
Pyramide of Power Map Drawing
All enemies AI
Starting game menu
```
**0.9**
```
Polish:
Cutscenes
Animations
```
**1.0 - GOLD**
```
Polish
```


## Changelist
We use Github.


## Build Delivery Method
The game will be compressed in a zip and it will contain an executable with the dll and a data.zip where all the info will be (maps, pictures, audios). It will also contain the README.md and a config.xml.


