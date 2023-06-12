# Reading This Tutorial
* Words that appear `like this` are commands that you need to run in the Terminal. You'll need to press Enter after typing or copying them in.
* I am assuming, when you install Linux, you will choose the name pascal. If not any commands that use the word pascal will need to be replaced with the name you chose.
* I wrote this assuming you have close to zero computer skill, sorry if its too basic. 😅
* When [🎦] appears, I've created a gif for this portion. Click the 🎦 to watch.

# Windows Terminal
1. Open Microsoft Store app from the Start Menu and search for Windows Terminal. Click Get and install Windows Terminal. When its done, click Open.
2. I suggest setting it as your default terminal program [🎦](https://i.imgur.com/2t6o8Xv.gif), but this is not required.
3. Close Windows Terminal.

# WSL
1. Open Windows Terminal with elevated permissions by searching for it in the Start Menu, right clicking, and choosing "More > Open as Administrator". (More may not appear.)
2. Enable the Windows Subsystem for Linux.

	`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`

3. Enable the Virtual Machine feature.

	`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`

4. Make WSL2 the default version.

	`wsl --set-default-version 2`

5. Install Ubuntu. Another window will open after you run this command, which is fine.

	`wsl.exe --install -d Ubuntu`

# Ubuntu
1. The new window will ask for a username and password. It can be whatever you want, but you will need to remember the password. When the typing the password, the characters won't appear as you type them. That's okay. 
2. Once the installation finishes, close both terminal windows.
3. Open a new Windows Terminal (not elevated permissions)  [🎦](https://i.imgur.com/KpZaZOa.gif)
4. I suggest making Ubuntu the default profile [🎦](https://i.imgur.com/gNO8CDs.gif).
5. Update Ubuntu. You'll need to enter your password.

	`sudo apt update -y && sudo apt upgrade -y`

6. Install build-essential, git, libpng-dev, and zip. You'll need to enter your password, and when asked, type y and hit Enter.

	`sudo apt install build-essential git libpng-dev unzip`

7. Install devkitPro. You'll need to enter your password, and when asked, type y and hit Enter.

	`wget https://apt.devkitpro.org/install-devkitpro-pacman && chmod +x install-devkitpro-pacman && sudo ./install-devkitpro-pacman`

8. Install GBA Development Package. You'll need hit Enter when presented with a list of options, and then and when asked, type y and hit Enter.

	`sudo dkp-pacman -S gba-dev`

9. Close Windows Terminal, then open it again.
10. Check that devkitpro and devkitARM are installed in the right places. Your output should look identical to this. [🎦](https://i.imgur.com/t7Jt86G.gif)

	`echo $DEVKITPRO ; echo $DEVKITARM`

should return

```
/opt/devkitpro
/opt/devkitpro/devkitARM
```	

# Decomps
1. Install [mGBA](https://mgba.io/downloads.html), preferably the 64-bit installer. You shouldn't need to adjust anything. [🎦](https://i.imgur.com/kOI3z1N.gif)

2. Download agbcc and our project folder.

	`git clone https://github.com/pret/agbcc ; git clone https://github.com/PokemonSanFran/pokeemerald-expansion psf-expansion`

3. Go into agbcc's directory, run the build script, and then install agbcc into our project folder.

	`cd agbcc && ./build.sh && ./install.sh ../psf-expansion`

4. Open Windows Explorer. (Win + E) and go to your linux home directory by pasting the following in your address bar: \\\\wsl.localhost\Ubuntu\home\pascal 

5. Open .bashrc in your plain text editor [🎦](https://i.imgur.com/2Yr7E9F.gif). I suggest [Sublime Text](https://www.sublimetext.com/) or [Notepad ++](https://notepad-plus-plus.org/) but plain old Notepad also works.

6. Change .bashrc to match what is shown below. Save and close the file.

```diff
# some more ls aliases
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'

+ # Build the game using all the available cores, then kill mGBA, then open the game that was just built.
+ alias makegame="(make -s -j$((`nproc`+1)) 2>&1) && (cmd.exe /c Taskkill /IM 'mGBA.exe' && cmd.exe /c Taskkill /IM 'mGBA.exe' ; /mnt/c/Windows/System32/cmd.exe /C start '\\\\wsl.localhost\Ubuntu\home\pascal\psf-expansion\pokeemerald.gba')"
+
# Add an "alert" alias for long running commands.  Use like so:
```	

8. Reset windows terminal.

	`exec bash`

9. Switch to the Pascal Soundfont branch.

	`cd psf-expansion && git checkout pascal-soundfont-expansion`

12. [Download the notecharts zip](https://files.catbox.moe/nccjbp.zip), and then copy them into \\\\wsl.localhost\Ubuntu\home\pascal\psf-expansion\sound\notecharts. This will take a _while_. We need to get these info .aif format... someday.

13. Clean up the old notecharts, unzip the new notecharts into the correct folder, and then delete the zip.

	`rm sound/notecharts/notechart-29.dmp && rm sound/notecharts/notechart-48.dmp && unzip sound/notecharts/nccjbp.zip && rm sound/notecharts/nccjbp.zip`

13. Build the game [🎦](https://i.imgur.com/hF0qdz0.gif). After entering this command, mGBA should open with Pokémon Emerald.

	`makegame`

14. Customize your keyboard controls in mGBA. In MGBA, go to Tools > Settings > Keyboard.

Click "Set All" in the middle, and then as each button on the GBA is highlighted, press the keyboard key you want mapped to that button.

On the left side of the currently open screen, go to Shortcuts > Emulation > Fast forward (held) [🎦](https://i.imgur.com/WI8nNqI.gif) and set a key there. This will make things speed up when this key is held down.

# Adding Music

1. Make sure you're the game's root directory.

	`cd ~/psf-expansion`

2. Create the arrangement. Make sure your midi filename has no spaces or parenthesis. For our example, we'll be using **mus_pascal_center.mid**.

3. Save / export the song [🎦](https://i.imgur.com/zlews6i.gif) into the **sound/songs/midi** folder of the project. This may take a while.

4. Open **sound/song_table.inc** in your text editor and make the following changes at the bottom of the file. Save and close the file.

```diff
	song ph_nurse_blend, 2, 2
	song ph_nurse_held, 2, 2
	song ph_nurse_solo, 2, 2
+   song mus_pascal_center, 0, 0
```	

> The first 0 represents which music player you are using. 0 is used for background music, and 1-3 are used for sound effects. Each music player can only be playing one thing at a time, so multiple sound effect players are needed to be able to have multiple sound effects play at once. If you're adding a sound effect, use on of those three sound effect players. The second 0 here has, as of yet, an unknown purpose. It's always the same number as the prior number, so just stick with that.

5. Open **ld_script.txt** in your text editor and make the following changes at the bottom of the file. Save and close the file.

```diff
        sound/songs/midi/ph_nurse_blend.o(.rodata);
        sound/songs/midi/ph_nurse_held.o(.rodata);
        sound/songs/midi/ph_nurse_solo.o(.rodata);
+		sound/songs/midi/mus_pascal_center.o(.rodata);
    } =0
```	

6. Open **songs.mk** in your text editor and make the following changes at the bottom of the file. Save and close the file.

```diff
$(MID_SUBDIR)/se_dex_search.s: %.s: %.mid
	$(MID) $< $@ -E -R$(STD_REVERB) -G127 -v100 -P5

+$(MID_SUBDIR)/mus_pascal_center.s: %.s: %.mid
+	$(MID) $< $@ -E -R$(STD_REVERB) -G191 -V092 -P1
```	

* **STD_REVERB** means standard reverberation
* **G191** means voicegroup 191 (we only have 191 and 192)
* **V092** means master volume is 92
* **P1** means priority 1

7. Open **include/constants/songs.h** in your text editor and make the following changes at the bottom of the file. Save and close the file.

```diff
#define PH_NURSE_BLEND              607
#define PH_NURSE_HELD               608
#define PH_NURSE_SOLO               609
+ #define MUS_PASCAL_CENTER           610
```	

8. Open **data/scripts/debug.inc** in your text editor and make the following changes. The name you use must match the name used in the last step. Save and close the file.

```diff
Debug_Script_1::
+ playbgm MUS_PASCAL_CENTER, TRUE
	end
```	

9. Compile the game.

	`makegame`

10. Play through the game until you're inside the truck. Save the game.

11. Press the **R_BUTTON** and **START_BUTTON** at the same time to open the debug menu [🎦](https://i.imgur.com/3Kx14ey.gif). Go to Scripts, and Script 1. Your song will begin playing!

Note: If editing the text files is too slow, you can use a terminal based program like **nano**. I personally use **vim**, but its got a very steep learning curve. To edit files in **nano**, just run: 
	`nano include/constants/songs.h`

# Footnotes

The last portion of this tutorial is just a simplified version of [How To Add, Edit, And Understand Music in Pokeemerald](https://www.pokecommunity.com/showthread.php?t=444317). Reading it might be useful to you for other decomp projects (and this one).