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
Welcome to Technical Document, el objetivo de este documento es tener un código claro y bien estructurado. Para ello se tendrá que seguir el estilo que se mostrara a continucion y asi cualquier persona del equipo que no sepa o que tenga dudas de como poner una variable, pueda acceder a este documento y se le resuelva la duda.

## UML
Link imatge-> "UML code"

## Code Style
```cpp
bool Function_Test();
```
and the...
```cpp
bool Function_Test()
{
    return true;
}
```

Declaraciones

```cpp
bool canBlit;
```

```cpp
class Collider* collision_enemy;
```

All defines and enums (deben ser) mayus

```cpp
#define TEST_STYLE
//with enum if es muy largo ponerdo como la segunda opcion.
enum Direction{1,2,3,4};
enum Direction_v2
{... 100, 101,
102, 103, 104,
105,106, ...};
```

Struct of .h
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

Our game need a Pc 32Bits and at least Windows XP

## Performance Bugdgets

We decide use a frame cap of 60.
Tenemos un total de ~17 milisegundos en cada Update, entonces vamos a repartir este tiempo para todos los modulos:
```cpp
    Collision: '3ms'
    EntityElementsScene: 'Total 14ms'
        Player: '4ms'
        DynObjects: '3ms'
        NPCs: '5ms'
    Scene: '2ms'
```
**Brofiler**

We use Brofiler "para asegurarnos de cumplir el tiempo que se le dedicara a cada proceso".


## Branching Policy

We only use the branches for testing. All the builds that we get both Alpha and Beta will be the main. Also fixes bugs.

## Version List
Style:
**[Big].[minor].[fixed bug]**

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

## Build Delivery Method



