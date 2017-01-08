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

### Nav: [(Prev)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-5.-Animations-from-Frames) [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki)