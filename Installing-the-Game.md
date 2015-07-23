### Requirements

* You must have the Java Runtime Environment (JRE) installed with at least version 7.
* Believe currently runs on the following operating systems:
  * Windows Vista up to Windows 8.1
  * Ubuntu Linux starting at version 12.10

### Downloading the Game

The latest version of the game can be found [here](https://dl.dropboxusercontent.com/u/41565231/Believe.zip).

### Installing the Game

* Extract the files from the `.zip` file to the directory you wish to keep the game in.
* Find `MusicGame.jar` in the directory you just extracted.
* To begin playing the game, run the `.jar`. Double-clicking it is usually enough on Windows, though depending on your settings for Java applications, it might differ.
  * If you wish to use the command line, you can use the following command to run the game:

          java -jar MusicGame.jar

### Building the Game

This requires that you have Ant installed on your system. Checkout the source code in a directory of your choice. Assuming this directory is named Believe:

* Find `buildScript.xml` in `Believe/scripts`.
* Using ant, run the `buildGame` target.
* Find `MusicGame.jar` in `Believe/bin-release/`.
* To begin playing the game, run the `.jar`. Double-clicking it is usually enough on Windows, though depending on your settings for Java applications, it might differ.
  * If you wish to use the command line, you can use the following command to run the game:

          java -jar MusicGame.jar

For instructions on how to [play the game](https://github.com/leodenault/Believe/wiki/Playing-the-Game), see this page.
