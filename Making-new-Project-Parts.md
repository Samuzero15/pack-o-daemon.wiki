Also known as splitting your project into multiple files.

A project part is, an extra file that requires your project to run. Splitting your project in different parts is recommended for easier downloads with Doomseeker, and specially if your project is large.

[I did explained it briefly](https://github.com/Samuzero15/pack-o-daemon/wiki/Json-Project-Settings) on what the `project.json` contains and what properties define new project parts. However, in case you did'nt understand or you did understood but you want to make sure if you did it correctly, this wiki page will explain on how to add new Project Parts on Pack-O-Daemon.

For this tutorial, we are using the demo project folder that we already built from the wiki pages, [Getting Started](https://github.com/Samuzero15/pack-o-daemon/wiki/Getting-started) and [Setting Up ACS Compilation](https://github.com/Samuzero15/pack-o-daemon/wiki/Setting-Up-ACS-Compilation), if you need a refresher, click on these links.

## Step 1: Edit the project.json file

To begin, close Pack-O-Daemon and go to your project.json file.

Now focus on the `"project_parts"` component from the whole file.

```
{
    "project_parts": {
        "Source": {
            "release": "v0",
            "filename": "my_mod",
            "acscomp": true,
            "sourcedir": "src",
            "distdir": "dist",
            "notxt": false,
            "skipped": false
        }
    },...
```

Here it is how the `"Source"` part is defined. And the folder to work in Pack-o-Daemon as the **sourcedir** is `"src"`, therefore that's the reason of why the folder `src` was previously created.

So, what if I want to make a new folder for adding some soundtracks?

Well, to define a new project part, simply copy and paste the same `"Source"` definition into the `project.json` file like this:

```
{
    "project_parts": {
        "Source": {
            "release": "v0",
            "filename": "my_mod",
            "acscomp": true,
            "sourcedir": "src",
            "distdir": "dist",
            "notxt": false,
            "skipped": false
        }, 
        "Source": {
            "release": "v0",
            "filename": "my_mod",
            "acscomp": true,
            "sourcedir": "src",
            "distdir": "dist",
            "notxt": false,
            "skipped": false
        }
    },...
```

The comma between the original `"Source"` and the copied `"Source"` is mandatory, and both of these objects must be inside the `"project_parts"` object.

Now we can start editing our copied `"Source"` object. Customize it as much as you want. 

```
{
    "project_parts": {
        "Source": {
            "release": "v0",
            "filename": "my_mod",
            "acscomp": true,
            "sourcedir": "src",
            "distdir": "dist",
            "notxt": false,
            "skipped": false
        }, 
        "Music": {
            "release": "v0",
            "filename": "my_mod_music",
            "acscomp": false,
            "sourcedir": "music",
            "distdir": "dist",
            "notxt": false,
            "skipped": false
        }
    },...
```

The changes made for this new part are the following:
* Renamed the **key** from "Source" to "Music".
* Setted **acscomp** to `false`.
* **sourcedir** is changed from `src` to `music`.
* **filename** is renamed from `"my_mod"` to `"my_mod_music"`

If you need more info about the properties of a project part, look at the [Json Project Settings Page](https://github.com/Samuzero15/pack-o-daemon/wiki/Json-Project-Settings)

After doing these changes, we save the `project.json` file and close it.

## Step 2: Make a new folder

Now, the rest is easy, make a new folder called music, as we did defined it on the **sourcedir** in the Step 1.

![New folder omg](https://i.imgur.com/GKKkuwU.png)

Now we can open our Pack-O-Daemon and...

## Step 3: Profit!

If everything is done correctly you will see the **Music** part check box in your Pack-O-Daemon!

![Pack-O-Daemon showing Music part whee](https://i.imgur.com/4uYSoyz.png)

With this new folder we can add some songs for our project, or add whatever you want, and with it, the same building and testing rules are valid for this new project part, so now you can build and play your music for your doom project using the Pack-O-Daemon!

If you want to focus on making more changes in **Source** than in **Music** on this example, you can check the **Music** part from the **"Skip build for"**, if you wish to skip that build for that part. This is where Pack-O-Daemon is good at, in dividing and conquering.

Session is over, now get outta here and do something cool!