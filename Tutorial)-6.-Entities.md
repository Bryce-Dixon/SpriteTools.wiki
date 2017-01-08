### Nav: [(Prev)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-5.-Animations-from-Frames) [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki)

**Note:** This tutorial is specifically geared towards beginners who have little to no programming experience. Because of this, a lot of simple stuff will be explained. These explanations will become more scarce as the tutorial goes on as every section expects the reader to have read everything prior to it, so repetition is not needed.

# 6.0. Starting with Entities

When you start this section of the tutorial, you should already know how to create and use spritesheets, frames, animations, and the debugger. Make sure you understand everything in this code, as you should start with it for this section:

```C
#include <3ds.h>
#include <spritetools.h>
#include <stdio.h>
#include <stdlib.h>

extern const st_image link_overworld;

int main(void)
{
  /* This will be used for animation names */
  char *tempstr = calloc(sizeof(char), 128);

  /* Init and show splashscreen */
  ST_Init();
  ST_Splashscreen(2510);
  consoleInit(GFX_BOTTOM, NULL);

  /* Create spritesheet from image */
  st_spritesheet *link_o_s = ST_SpritesheetCreateSpritesheet(
    link_overworld.pixel_data, link_overworld.width, link_overworld.height);

  /* Create entity with 8 animations */
  st_entity *link_o_e = ST_EntityCreateEntity(50, 50, 8);

  /* Add 8 animations to entity from the spritesheet */
  /*   1 standing and 1 walking per direction */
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

  /* Load a bunch of values into the debugger */
  ST_DebugAddVar("L AN[0]",(void *)&(link_o_e->names[0]), STR);
  ST_DebugAddVar("L AN[1]",(void *)&(link_o_e->names[1]), STR);
  ST_DebugAddVar("L AN[2]",(void *)&(link_o_e->names[2]), STR);
  ST_DebugAddVar("L AN[3]",(void *)&(link_o_e->names[3]), STR);
  ST_DebugAddVar("L AN[4]",(void *)&(link_o_e->names[4]), STR);
  ST_DebugAddVar("L AN[5]",(void *)&(link_o_e->names[5]), STR);
  ST_DebugAddVar("L AN[6]",(void *)&(link_o_e->names[6]), STR);
  ST_DebugAddVar("L AN[7]",(void *)&(link_o_e->names[7]), STR);
  ST_DebugAddVar("L &Anims[0]",(void *)&(link_o_e->animations[0]), VOID);
  ST_DebugAddVar("L &Anims[1]",(void *)&(link_o_e->animations[1]), VOID);
  ST_DebugAddVar("L &Anims[2]",(void *)&(link_o_e->animations[2]), VOID);
  ST_DebugAddVar("L &Anims[3]",(void *)&(link_o_e->animations[3]), VOID);
  ST_DebugAddVar("L &Anims[4]",(void *)&(link_o_e->animations[4]), VOID);
  ST_DebugAddVar("L &Anims[5]",(void *)&(link_o_e->animations[5]), VOID);
  ST_DebugAddVar("L &Anims[6]",(void *)&(link_o_e->animations[6]), VOID);
  ST_DebugAddVar("L &Anims[7]",(void *)&(link_o_e->animations[7]), VOID);
  ST_DebugAddVar("tempstr",(void *)&tempstr, STR);
  ST_DebugAddVar("L X",(void *)&link_o_e->xpos, S64);
  ST_DebugAddVar("L Y",(void *)&link_o_e->ypos, S64);
  ST_DebugAddVar("L Flags",(void *)&link_o_e->flags, U32);
  ST_DebugAddVar("L Dir",(void *)&link_o_e->dir, STR);
  ST_DebugAddVar("L cAnim",(void *)&link_o_e->currentAnim, U8);
  ST_DebugAddVar("L tAnims",(void *)&link_o_e->totalAnims, U8);
  ST_DebugAddVar("L animCount",(void *)&link_o_e->animationCount, U8);

  /* Change the background color */
  ST_RenderSetBackground(0x82, 0xE1, 0x11);
  while (aptMainLoop())
  {
    /* Start rendering a frame */
    ST_RenderStartFrame(GFX_TOP);

    /* Scan Inputs */
    ST_InputScan();

    /* Quit if Start is pressed */
    if (ST_InputButtonPressed(KEY_START))
      break;

    /* Move Link and set direction based on buttons */
    if (ST_InputButtonDown(KEY_DLEFT))
    {
      ST_EntityModifyXPosition(link_o_e, -1);
      ST_EntitySetDirection(link_o_e, "west");
    }
    if (ST_InputButtonDown(KEY_DRIGHT))
    {
      ST_EntityModifyXPosition(link_o_e, 1);
      ST_EntitySetDirection(link_o_e, "east");
    }
    if (ST_InputButtonDown(KEY_DUP))
    {
      ST_EntityModifyYPosition(link_o_e, -1);
      ST_EntitySetDirection(link_o_e, "north");
    }
    if (ST_InputButtonDown(KEY_DDOWN))
    {
      ST_EntityModifyYPosition(link_o_e, 1);
      ST_EntitySetDirection(link_o_e, "south");
    }

    /* Turn on/off "walking" flag */
    if (!ST_InputButtonDown(KEY_DDOWN) && !ST_InputButtonDown(KEY_DUP) &&
      !ST_InputButtonDown(KEY_DRIGHT) && !ST_InputButtonDown(KEY_DLEFT))
      ST_EntityFlagOff(link_o_e, 0);
    else
      ST_EntityFlagOn(link_o_e, 0);

    /* Scroll debugger if L+Up or L+Down is pressed */
    if (ST_InputButtonDown(KEY_DUP) && ST_InputButtonDown(KEY_L))
      ST_DebugScrollUp(1);
    if (ST_InputButtonDown(KEY_DDOWN) && ST_InputButtonDown(KEY_L))
      ST_DebugScrollDown(1);

    /* Turn debugger on/off with Select */
    if (ST_InputButtonPressed(KEY_SELECT))
    {
      if(ST_DebugGet())
        ST_DebugSetOff();
      else
        ST_DebugSetOn();
    }

    /* Check the "walking" flag and set tempstr accordingly */
    if (ST_EntityFlagGet(link_o_e, 0))
      sprintf(tempstr, "walking %s", link_o_e->dir);
    else
      sprintf(tempstr, "standing %s", link_o_e->dir);

    /* Set Link's animation by name and render it */
    ST_EntitySetAnimationName(link_o_e, tempstr);
    ST_RenderEntity(link_o_e);

    /* Render the debugger */
    ST_DebugDisplay();

    /* End the current frame */
    ST_RenderEndRender();
  }

  /* Free the entity and spritesheet from memory */
  ST_EntityFreeEntity(link_o_e);
  ST_SpritesheetFreeSpritesheet(link_o_s);

  /* Finish spritetools */
  ST_Fini();

  /* Close program with return code 0 */
  return 0;
}

```

### Nav: [(Prev)](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-5.-Animations-from-Frames) [(Home)](https://github.com/BtheDestroyer/SpriteTools/wiki)