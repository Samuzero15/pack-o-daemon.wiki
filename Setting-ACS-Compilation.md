## Preparation
This page of the wiki is pretty much the continuation of the **[Getting Started](https://github.com/Samuzero15/pack-o-daemon/wiki/Getting-started)** wiki page. If you did'nt read it, I suggest you to take a look.

In the Getting Started Page, we got the project folder like this.

![Step 0](https://i.imgur.com/nXwHAcZ.png)

Now, what if we want to compile ACS Scripts in this project using Pack-O-Daemon?

## Step 1: Get a Compiler.

Let's make a folder. The `tools` folder (you can name it whatever you want).

![Step 1.1](https://i.imgur.com/2Lxkapu.png)

And in there, we add the acs compiler that you wish.

![Step 1.2](https://i.imgur.com/y6HzHPb.png)

Why 2 ACS compilers? Well, just in case that you have 2 computers and you have different bit processors. 

It is not necesary to add 2 compilers, just 1 will be fine.

Currently it is supported the ACC and BCC compilers. (I have no idea how GDCC works :()

## Step 2: Edit your settings and your project.json file.

Before doing any ACS stuff. We should tell the Pack-O-Daemon, what compiler should we use.

Click on the **Settings Button** in the Pack-o-Daemon, and search the tab "**Acs Compilation**" in the Settings dialog.

![Step 2.1](https://i.imgur.com/mtfUxG9.png)

Here, specify what type of compilation should be used **(acc or bcc)**.
* In **acc** type, all **.acs** library files are targeted to be compilated.
* In **bcc** type, all **.bcs** library files are targeted to be compilated.

Once you decided, add the route to your compiler to use.

![Step 2.2](https://i.imgur.com/o07LuAL.png)

Save the changes, and close Pack-O-Daemon, we are almost there.

Open the `project.json` file and go to the **"project_parts"** property, just in the "Source" object.

Now enable the ACS Compilation for this project part by changing **acscomp** to **true**. Now your `project.json` should look like this.

![Step 2.3](https://i.imgur.com/VzS8NBr.png)

Save the file, and open Pack-O-Daemon again.

(you could also modify the acs_compilation settings with the text editor on the project.json file... but eh, gotta introduce the settings button somehow lol)

## Step 3: Add a dummy script for testing.

Alright, we are ready! Let's do some ACS!

For the sake of simplicity again, we are going to add a `test.acs` file inside `src`.

So, open the `src` folder, and make a new file, called `test.acs`.

![Step 3.1](https://i.imgur.com/aPINrAK.png)

Now, let's script something really simple. 

Let's just greet our player by printing "Hello world from Pack-O-Daemon" upon entering the map.

![Step 3.2](https://i.imgur.com/6JtLbKE.png)

_**Pack-O-Daemon targets libraries**_, so, the `#library` directive is necessary to make it work.

## Step 4: Compile with Pack-o-Daemon

Now, press the **Build Button** in Pack-O-Daemon. And wait for it...

![Step 4.1](https://i.imgur.com/r5fTSca.png)

Whoops, we forgot the quotation marks between the library directive of TEST! 

Pack-O-Daemon is a smart boi :), so smart that it will not continue building the project until you either fix the problem and **Retry** the compilation, OR **Abort** it, and fail to build the project.

Let's get back to the `test.acs` file and fix that up.

![Step 4.2](https://i.imgur.com/5EU6tZe.png)

Good, now let's retry again, by pressing the **Retry** button in the ACS output dialog.

And, if you pressed the **Abort** button, don't worry, just press the **Build** button again in the main window.

![Step 4.3](https://i.imgur.com/rDlwDOQ.png)

Much better. If everything goes well, you will see that your files have been compilated and included into the mod!

## Step 5: Test your project.

Now, if we press the **Play > Play Project** buttons in Pack-O-Daemon, and check our mod in our sourceport, our message is not showing yet.

![(Heh, recycled image, lul)](https://i.imgur.com/wdHybsT.png)

That's because we forgot to add a LOADACS file. So, let's do that.

Get to `src` folder and make a new file called LOADACS, write "TEST" in there (our defined library), and save the changes.

![(Step 5.1)](https://i.imgur.com/fugTjcT.png)

Close the file, and press the Build button.

![(Step 5.2)](https://i.imgur.com/HZ8KpCW.png)

And now, let's test it again, **Play > Play Project** buttons.

![(Step 5.3)](https://i.imgur.com/mN2uM7f.png)

There you have it! Now our script works, and it works in every map!

So, now that you can do ACS using Pack-O-Daemon, let's summarize the workflow for ACS.
* Add new **.acs** or **.bcs** files (depending on what type of compilation you choose) into `src` folder.
* Build the project by pressing the **Build** button.
* If you have any errors, fix them and press **Retry**, or press **Abort** to cancel the build and repeat the last step.
* Now, after the build, test your project by pressing the **Play > Play Project** buttons.
* Repeat until you're satisfied.

Now, go out there and build something amazing :D