### Nav: [(Prev)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-5.-Animations-from-Frames) [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki)

**Note:** This tutorial is specifically geared towards beginners who have little to no programming experience. Because of this, a lot of simple stuff will be explained. These explanations will become more scarce as the tutorial goes on as every section expects the reader to have read everything prior to it, so repetition is not needed.

# 6.0. Starting with Entities

When you start this section of the tutorial, you should already know how to create and use spritesheets, frames, animations, and the debugger. Make sure you understand everything in this code, as you should start with it for this section:

```C
#include <3ds.h>
#include <spritetools.h>

extern const st_image link_overworld;

int main(void)
{
  ST_Init();
  ST_Splashscreen(2510);
  consoleInit(GFX_BOTTOM, NULL);

  st_spritesheet *link_o_s = ST_SpritesheetCreateSpritesheet(
    link_overworld.pixel_data, link_overworld.width, link_overworld.height);

  ST_RenderSetBackground(0x82, 0xE1, 0x11);
  while (aptMainLoop())
  {
    ST_RenderStartFrame(GFX_TOP);

    ST_InputScan();

    if (ST_InputButtonPressed(KEY_START))
      break;

    if (ST_InputButtonDown(KEY_DUP) && ST_InputButtonDown(KEY_L))
      ST_DebugScrollUp(1);
    if (ST_InputButtonDown(KEY_DDOWN) && ST_InputButtonDown(KEY_L))
      ST_DebugScrollDown(1);

    if (ST_InputButtonPressed(KEY_SELECT))
    {
      if(ST_DebugGet())
        ST_DebugSetOff();
      else
        ST_DebugSetOn();
    }

    ST_DebugDisplay();

    ST_RenderEndRender();
  }

  ST_SpritesheetFreeSpritesheet(link_o_s);

  ST_Fini();

  return 0;
}

```

# 6.1. Creating an Entity

First, we need to create an entity using the function `ST_EntityCreateEntity(s64 x, s64 y, u8 animCount)` and free it at the end of our program before freeing our spritesheet with the function `ST_EntityFreeEntity(st_entity *entity)`.

```C
int main(void)
{
  /* ...Code... */
  st_spritesheet *link_o_s = ST_SpritesheetCreateSpritesheet(
    link_overworld.pixel_data, link_overworld.width, link_overworld.height);
  st_entity *link_o_e = ST_EntityCreateEntity(50, 50, 8);
  while (aptMainLoop())
  {
    /* ...Code... */
  }
  ST_EntityFreeEntity(link_o_e);
  ST_SpritesheetFreeSpritesheet(link_o_s);
  /* ...Code... */
}
```

Now that we have our animation variable, we can add animations to it. Because I have 8 animations (4 walking and 4 standing) I gave my entity 8 animations. If you have more or less, change your creation function to match your own setup. You can add an animation to your entity using the function `ST_EntityAddAnimation(st_entity *entity, st_animation *anim, char *name)` where `name` is the name of your animation. You do not need to free the animations or their frames as they are freed when the entity is freed.

```C
/* ...Code... */
st_spritesheet *link_o_s = ST_SpritesheetCreateSpritesheet(
  link_overworld.pixel_data, link_overworld.width, link_overworld.height);
st_entity *link_o_e = ST_EntityCreateEntity(50, 50, 8);

ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(0, 0, 1,
    ST_AnimationCreateFrameOffset(link_o_s, 4, 2, 18, 24, 0, 12)),
  "standing south");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(0, 0, 1,
    ST_AnimationCreateFrameOffset(link_o_s, 3, 29, 17, 23, 1, 11)),
  "standing east");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(0, 0, 1,
    ST_AnimationCreateFrameOffset(link_o_s, 4, 56, 18, 23, 0, 10)),
  "standing north");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(0, 0, 1,
    ST_AnimationCreateFrameOffset(link_o_s, 6, 81, 17, 23, -1, 11)),
  "standing west");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(4, 0, 10,
    ST_AnimationCreateFrameOffset(link_o_s, 30, 2, 18, 24, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 56, 1, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 82, 0, 18, 26, 0, 13),
    ST_AnimationCreateFrameOffset(link_o_s, 108, 0, 18, 26, 0, 13),
    ST_AnimationCreateFrameOffset(link_o_s, 134, 1, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 160, 2, 18, 24, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 186, 1, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 212, 0, 18, 26, 0, 13),
    ST_AnimationCreateFrameOffset(link_o_s, 238, 0, 18, 26, 0, 13),
    ST_AnimationCreateFrameOffset(link_o_s, 264, 1, 18, 25, 0, 12)),
  "walking south");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(4, 0, 10,
    ST_AnimationCreateFrameOffset(link_o_s, 26, 29, 21, 23, 3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 53, 29, 20, 23, 2, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 81, 27, 20, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 106, 27, 20, 25, 1, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 131, 28, 20, 24, 2, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 156, 29, 20, 23, 3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 183, 29, 19, 23, 3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 211, 27, 19, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 236, 27, 19, 25, 1, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 261, 28, 20, 24, 2, 12)),
  "walking east");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(4, 0, 10,
    ST_AnimationCreateFrameOffset(link_o_s, 30, 55, 18, 24, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 56, 55, 18, 23, 0, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 82, 53, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 108, 53, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 134, 54, 18, 24, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 160, 55, 18, 23, 0, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 186, 54, 18, 24, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 212, 53, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 238, 53, 18, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 264, 54, 18, 24, 0, 12)),
  "walking north");
ST_EntityAddAnimation(link_o_e,
  ST_AnimationCreateAnimation(4, 0, 10,
    ST_AnimationCreateFrameOffset(link_o_s, 31, 81, 21, 23, -3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 57, 81, 20, 23, -2, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 81, 79, 20, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 108, 79, 20, 25, -1, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 135, 80, 20, 24, -2, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 161, 81, 21, 23, -3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 188, 81, 19, 23, -3, 11),
    ST_AnimationCreateFrameOffset(link_o_s, 212, 79, 19, 25, 0, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 239, 79, 19, 25, -1, 12),
    ST_AnimationCreateFrameOffset(link_o_s, 265, 80, 20, 24, -2, 12)),
  "walking west");

while (aptMainLoop())
{
  /* ...Code... */
}
ST_EntityFreeEntity(link_o_e);
ST_SpritesheetFreeSpritesheet(link_o_s);
/* ...Code... */
```

### Nav: [(Prev)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-5.-Animations-from-Frames) [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki)