## Step 1 : First step.
Make a new folder.

![Step 1](https://i.imgur.com/j1KJWb0.png)

## Step 2 : Getting Pack-o-Daemon
On Windows, put pack-o-daemon inside of the project folder.

For Linux OS, [read this](https://github.com/Samuzero15/pack-o-daemon/wiki/Pack%E2%80%90O%E2%80%90Daemon-on-Linux) in order to use the program with the terminal.

![Step 2](https://i.imgur.com/qEnXosH.png)

## Step 3 : First time Dialog
Open pack-o-daemon (Double clicking the executeable with Windows or using `pack_o_daemon` in the terminal on Linux [that I already explained here](https://github.com/Samuzero15/pack-o-daemon/wiki/Pack%E2%80%90O%E2%80%90Daemon-on-Linux)). The first time you open it, you will be greeted by this message dialog.

Close it and go to the next step.

![Step 3](https://i.imgur.com/Gamd18I.png)

## Step 4 : Editing your project.json file.
Open the `project.json` file, and edit it to your hearts content.

See [this page](https://github.com/Samuzero15/pack-o-daemon/wiki/About-Json-Project-Settings) for more information about the properties of the project.json file.

For the sake of simplicity, we will leave these settings to their default variables and go to the next step.

![Step 4](https://i.imgur.com/t9zTjqN.png)

## Step 5 : Opening pack-o-daemon again.
Open Pack-O-Daemon again ([Step 3, remember](https://github.com/Samuzero15/pack-o-daemon/wiki/Getting-started/#step-3--first-time-dialog)), and now you will be greeted by this window, your main hub for your Doom project management!

![Step 5](https://i.imgur.com/GR4fdBP.png)

## Step 6 : The Build button.
Of course if you try to do a build, by pressing the build button, it will not actually work at all, becasue there is no folder called `src`, and worst of all, there is no folder at all!

For now, let's make the `src` folder and enter in it.

![Step 6](https://i.imgur.com/gGrFySl.png)

## Step 7 : Adding stuff.
Inside of the src folder, now you can add any kind of stuff that you want, again for the sake of simplicity, I'll make a little decorate file.

The following decorate will make all Doom's Zombiemans a bit stronger. By just setting them to 40 HPs.

Here I used the notepad. But here, you can use ANY text editor, and pretty much any programs that you need. Yes, even SLADE.

![Step 7](https://i.imgur.com/dPQb5Ch.png)

## Step 8 : Pressing the Build button.
Now, press the build button in the Pack-o-Daemon. Wait for it and congratulations! You made your first build!

![Step 8](https://i.imgur.com/NXR42rO.png)

## Step 9 : Checking the results.
Now, let's navigate to the `dist` folder of your project, and check your pk3 file! That's your mod right there!

![Step 9](https://i.imgur.com/718avpp.png)

Now we could just play it with your sourceport and call it a day. BUT, Pack-O-Daemon can do it also for you, so let's go back to Pack-O-Daemon for the next step.

## Step 10 : The Play button.
Press the **Play** button, and you will see a new dialog, where you can specify the sourceport and the IWAD to use, also you can write the map to start on, or maybe add more command lines before even starting the game.

![Step 10](https://i.imgur.com/099Ay5J.png)

## Step 11 : Saving changes on the play dialog, and testing your project.

After doing the last step, on filling the dialog, I suggest you to press the **Save Settings** button, just to keep these settings constant for the next testings.

Now, you're ready to press the **Play Project** button, and there you go! Your wonderful project now runs in Zandronum/GZDoom/Whatever-sourceport-you're-using.

![Step 11](https://i.imgur.com/rCHWSca.png)

## Step 12 : The workflow for the future.

Now, if you payed attention on the [Step 7](https://github.com/Samuzero15/pack-o-daemon/wiki/Getting-started/#step-7--adding-stuff), we did defined a strong Zombieman, but when testing our project, now there is no zombies at all, and that's because we forgot to inherit the zombieman class for this actor.

![Step 12, Little mistake](https://i.imgur.com/ovyk4Q2.png)

Well, in that case, let's fix this mistake, close the game, and go to the `src` folder again. We will edit this, by using the notepad. Once we are done, save these changes.

![Step 12, Fixing the mistake.](https://i.imgur.com/zRTX9sY.png)

Now, press the **Build** button. Wait for it, and now press the **Play** button, then **Play project**.

![Step 12, Finally works as intended.](https://i.imgur.com/wdHybsT.png)

Now the Zombiemans appear, and if you try to shoot them, they will resist more bullets than before. (in a slightly way but, yeah, the changes are there)

So, this is the part where you start to work in your awesome project by doing the following cycle.
* Change the `src` folder, and add stuff or edit it to your likes
* Press the **Build** Button
* Press the **Play** button
* Test your project
* Review your changes and repeat if needed.

There is also the settings button to customize the experience, and the log button for the last changes made in the build or in the play project.

## Need ACS?
**[You want to do ACS scripts in Pack-O-Daemon? Then, get over here.](https://github.com/Samuzero15/pack-o-daemon/wiki/Setting-Up-ACS-Compilation)**

**It's up to you on how you use this tool, Have fun!**