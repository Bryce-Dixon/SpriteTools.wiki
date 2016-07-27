# 9. Creating an Entity Array
While animations are useful on their own, they can only be played in a static location unless you want to make a ton of variables to go along with it. This is where entities come in! Entities are stored in the structure `st_ent`.
```C
st_ent{
    st_anim animStandingDown; //plays when not moving and facing down
    st_anim animStandingUp;   //plays when not moving and facing up
    st_anim animStandingLeft; //plays when not moving and facing left
    st_anim animStandingRight;//plays when not moving and facing right
    st_anim animWalkingDown;  //plays when moving and facing down
    st_anim animWalkingUp;    //plays when moving and facing up
    st_anim animWalkingLeft;  //plays when moving and facing left
    st_anim animWalkingRight; //plays when moving and facing right
    unsigned int xPos;        //horizontal position on screen
    unsigned int yPos;        //vertical position on screen
    int xHotspot;             //horizontal offset when rendering
    int yHotspot;             //vertical offset when rendering
    int speed;                //speed offset when moving
    int dir;                  //direction facing. 0=down, 1=right, 2=up, 3=left.
    bool moving;              //determines if the entity is moving
    unsigned int control;     //determines built-in control method. 0=static, 1-7=player controlled
    bool openSlot;            //tells st_entity_add() if this entity can be written to and st_entity_render() if it should be rendered
}
```

Entities should be stored in one global array. If you have multiple screens, such as different rooms with different sets of entities, you should make a different `st_ent` array for each room. You should also `#define totalEntities int` so you don't have to write the same number multiple times.

Example:
```C
#define totalEntities 64

st_ent Entities[totalEntities];           //an entity array with 64 elements, or "slots"
st_ent EntitiesHouse[totalEntities];      //an entity array with 64 elements, or "slots"
st_ent EntitiesForest[4][totalEntities];  //a set of 4 entity arrays with 64 elements, or "slots", in each
```

Next, we need to initialize the arrays with the necessary default values. Just after you initialized sf2d, add a line for `st_entity_init()`.

    st_entity_init(st_ent ent[], int total);

Example:
```C
sf2d_init();
st_entity_init(Entities, totalEntities);
```


# 10. Setting Entities in an Array
Now that you've got an empty entity array, we can set entities in it with `st_entity_set()`:

    st_entity_set(st_ent ent[], int slot, st_anim anim0, st_anim anim1, st_anim anim2, st_anim anim3, st_anim anim4, st_anim anim5, st_anim anim6, st_anim anim7, int x, int y, int xhot, int yhot, int speed, int dir, bool moving, int control)

That's a lot of information! Let's just take it one bit at a time:

```C
st_entity_set(
st_ent ent[],  //entity array you are setting an entity in
int slot,      //slot/element you are setting, starting at 0
st_anim anim0, //animation for standing while facing down
st_anim anim1, //animation for standing while facing up
st_anim anim2, //animation for standing while facing left
st_anim anim3, //animation for standing while facing right
st_anim anim4, //animation for walking while facing down
st_anim anim5, //animation for walking while facing up
st_anim anim6, //animation for walking while facing left
st_anim anim7, //animation for walking while facing right
int x,         //x position of entity
int y,         //y position of entity
int xhot,      //x hotspot of entity
int yhot,      //y hotspot of entity
int speed,     //speed of entity
int dir,       //direction of entity. 0=down, 1=right, 2=up, 3=left
bool moving,   //is the entity moving?
int control    //how the entity is controlled. 0=static, 1-8=player controlled, 9-10=reserved for player control, 11-20=reserved for ai control
)
//a hotspot is an offset used for rendering. If you set the x hotspot to 20,
//then the entity is rendered 20 pixels to the left. Setting the y hotspot to
//-40 makes it rendered 40 pixels lower. It's best to make the hotspot the center of your entity.
```

Example:

