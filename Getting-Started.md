At this time I am looking into the best mechanism for hosting Purugin.jar for simple download.  The instructions below show you how to build and install Purugin.  You can also look at (https://github.com/elight/purugin_server) if you want to get running quickly without building anything.

To get a working Purugin.jar you should:

1. Hava Java installed
1. Have Maven installed

What you should do to compile and install Purugin.jar:

1. Git clone this repository
1. mvn package
1. cp pkg/Purugin-*jar ../MY_MINECRAFT_SERVER_DIR/plugins/Purugin.jar

If you do not have a Minecraft server installation you can look at CraftBukkit's site: [[http://wiki.bukkit.org/Setting_up_a_server]]. CraftBukkit is a wrapper to run your minecraft server and it supports extra features like running multiple worlds in a single CraftBukkit instance (these instructions will also provide instructions for downloading minecraft_server.jar as well). 

Once you have Purugin.jar installed in the Purugin's directory you can start your server as described in CraftBukkits documentation.  I typically use:

    java -Xms1024M -Xmx1024M -cp craftbukkit-0.0.1-SNAPSHOT.jar org.bukkit.craftbukkit.Main
