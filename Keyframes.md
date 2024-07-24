Keyframes are global assets used throughout each difficulty for different reasons. Most of them use images or audio as a base, and in the charter, are stored as presets under Animations, Effects, Backgrounds, and Voice Banks. To create a Keyframe preset, right-click a file name in the charter to select what kind of keyframe or preset you want to make. If it's a preset, you can edit it by right-clicking on it and selecting "Edit Asset". Left-clicking will create one of the keyframes below labeled with (Default) depending on the file type. So for images, it's an animation loop, and for audio, it's a oneshot.
I've categorized these types into Image, Audio, and Other keyframes.
# Image
Image Keyframes load PNGs and JPGs/JPEGs
## Animation Loops (Default)
Animation Loops are one of the essentials in Beat Banger modding. When creating an animation, you set the Sheet Data values based on the number of rows for Horizontal Frames, number of columns for Vertical Frames, and how many non-empty slots there are for the total number of frames.
Additionally, you can change the scale of the animation with the Scale Multiplier value to be a number of times big, the default being 1x.
## Effects
Effects are exactly what you think they are, they're effects that pop up in front of the animation and go away when done, usually placed next to animation loops. They have the same Sheet Data requirement, but you can set the duration of how long it will play until it disappears.
## Backgrounds
Backgrounds are static images that appear behind the animation loops. Unlike animation loops, the first one is not pre-loaded, meaning if you have a Song Offset and want the background to appear immediately, you have to place it at the negative of the Song Offset time. These only have two values, [Expand Mode](https://docs.godotengine.org/en/stable/classes/class_texturerect.html#enum-texturerect-expandmode) and [Stretch Mode](https://docs.godotengine.org/en/stable/classes/class_texturerect.html#enum-texturerect-stretchmode), which are based on Godot's TextureRect class. Experiment with these to see how to get your backgrounds scaled correctly. A blank preset is provided in the "Add" menu tab.
# Audio
Audio Keyframes load OGGs and MP3s
## Oneshot Audio (Default)
Oneshots are one-off sounds that play when the keyframe is passed.
## Sound Loops
Sound Loops change the sound that plays after hitting a note when the keyframe is passed. A blank preset is provided in the "Add" menu tab.
## Voice Banks
Voice Banks are a different beast, they can store multiple different audio paths and plays them in order via index wrapping. You will need at least one audio path to be able to create the preset. Once you have that, you have a selection of available audio files that you can insert and rearrange in the Voice Bank. A blank preset is provided in the "Add" menu tab.
# Other
These ones don't load any files
## Shutters
When a Shutter Keyframe is placed, it plays a camera shutter transition when the keyframe is passed. And that's it.
## BPM Changers
Otherwise known as Modifiers, these change the BPM of the song when the keyframe is passed. They are mainly for charting and don't do anything in-game, except for the first Modifier in the chart which is used for the Level Select menu. You also can't delete the modifier at timestamp 0, but you can click on them to set the new BPM value.