```C
//this will make an entity in slot 0 at (50,100) facing down with its hotspot at (13,13) (center),
//a speed of 2, and have it be controlled with the D-pad
st_entity_set(Entities, 0, Link_Overworld_Standing_Down, Link_Overworld_Standing_Up, Link_Overworld_Standing_Left, Link_Overworld_Standing_Right, Link_Overworld_Walking_Down, Link_Overworld_Walking_Up, Link_Overworld_Walking_Left, Link_Overworld_Walking_Right, 50, 100, 13, 13, 2, 0, false, 1);

//this will make an entity in slot 1 at (200,30) facing left with its hotspot at (13,13) (center),
//a speed of 1, and have it be controlled with A, B, X, and Y
st_entity_set(Entities, 1, Link_Overworld_Standing_Down, Link_Overworld_Standing_Up, Link_Overworld_Standing_Left, Link_Overworld_Standing_Right, Link_Overworld_Walking_Down, Link_Overworld_Walking_Up, Link_Overworld_Walking_Left, Link_Overworld_Walking_Right, 200, 30, 13, 13, 1, 4, false, 5);
```

Here's a list of different control methods:

| value | controlled with the         |
|-------|-----------------------------|
| 0     | static, nonmoving           |
| 1     | Dpad                        |
| 2     | Circle pad                  |
| 3     | Dpad or Circle pad          |
| 4     | C stick (n3DS only)         |
| 5     | ABXY                        |
| 6     | LR (Left/Right only)        |
| 7     | LR+ZLZR (n3DS only)         |
| 8     | Touchscreen (as a Dpad)     |
| 9-20  | Unused, reserved for future |

# 11. Adding Entities to an Array

Setting entities in an array is nice, but it's not very efficient for most circumstances. This is where `st_entity_add()` and `st_entity_add_simple()` help out.

```C
st_entity_add(st_ent ent[], int total, st_anim anim0, st_anim anim1, st_anim anim2, st_anim anim3, st_anim anim4, st_anim anim5, st_anim anim6, st_anim anim7, int x, int y, int xhot, int yhot, int speed, int dir, bool moving, int control)
st_entity_add_simple(st_ent ent[], int total, st_anim anim0, int x, int y, int xhot, int yhot, int speed, int control)
```

Obviously, there are positives and negatives to both of these when compared to each other. `st_entity_add()` gives more control and versatility, but requires much more information. `st_entity_add_simple()` is much shorter, but is very limited. The key difference between them and `st_entity_set()` is that they will automatically choose an available slot of an entity array to fill, meaning you don't need to keep track yourself!

Example:

```C
//this will make an entity in the first open slot at (50,100) facing down with its hotspot at (13,13) (center),
//a speed of 2, and have it be controlled with the D-pad
st_entity_add(Entities, totalEntities, Link_Overworld_Standing_Down, Link_Overworld_Standing_Up, Link_Overworld_Standing_Left, Link_Overworld_Standing_Right, Link_Overworld_Walking_Down, Link_Overworld_Walking_Up, Link_Overworld_Walking_Left, Link_Overworld_Walking_Right, 50, 100, 13, 13, 2, 0, false, 1);
```

When you used `st_entity_init()` to initialize the array, all the slots were set to open. When you use `st_entity_add()`, `st_entity_add_simple()`, or `st_entity_set()`, the slot that is changed is set to be closed. Due to this, it is recommended that `st_entity_set()` is only used for slots that *need* to be filled, such as the player's character, mandatory npcs and enemies, etc.

# 12. Removing an Entity

The upside to `st_entity_add()` and `st_entity_add_simple()` is that you don't need to keep track of which slots are full. The downside is that if all the slots are full, they will not create a new entity. To open slots of entities that are no longer needed, use `st_entity_remove()`.

    st_entity_remove(st_ent ent[], int slot)

Example:

```C
//adds an entity in slot 0
st_entity_add_simple(Entities, totalEntities, Link_Overworld_Standing_Down, 50, 100, 13, 13, 2, 1);
//adds an entity in slot 1
st_entity_add_simple(Entities, totalEntities, Link_Overworld_Standing_Right, 120, 30, 13, 13, 2, 1);
//adds an entity in slot 2
st_entity_add_simple(Entities, totalEntities, Link_Overworld_Standing_Up, 300, 24, 13, 13, 2, 1);
//removes the entity in slot 1
st_entity_remove(Entities, 1);
//adds an entity in slot 1
st_entity_add_simple(Entities, totalEntities, Link_Overworld_Standing_Left, 120, 30, 13, 13, 2, 1);
```

Make sure you remove entities if they are no longer needed so you don't run out of slots!

## Navigation
### [<--{Prev}----](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Rendering an Animation)
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Rendering-an-Entity)