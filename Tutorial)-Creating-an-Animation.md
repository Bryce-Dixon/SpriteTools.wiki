# 1. Preparing Your Spritesheet
When creating a spritesheet, make sure each of the frames of animation are starting from the left and with each frame is directly to the right of the previous one. Also, all frames of an animation must be the same size. Different animations on the same spritesheet can have different sizes, but it's recommended that all animations are the same size if possible.

Here's an example of a spritesheet for Link from The Legend of Zelda: Minish Cap.

![Example Spritesheet](https://www.dropbox.com/s/wfkykx58om3afg0/Overworld.png?dl=1)

# 2. Importing Your Spritesheet for SF2D
First, export your spritesheet in a .c format. If you don't know how to do this, Gimp is a free multiplatform image editor that allows you to export in .c. Once it's exported, open it and make sure the first line is `const struct {`. If it contains something like `static`, *make sure to remove it*! Then, put the image's .c file into `/source/textures/` so it can be read by the compiler.

In your `main.c`, add the following block before the `main()` function:

```C
extern const struct {
	unsigned int width;
	unsigned int height;
	unsigned int bytes_per_pixel;
	unsigned char pixel_data[];
} IMAGE_NAME;
```

Make sure you change `IMAGE_NAME` to whatever the name was in your image's .c file, in my case, it's Link_Overworld.

![My image's .c](http://puu.sh/qfiV7/0071c39d42.png)

# 3. Making the Animation variable

Animation variables are stored in the structure type `st_anim`.

```C
st_anim{
    unsigned int frames;      //number of frames in the animation
    unsigned int currentframe;//current frame of the animation for use in st_animation_frame_current()
    unsigned int framepause;  //number of frames to wait before displaying the next frame of the anim
    unsigned int pausedframes;//number of frames paused with st_animation_play()
    unsigned int ytop;        //top pixel of the first frame in the spritesheet
    unsigned int xleft;       //left pixel of the first frame in the spritesheet
    unsigned int width;       //width of each frame in the animation
    unsigned int height;      //height of each frame in the animation
    sf2d_texture *texture;    //spritesheet of the animation
}
```

You can make an animation with the functions `st_animation_create()` and `st_animation_create_simple()` in your `main()` function before the `while()` loop like this:

    st_anim ANIM_NAME = st_animation_create(sf2d_texture *texture, int frames, int framepause, int ytop, int xleft, int width, int height);
    st_anim ANIM_NAME = st_animation_create_simple(sf2d_texture *texture, int frames, int width, int height);

**Note**: `int frames` starts counting at 0, meaning an animation that's 5 frames long would put `4`.

Example:

    st_anim ANIM_NAME = st_animation_create(IMAGE_NAME, 3, 0, 0, 0, 32, 32);
    st_anim Link_Overworld_Walking_Down = st_animation_create(Link_Overworld, 9, 2, 0, 26, 26, 26);

The difference between the two is that `st_animation_create_simple()` doesn't allow you to define `framepause`, `ytop`, or `xleft`, meaning it should really only be used if your animation is one frame and located at the top left of your spritesheet. For example, my spritesheet's "Standing Down" animation is only 1 frame and located at the top left, so I used the shorter function.

## Navigation
### [----{Next}-->](https://github.com/BtheDestroyer/SpriteTools/wiki/Tutorial\)-Rendering-an-Animation)