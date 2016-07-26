# 4. Displaying a Frame

Now that we have an animation stored in a variable, we can display it on our 3DS. We'll start with displaying a frame. You can do this with the function `st_animation_frame()`.

    st_animation_frame(st_anim anim, int frame, int xrend, int yrend);

Example:

    st_animation_frame(Link_Overworld_Walking_Down, 5, 40, 80);

**NOTE**: Everything regarding rendering needs to be in between `sf2d_start_frame();` and `sf2d_end_frame();` like normal sf2d rendering.

Example:
```C
sf2d_init();
st_anim Link_Overworld_Walking_Down = st_animation_create(tex_image, 9, 0, 26, 26, 26);
while(aptMainLoop()){
    sf2d_start_frame(GFX_TOP, GFX_LEFT);
    st_animation_frame(Link_Overworld_Walking_Down, 5, 40, 80);
    sf2d_end_frame();
}
```

The result is our frame displayed at 40, 80:

![http://i.imgur.com/9a4hSQt.png](http://i.imgur.com/9a4hSQt.png)