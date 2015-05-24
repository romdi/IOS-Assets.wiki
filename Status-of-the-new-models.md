# What we have

### Maya file #1
Has nearly everything.
- All animation frames
- Every body part in all levels of detail
- Everything rigged
- Old UV map

### Maya file #2
Reference file created from #1 without the animation frames and with joint controls reset

### Maya file #3
Has the new uv map

### Maya file #4
Has the default pose, but not much more

# What we did

File #1 didn't include a symmetrical default pose we could use for adding new body parts and editing the uv map in a symmetrical way.

File #2 was created by making a copy of #1, deleting all animation frames and resetting the joint controls.

The controls were reset manually using File #4 as reference. We went through the controls manually and set the value of the controls in #4 as not every control could be set to a proper pose by just setting it to 0. Finding every control was difficult and the pose is still not 100% symmetrical. It's very close, but there seems to be at least one control which is still not identical to its counter part in #4.

# What we need to do

### Merge the new uv map into the reference file
The original UV map is fine in principle for a human model, but makes kit creation difficult with the way it's laid out.

What we need is a UV map similar to FIFA and PES which allows us to use straight lines vertically and horizontally on the front, back and sleeves in Photoshop and have the lines show up straight in the game.

### Fix the bone enumeration
There are too many bones in the exported .smd file.
Things like hair meshes incorrectly show up as separate bones.

### Set up the animations either in one file or split up
Currently all animations are in one big timeline and aren't marked for easy look-up and editing.
Either mark them in the timeline or put every animation in its own file.
Keeping them in one big timeline might be better.
We have to discuss which the better strategy is.

### Configure the animations in the .qc file including blends
We have to set the proper parameters in the .qc file and set up the blends so we can play an arm waving animation while playing the run animation etc..

### Find a way to mirror animations
Shot animations should be available for both feet