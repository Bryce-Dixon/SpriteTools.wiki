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

![Citra screenshot](http://i.imgur.com/9a4hSQt.png)

# 5. Playing an Animation

Now, showing a frame is alright, but animations are all about showing a bunch of them one after another, so let's do that! Animations can be played in a few ways, lets start by replacing `st_animation_frame()` `st_animation_frame_current()`:

    st_animation_frame_current(st_anim *panim, int xrend, int yrend);

Example:

    st_animation_frame_current(&Link_Overworld_Walking_Down, 40, 80);

Now if you run it on your 3DS, it will play the full animation. The thing is, it's a little fast. That's because `st_animation_frame_current()` ignores an animation's `framepause` value. Now let's change `st_animation_frame_current()` to `st_animation_play()`.

    st_animation_play(st_anim *panim, int xrend, int yrend);

Example:

    st_animation_play(&Link_Overworld_Walking_Down, 40, 80);

Now if you run your code, it will play your animation at a slower speed. If it's still playing at full speed, check the line with `st_animation_create()` and make sure your `framepause` input is higher than 0. My personal recommendation is 2.

# 6. Playing Animations in More than One Place

If you've tried to run `st_animation_play()` or `st_animation_frame_current()` for the same animation twice to display it in two places, you may have noticed that it plays faster than it should or may even skip frames which is not ideal. Conveniently, this is where the function `st_animation_frame_current_nochange()` comes in. It lets you render the current frame of an animation like `st_animation_frame_current()` but doesn't increment the `currentframe` of the supplied `st_anim`, meaning you can use it multiple times without the animation counting mroe frames than it should.

    st_animation_frame_current_nochange(st_anim anim, int xrend, int yrend);

Example:
```C
sf2d_start_frame(GFX_TOP, GFX_LEFT);
st_animation_play(&Link_Overworld_Walking_Down, 40, 80);
st_animation_frame_current_nochange(Link_Overworld_Walking_Down, 40, 106);
st_animation_frame_current_nochange(Link_Overworld_Walking_Down, 40, 132);
st_animation_frame_current_nochange(Link_Overworld_Walking_Down, 40, 158);
sf2d_end_frame();
```

# 7. Debugging Animations

If something isn't working and you're not quite sure why, you can use `st_animation_print()` to print all the info of an `st_anim` onto your screen. **NOTE**: Remember to use `consoleInit()` first!

    st_animation_print(st_anim anim);

Example:
```C
consoleInit(GFX_BOTTOM, NULL);
while(aptMainLoop()){
    st_animation_print(Link_Overworld);
}
```

# 8. Other Animation Functions

Here are a few more functions you can use with animations:
```C
//functions like st_animation_play(), but also stretches the image by a multiple of 'stretch'
st_animation_play_stretch(st_anim *anim, int xrend, int yrend, float stretch);
//functions like st_animation_frame_current(), but plays backwards!
st_animation_frame_previous(st_anim *anim, int xrend, int yrend);
//displays the frame before the current one. functions like st_animation_frame_previous(), but doesn't change the currentframe
st_animation_frame_previous_nochange(st_anim anim, int xrend, int yrend);
//changes current frame to given int
st_animation_frame_set(st_anim anim, int frame)
```

## Navigation
### [<--{Prev}----](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-an-Animation)
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-an-Entity)