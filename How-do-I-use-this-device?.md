These instructions will get you up and running quickly! (may not actually configure your device correctly)...

**Initial Setup**

* Unpack the game and ensure that all the connections are plugged into the correct pins on the Arduino. Refer to this wiring diagram. (INSERT DIAGRAM)
  * Plug your Arduino into your computer.
* Prepare your installation environment.
  * Use the song list to determine which version includes the songs one wants to play. Download the latest version of “RhythmBeep-su” and extract it to your Desktop.
  * Open the Arduino project, select your Arduino on its COM port, and press upload!
* Prepare your SD card.
  * Included in your download should be a folder labelled “SDCARD.” Copy the contents of that folder onto the SD Card. The SD card should be less than 32GB (not SDXC) and formatted as a FAT16/32 filesystem.
  * Plug your SD card into the slot.
* Reset your device by pressing the physical reset switch.
  * The game should start running.

**Gameplay**
* Splashscreen
  * On boot, a splash screen should display an animated text scroll. You should see the title “RhythmBeep-su!: The Game that Beats Back!”
  * If any essential components are undetected, the game will not proceed and log any error messages to Serial and Display.
* Song Selection
  * The game will then display the potential beats to play! You have a five-second timer to confirm which beat map to play. If you miss your cue to press the button, don’t worry! It’ll loop back around.
  * The program will exit after three minutes to conserve power; you must reset the device from this state.
* Beat Map
  * Once the map is loaded, beats should start appearing on the display.
  * To get a score, swipe the potentiometer left and right to move the cursor that should be visible blinking. You must press the button before the beat clears itself.
  * If you miss the beat, no worries; you’ll just miss getting the score!
* Final Score Ending
  * You will be dropped into an infinite looping screen at the song's end. It’ll tell you the beats you’ve hit, the total number of beats in the beat, your missed beats, your accuracy, and your rank.
  * To exit or play again, please press the reset button.
