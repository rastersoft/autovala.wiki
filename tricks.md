# Tricks for Autovala

## Creating several binaries

By default, Autovala presumes that every source file inside SRC or its subdirectories belongs to a single binary. But maybe you want to generate several binaries because your program needs several executables.

Let's suppose that you have a folder hierarchy like this:

    src
     +file1.vala
     +file2.vala
     +a_folder
     |   +file3.vala
     |   +file4.vala
     |
     +another_folder
         +file5.vala
         +file6.vala
