# Text from the program:
This part of the program will try to automatically determine the base directories that need to be converted.
But before we do that, we need to determine how many directory levels deep you want to convert separately.
The deeper the level you go, the more you will need to specify what directory replaces those.
For instance 1 directory level deep is just the drive letter like 'c:\\'.
Or 4 directory levels might be something like 'C:\Users\user\Downloads\\'.
I would recommend starting with 1 and go deeper if necessary.

# Example of directory depth count depth count:
This example torrent "save_path" has a directory depth of 5. C:\users\john_doe\Downloads\Torrents\
1. C:
2. users
3. john_doe
4. Downloads
5. Torrents

Essentially, the program looks at every "save_path" and the uses "\\" as a deliminator and then counts the depth.

# How the program uses this:
When you specify the Directory Depth number "Please enter the number directories deep: " (for example 3), the program then looks at every "save_path" at 3 levels deep. From there, it adds any distinct values to a base path replacement list. So for instance, in this short list of Save paths:

1. C:\users\john_doe\Downloads\Torrents\music\
2. C:\users\john_doe\Downloads\Torrents\movies\
3. z:\repository\linux_distros\raspberry_pi\
4. z:\repository\linux_distros\x64\
5. d:\
6. c:\temp\

Telling the program to do 3 directories deep will yield this list of base paths:

1. C:\users\john_doe\Downloads\
2. z:\repository\linux_distros\
3. c:\temp\
4. d:\

I should also mention that the program orders those from most specific to least specific to ensure proper modifications.
Now that the base paths for replacement have been decided, you now need to chose replacements

1. C:\users\john_doe\Downloads\ --- /home/john_doe/Downloads
2. Z:\repository\linux_distros\ ----- /z/repository/linux_distros
3. C:\temp\ ------------------------ /temp/
4. D:\ ------------------------------ /mnt/d/

For the save_path list above that will convert the save paths to:
1. /home/john_doe/Downloads/Torrents/music/
2. /home/john_doe/Downloads/Torrents/movies/
3. /z/repository/linux_distros/raspberry_pi/
4. /z/repository/linux_distros/x64/
5. /temp/
6. /mnt/d/

As you can see, the directory paths deeper than the base path just have the "\\" replaced with a "/".
In the program once a "save_path" is matched for replacement, it sets a modified variable so that the save_path won't be matched for replacement again with less specific base paths.
