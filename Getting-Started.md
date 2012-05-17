[Note: The long-term plan is to create a full installer.  Git is a little too developer centric for people who just want to use already written Purugins.]

Pre-requisites (using install):
1. git
1. ruby (any version)

For latest release of Purugin:

1. git clone git@github.com:enebo/Purugin.git
1. ruby ./bin/install # This downloads craftbukkit, jruby-complete and other essentials and puts into ../minecraft
1. cd ../minecraft
1. run.sh (or run.bat) 

For testers on unreleased versions of Purugin:

1. git clone git@github.com:enebo/Purugin.git
1. ruby ./bin/install
1. cp Purugin.jar ../minecraft/plugins/Purugin.jar
1. cd ../minecraft
1. run.sh (or run.bat)

For Purugin developers:

1. git clone git@github.com:enebo/Purugin.git
1. ruby ./bin/install
1. Hack purugin source
1. ant
1. cp dist/Purugin.jar ../minecraft/plugins/Purugin.jar
1. cd ../minecraft
1. run.sh (or run.bat)

Manual setup without using install:

1. Download and setup CraftBukkit: [[http://wiki.bukkit.org/Setting_up_a_server]]. CraftBukkit is a wrapper to run your minecraft server and it supports extra features like running multiple worlds in a single CraftBukkit instance (these instructions will also provide instructions for downloading minecraft_server.jar as well).
2. Download jruby: [[http://www.jruby.org/download]].  You want a version of [[jruby-complete.jar|http://jruby.org.s3.amazonaws.com/downloads/1.6.3/jruby-complete-1.6.3.jar]]. It is easiest to put this into the same directory where you installed CraftBukkit. 
3. Download [[Purugin.jar|https://github.com/enebo/Purugin/raw/master/Purugin.jar]].  This assumes you are using the latest version of minecraft (and that this jar has been updated to the latest version of minecraft).  You want to put this jar file into the 'plugins' directory of the CraftBukkit installation from step 1.
4. Run: java -Xms1024M -Xmx1024M -cp jruby-complete-1.6.3.jar:craftbukkit-0.0.1-SNAPSHOT.jar org.bukkit.craftbukkit.Main.  Note that versions of craftbukkit and JRuby are embedded in the jar names, so you may need to edit this command line a little.
5. Enjoy minecraft.

If you are running an earlier version of Minecraft (must be a little familiar with git or github):

You can follow the same instructions, but when you download Purugin.jar you can look at the tags and co the tag which matches the version you want to run (1.7.3.1 is for minecraft 1.7.3 and the 1 means first build which works for this version.  You should always choose the tag with the largest fourth number (1.7.3.6 is better than 1.7.3.1).  For each tag I am placing a Purugin.jar in the root of the project directory.

## An installation tutorial which should work on all Operating systems
<iframe width="560" height="315" src="http://www.youtube.com/embed/kVXtBGpS50Y" frameborder="0" allowfullscreen></iframe>