# JSON project settings
In your JSON file called `project.json` You can customize it for your needs in your Doom project by using a notepad or the GUI that pack-o-daemon brings you up in the settings button.

There are 5 main parts that conforms your JSON file and those are:

## Project Parts
This object tells the program to define the Project parts for your project, like Core, Resources, Music, Maps...

**Properties**
* The _**key value**_ will define the name of the project part.
* **release**: The release tag. `(like v1, 2.0, 1.0a, ...)`
* **filename**: The name of the output pk3 file
* **acscomp**: Allow acs compilation? `(_true_ or _false_)`
* **sourcedir**: Source directory where the program will zip from.
* **distdir**: Distribution directory where the program will send the zip to.
* **notxt**: Allow text modification? like string replacing and add the other text stuff? `(_true_ or _false_)`
* **skipped**: This part is usually skipped from buildings?

## Build Settings
The core stuff where you edit the properties of the pack-o-daemon for the project.  

**Properties**
* **name**: The name of your project, and the zip name when packed up.
* **tag**: The version tag of your project.
* **build_dir**: The base directory where your project locates. Assuming the directory is in the same directory as Pack-o-daemon.
* **zip_compress_type**: The zip compression type for your output type. `("deflated","bzip2","lzma","stored")`
* **zip_dir**: The directory where your project will be packed. Assuming the directory is in the same directory as Pack-o-daemon and inside the build directory.
* **build_skip_files**: The list of file extensions to skip when building. Inside an array `([.exe, .git, ...])`
* **build_add_files**: The list of files to add when disabling _notxt_ in the project part, and when making a version.
* **build_flags**: The pre-loaded build flags when re-booting pack-o-daemon.
* **string_replacer**: The string replacer settings, here you have a pair of properties.
> * **string_to_replace**: The strings to replace in each file. Defined as the following.
> > * The _**key value**_ will define the string to replace.
> > * **type**: The type of replacement. `(label, file, tag or date)`
> > * **content**: The content for the replace depending on what _type_ of replacement. Defined as the following
> > > * **label**: A custom string.
> > > * **file**: The file to copy the contents from.
> > > * **tag**: The project tag.
> > > * **date**: The date, in the python format.
> * **files_to_replace**: The list of target files to rewrite with the string replacer. In array `([language.txt, gameinfo.txt, ...])`

## Play Settings
All the settings for the play dialog.
* **sourceport_path**: The path of the executeable to run when pressing play. (like zandronum, skulltag, gzdoom...)
* **pwads_before**: The path of pwads to add before your generated files. In array.
* **pwads_after**: The path of pwads to add after your generated files. In array.
* **iwad_path**: The path of the iwad to use.
* **map**: The name of the map to start on.
* **extra_params**: The other misc parameters for the sourceport.

## Acs compilation
* **type**: The type of compilation. `(acc or bcc)`
* **executeable**: The path of executeable for your acs compiler.
* **extra_params**: The extra parameters to add for the compiler.

## Command execution
* **name**: The name of the command.
* **cmd**: The full command to execute.
