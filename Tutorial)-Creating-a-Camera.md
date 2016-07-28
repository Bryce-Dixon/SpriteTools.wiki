# 15. Making a Camera Variable

Cameras are stored in the structure `st_cam`:
```C
st_cam{
    int xPos;      //x position of the center of the screen
    int yPos;      //y position of the center of the screen
    float zoom;    //how stretched/offset sprites on screen should be 1.0 for default
    float rot;     //how rotated the camera should be in radians
    st_ent *follow;//which entitiy is to be followed with st_camera_move_follow() and related functions
}
```

You can make a camera with the functions `st_create_camera()` and `st_camera_create_simple()` in your `main()` function before the `while()` loop:
```C
st_cam st_camera_create(int xPos, int yPos, float zoom, float rot, st_ent *follow)
st_cam st_camera_create_simple(int xPos, int yPos)
```

Example:
```C
//creates a camera at the center of the screen with no zoom or rotation that follows element 2 in the array Entity
st_cam Camera = st_camera_create(200, 120, 1.0, 0.0, Entity[2]);
//creates a camera at the right of the screen
st_cam simpleCamera = st_camera_create_simple(400, 120);
//creates an entity at the bottom of the screen with 150% zoom that is rotated by 90 degrees and doesn't follow an entity
st_cam entitylessCamera = st_camera_create(200, 240, 1.5, acos(0), NULL);
```

# 16. Setting the Main Camera

SpriteTools adds the global variable `st_MainCamera`:

    st_cam *st_MainCamera;

The `st_MainCamera` points to which `st_cam` is currently set as your "main camera" using the function `st_camera_setmain()`:

    st_camera_setmain(st_cam* cam)

Example:
```C
st_cam Camera = st_camera_create(200, 120, 1.0, 0.0, Entity[0]);
st_camera_setmain(&Camera);
```

## Navigation
### [<--{Prev}----](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Rendering-an-Entity)
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Rendering-with-a-Camera)