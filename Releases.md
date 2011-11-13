# About releases

All releases are listed here.  Note that running bin/install always retrieves the latest stable release.  If you upgrade your client past the version of Minecraft supported by Purugin, then you will need to wait until Purugin development catches up.

The version numbers listed are of the format:

   {1.8.1}.{n} 

Where the all but the last digit represent the Minecraft release and the last digit represents the particular release of Purugin against that version.  1.8.1.2 is the second release of Purugin which works for Minecraft 1.8.1.  Note, that if are running an older version of Minecraft server you can get the top-level Purugin.jar in the repository clone using these versions of git tags (if you don't understand this I recommend upgrading to the latest version).

# Updating releases

Using any Ruby 1.9 runtime:

    git clone git://github.com/enebo/Purugin.git
    ruby19 bin/install

This retrieves all bits you need and puts them into ../minecraft.

# 1.8.1.3 (we need 1.0)

1. Purugins can be put into another directory instead of plugins by setting 'path' in Purugin's config.yml (thanks aumgn)
1. Improve unloading of constants on dynamic reloads of purugins
1. ports.rb example: colorize sign text
1. new &0...&9 + &a..&f shorter colorization values (see minepedia and colors)
1. Add block? and item? methods to PlayerInteractionEvent
1. Material data no longer hardcoded in Purugin source files
1. Event mappings to Bukkit equivalents no longer hardcoded in Purugin source files
1. [BUG] Prevent ClassCastException with PluginEvent because of ServerListener (thanks aumgn)

# 1.8.1.2 (flying wombat)

This release does two things:

1. Bad loading on Ubuntu (possibly other envs)

This fix addresses a problem reported on Ubuntu where the bootstrapping logic for Purugin.jar was not working using relative paths (which does work on Solaris, Windows, and MacOS).  If you get an error similiar to:

    09:32:38 [SEVERE] LoadError: no such file to load -- bukkit
      require at org/jruby/RubyKernel.java:1038 (root) at /purugin.rb:5

Then upgrading (re-running bin/install) will fix this.

2. Magical loading/reloading of purugins in your plugins directory based on mtime changes

The second thing added to this release is experimental loading and reloading of purugins.  So if you copy a purugin into your plugins directly, then your minecraft server should detect this and automatically load the purugin.  If you edit a plugin already installed, then once you save you should get your purugin automatically reloaded!  Beware:  This is a new feature and there was some ugly-ish code to make this happen, so always be sure to make frequent backups of your world.  Also please open issues as you find them.

# 1.8.1.1 (rubyconf)

This was a baseline release for the rubyconf talk I was giving on modding Minecraft.