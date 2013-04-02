Autovala is designed as several Vala classes, so it can be embedded easily in other projects. My idea is to embed it as a Gedit plugin; but until then, you can use it from command line.

Before all, you need to install in your project folder the CMake modules for Vala. The repository contains a version modified to work with Valadoc, but you can always download the last oficial version from launchpad using bazaar:

        bzr checkout lp:~elementary-apps/+junk/cmake-modules
        
This will create a folder called *cmake-modules*. Inside it will be a folder
called *cmake*. Copy the later to your project folder.

The first thing to do is to initializate the project. This is done by calling
autovala in your desired project's folder with:

        autovala init PROJECT_NAME
        
This will create a *PROJECT_NAME.avprj* file, with the most basic info about
your project (the format for this file will be explained later). It will also
try to create the basic folders for a vala project, and will show a warning
if they already exist. It will never delete a file, except the *CMakeLists*
files, of course. The folder hierarchy is:

    .
    +src
    +install
    +doc
    +po
    +data
       +icons
       +pixmaps
       +interface
       +local

After that, you can copy the desired files into the corresponding folders
and create your vala source files. When you are OK for the first compilation,
just use Autovala to check the folders and automatically update the .avprj
file with:

        autovala refresh
        
Now the .avprj has all the guessed info about your project, so you can
check and modify it if you want (more on that later), or create the CMakeLists
files from that data using:

        autovala cmake

Since it's very common to call those two commands, one after the other,
you can just use:

        autovala update

which will, first, update your .avprj file, and if there are no errors,
will regenerate the CMakeLists files, all in one command.

These commands can be called from any of the folders or subfolders of the
project, because it will search for the first .avprj file located in the
current folder or upstream.

Once created the CMakeLists.txt files, just go to the folder *install/*
and run *cmake ..* to generate the makefiles and other temporary files.
You can also use *cmake .. -DBUILD_VALADOC=ON* to add Valadoc support.
This is still an experimental feature, that relies on some changes to the
cmake for vala package, so it's possible that it doesn't work for you yet.