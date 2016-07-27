# 13.  Displaying Entities

You may remember that when rendering animations with `st_animation_play()` you needed to supply an x and y coordinate. With entities, this is done for you! You may also remember that entities have many different animations for different directions as well as standing/walking, so you may be thinking that you'll have to figure out which animation should play when. Think again, because entities *also* do this for you! Entities are rendered with `st_entity_render()`. Make sure you put it in between `sf2d_start_frame()` and `sf2d_end_frame()`!

    st_entity_render(st_ent ent[], int total)

Example:

```C
sf2d_start_frame(GFX_TOP, NULL);
st_entity_render(Entities, totalEntities);
sf2d_end_frame();
```

Now, if you have some entities added before, `make` and run the program on your 3DS and you should see them all being rendered exactly where you said to!

![Citra screenshot](http://i.imgur.com/r9S5n8Z.png)

# 14. Moving Entities

Of course, rendering entities without moving them isn't much better than just rendering animations. Luckily, we can use the function `st_entity_move_player()` to automatically move all our entities that are supposed to be player controlled. This should be used before rendering for it to be the most responsive. **Note**: You must use `hidScanInput()` before `st_entity_move_player()`!

    st_entity_move_player(st_ent ent[], int total)

Example:

```C
hidScanInput();
st_entity_move_player(Entities, totalEntities);
sf2d_start_frame(GFX_TOP, NULL);
st_entity_render(Entities, totalEntities);
sf2d_end_frame();
```

Now, make sure one of your entities' `control` variable is set to a value that is player controlled and its speed is greater than 0 and test it on your 3DS. Your entity should move around with your inputs! Experiment with different speeds to find the one that works best.

## Navigation
### [<--{Prev}----](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-an-Entity)
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Creating-a-Camera)