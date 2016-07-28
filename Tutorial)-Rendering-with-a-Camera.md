# 17. Displaying Entities from the Viewpoint of a Camera

Backtracking to `st_entity_render()`, we can replace that with either `st_entity_render_camera()` or `st_entity_camera_main()` to have our entities render based on our camera instead of in relation to 0,0.

**Note**: Animations rendered are NOT affected by cameras! If you want to render a static animation while using a camera, use `st_entity_add_simple()` to create an entity for it.

```C
//Renders all st_ents in relation to an st_cam
void st_entity_render_camera(st_ent ent[], int total, st_cam cam)
//Renders all st_ents in relation to an st_cam WITHOUT stretching
void st_entity_render_camera_nostretch(st_ent ent[], int total, st_cam cam)
```

Example:

```C
sf2d_start_frame(GFX_TOP, NULL);
st_entity_render_camera(Entities, totalEntities, Camera);
sf2d_end_frame();
```

```C
st_camera_setmain(&Camera);
sf2d_start_frame(GFX_TOP, NULL);
st_entity_render_camera_main(Entities, totalEntities);
sf2d_end_frame();
```

# 18. Cameras Following Entities

Cameras are nice, but a static camera is about as good as no camera at all! We can move our camera with the following functions:
```
//moves an st_cam to given position
void st_camera_move(st_cam *pcam, int xPos, int yPos)
//moves an st_cam to given x position
void st_camera_move_x(st_cam *pcam, int xPos)
//moves an st_cam to given y position
void st_camera_move_y(st_cam *pcam, int yPos)
//moves an st_cam to given st_ent's position
void st_camera_move_ent(st_cam *pcam, st_ent ent)
//moves an st_cam to given st_ent's position
void st_camera_move_ent_offset(st_cam *pcam, st_ent ent, int xOff, int yOff)
//moves an st_cam the st_ent it's following
void st_camera_move_follow(st_cam *pcam)
//moves an st_cam to the st_ent it's following with an x and y offset
void st_camera_move_follow_offset(st_cam *pcam, int xOff, int yOff)
```

Most important of them is `st_camera_move_follow()` and `st_camera_move_follow_offset()` as they let us tell the camera to track a specific entity. We can combine the two with `if()` statements to control the camera, as well.

Example:
```C
//this camera will always move to the entity it's following
sf2d_start_frame(GFX_TOP, NULL);
st_entity_camera_move_follow(&Camera);
st_entity_render_camera(Entities, totalEntities, Camera);
sf2d_end_frame();
```

```C
hidScanInput();
u32 kHeld = hidKeysHeld();
st_camera_setmain(&Camera);
if(kHeld & KEY_R && !(kHeld & KEY_L)){
//this camera will move a bit to the right of the entity it's following if R is held and L is not
st_entity_camera_move_follow_offset(&Camera, 64, 0);
}else if(kHeld & KEY_L && !(kHeld & KEY_R)){
//this camera will move a bit to the left of the entity it's following if L is held and R is not
st_entity_camera_move_follow_offset(&Camera, -64, 0);
}else{
//this camera will move to the entity it's following if L and R are both held, or neither are
st_entity_camera_move_follow(&Camera);
}
sf2d_start_frame(GFX_TOP, NULL);
st_entity_render_camera_main(Entities, totalEntities);
sf2d_end_frame();
```

# 19. Other Modifications to Cameras

While you can always modify an `st_cam` directly, you can also use the following functions:

```
//changes what st_ent an st_cam is following
void st_camera_follow(st_cam *pcam, st_ent *pent)
//changes what st_ent an st_cam is following and moves it there
void st_camera_follow_move(st_cam *pcam, st_ent *pent)
//adds a float to an st_cam's rotation
void st_camera_rotate(st_cam *pcam, float rot)
//sets an st_cam's rotation to a float
void st_camera_rotate_set(st_cam *pcam, float rot)
//adds a float to an st_cam's zoom
void st_camera_zoom(st_cam *pcam, float zoom)
//sets an st_cam's zoom to a float
void st_camera_zoom_set(st_cam *pcam, float zoom)
```

Example:

```C
//adds 0.1 to the camera's rotation
Camera.rot += 0.1;
//adds 0.1 to the camera's rotation, but will loop it back to 0 if it gets too high and loop it back to 2π if it gets too low
st_camera_rotate(&Camera, 0.1);
//sets the camera's zoom to be 200%
Camera.zoom = 2.0;
//sets the camera's zoom to be 200%
st_camera_zoom_set(&Camera, 2.0);
```

# 20. Stripped Camera Rendering

For certain circumstances, you want to ignore zoom or rotation of the camera, but want to store those values for later. While you can always make another `st_cam` or make some variables to temporarily store the values in, there are also alternative rendering functions you can use instead:

```
//Renders all st_ents in relation to an st_cam WITHOUT stretching
void st_entity_render_camera_nostretch(st_ent ent[], int total, st_cam cam)

//Renders all st_ents in relation to an st_cam WITHOUT rotation
void st_entity_render_camera_norotation(st_ent ent[], int total, st_cam cam)

//Renders all st_ents in relation to an st_cam WITHOUT stretching OR rotation
void st_entity_render_camera_nostretch_norotation(st_ent ent[], int total, st_cam cam)

//Renders all st_ents in relation to the main st_cam WITHOUT stretching
void st_entity_render_camera_main_nostretch(st_ent ent[], int total)

//Renders all st_ents in relation to the main st_cam WITHOUT rotation
void st_entity_render_camera_main_norotation(st_ent ent[], int total)

//Renders all st_ents in relation to the main WITHOUT stretching OR rotation
void st_entity_render_camera_main_nostretch_norotation(st_ent ent[], int total)
```

## Navigation
### [<--{Prev}----](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-a-Camera)
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-a-Room)