### What is a level flow file?

A level flow file is a `.lfl` file that is read by the game to produce a level. This file defines the song that the game should play and the beats that accompany it. A level flow file is actually a text file and can therefore be manually edited by anyone with a text editor. For an example of a level flow file, look in the customLevelFlowFiles directory where you installed the game for `Example.lfl`.

### Structure of a level flow file

A level flow file has the following general structure:

    TopBarImage = res/graphics/sprites/testScoreBar.png
    Song = customSongs/MySong.ogg
    Keys = a s k l
    Tempo = 145
    Offset = 2500
    SubdivisionImages = res/graphics/sprites/qNoteSheet.png res/graphics/sprites/eNoteSheet.png

    BEGIN
    ----
    ----

    ...

    ----
    ----
    END

The file can be split into two parts.

#### Configuration

Every line before the `BEGIN` term is part of the configuration. It consists of name and value pairs. Each of the following values are mandatory for the level to work.

##### TopBarImage

This line should be exactly as written above, as it will soon be removed from the possible configuration values. It is the image that is used at the top of the playing area as a visual reference for timing beats.

##### Song

This is the file that is used to play the song in the level. The path should start with `customSongs/` and end with the path to the file in the `customSongs` directory.

##### Keys

These are the keys that will be used to detect the player's keystrokes when matching the beats. Since the TopBarImage attribute will always be the same for now, it is recommended to leave the keys to A, S, K, and L. It is possible to use other keys, with more or less of them as well, however the top bar image will not change to reflect this.

##### Tempo

This is the tempo of the song, in beats per minute (BPM).

##### Offset

This is the number of milliseconds of silence before the song starts playing.

##### SubdivisionImages

This is the set of images used to represent quarter notes, eighth notes, sixteenth notes, and so on, assuming that a song is in 4/4. Specifying a single image means that the level contains only quarter notes. Specifying two images means that the level contains quarter notes and eighth notes. Specifying three images means that the level contains quarter notes, eighth notes, and sixteenth notes. Adding more images continues in a similar progression.

The images that should be used for this attribute are `res/graphics/sprites/qNoteSheet.png`, `res/graphics/sprites/eNoteSheet.png`, and `res/graphics/sprites/sNoteSheet.png`. Currently there are no other images available, however they can be specified more than once. Currently the game doesn't support triplets.

#### Beat specification

This section starts with the `BEGIN` term and ends with the `END` term. In between these two terms is where the layout of the beats is specified.

##### Line

Beats are specified line by line. A line may look like this:

    --x-

Where the dashes represent empty space and an `x` represents a beat. Each dash/beat corresponds to the keys declared in the [configuration](#configuration) section in the same order as specified. So, for the previous line, the `x` means that a beat will appear at that line for the K key:

    --x-
    askl

As another example, if the keys specified in the configuration section were F, B, and H, and there was a line that looked like:

    x-x

Then that would mean that beats would appear for the F and H keys at that line.

##### Lines in groups

A group of lines will mean different things depending on whether the [configuration](#configuration) section specifies that the level contains only quarter notes, quarter notes and eighth notes, etc. In other words, what a group of lines means depends on the number of images specified for the SubdivisionImages attribute in the configuration section.

For example, the following group of lines

    -x--
    ----
    -x--
    ----
    ----
    --x-
    ---x
    --x-

Means different things depending on how many images are specified. If a single image is specified (therefore the level only contains quarter notes), then the group of lines would line up to the beat count in a bar as follows:

    -x--  > 1
    ----  > 2
    -x--  > 3
    ----  > 4
    ----  > 1
    --x-  > 2
    ---x  > 3
    --x-  > 4

However, if two images are specified (therefore the level contains quarter notes and eighth notes), then the group lines up in the following way:

    -x--  > 1
    ----    > 1.5
    -x--  > 2
    ----    > 2.5
    ----  > 3
    --x-    > 3.5
    ---x  > 4
    --x-    > 4.5

Therefore each second line now represents an eighth note in between beat counts. This configuration would be twice as fast as the last one. Finally, if three images are specified, then:

    -x--  > 1
    ----    > 1.25
    -x--    > 1.5
    ----    > 1.75
    ----  > 2
    --x-    > 2.25
    ---x    > 2.5
    --x-    > 2.75

Each line represents a quarter of a beat count. This means that this configuration is twice as fast as the last one, or four times as fast as the first one.