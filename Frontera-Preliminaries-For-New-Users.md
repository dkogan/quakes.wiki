Jay created the following summary for Andrea, who already had a TACC account to run on Lonestar 5, which was decommissioned. 
For those who have no account, contact the JPL liason, which is Bryan Bales: he can add you to the QUAKES project and tell you how to get an account and the TACC security token.  TACC machines require a password and a 6-digit security code that changes on the token every 30 seconds.

The following is addressed to Andrea, and mentions items in .cshrc jargon; but with minor adaptation it should show the way for new users using other shells such as zsh.

 Two setup items:
We share group resources.  You may be listed in more than one group, as I am:
==><F'ra><==#jwparke4#51$ groups
G-822755 G-819299
 
We use G-822755 for the quakes work.
(if you open the ALLOCATIONS:PROJECTS AND ALLOCATIONS tab in the Tacc portal you will see the corresponding Projects:
JPL PUB Project (where Bryan first set up our accounts) and
QUAKES, the one we share)
 
You might need to open a consult ticket and ask the SA’s to make QUAKES (G-822755)  your default group.  Check with what group files are created using “ls -lt”.  It might suffice to put “newgrp G-822755” in your .cshrc file.
Once item 1 is dealt with, in order for us to check each other’s results, you need to set your existing and newly created files and directories (including ~, $WORK, and $SCRATCH) to have file group read and directory “x” permissions.  So
Do something to allow group reads and directory crawling,  like:
$ cd
$ cd ..
$ chmod -R 750 andread
 
To handle future created files I have this in my .cshrc:
umask 027
 
If this has gone well, you can follow the directions for image directories and run directories and my run scripts in the wiki.
 https://github.jpl.nasa.gov/kogan/uavsar/wiki/Frontera-Directions:-run-on-$SCRATCH,-save-to-standard-space-on-$WORK. 

