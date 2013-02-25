You have two routes:

# I am not a 'Java' programmer

Please download [Purugin.jar](http://dev.bukkit.org/media/files/675/889/purugin-1.4.7-R1.0.1-bukkit-1.4.7-R1.0-SNAPSHOT.jar) and copy it into your plugins directory.  If you are unfamiliar with setting up your own CraftBukkit server for Minecraft you should visit the page[setting up a server](http://wiki.bukkit.org/Setting_up_a_server). 

One additional thing you should do if you want to use Rubygems is specify a GEM_HOME:

```text
    GEM_HOME=./gems java -Xms1024M -Xmx1024M -jar craftbukkit.jar
```

# I want to build Purugin myself

To get a working Purugin.jar you should:

1. Hava Java installed
1. Have Maven installed

What you should do to compile and install Purugin.jar:

1. Git clone this repository
1. mvn package
1. cp target/purugin-*jar ../MY_MINECRAFT_SERVER_DIR/plugins/Purugin.jar

If you do not have a Minecraft server installation you can look at CraftBukkit's site [setting up a server](http://wiki.bukkit.org/Setting_up_a_server). 

Once you have Purugin.jar installed in the Purugin's directory you can start your server as described in CraftBukkits documentation.  I typically use:

```text
    GEM_HOME=./gems java -Xms1024M -Xmx1024M -jar craftbukkit.jar
```