Installation
============

Requirements
------------

Script Monkey requires the JDK 1.8 with the Nashorn library `nashorn.jar` to be in the `JAVA_HOME/lib/ext` directory. It is also desirable to use JDK 1.8.0u_40 or later releases because of the issues present in earlier versions.

The plugin will work with the bundled JDK available with new releases of IntelliJ products. If you need to change the Boot JDK for your IntelliJ product, see [Changing Boot JDK](#changing-boot-jdk). 

Installation Procedure
----------------------

You can install the plugin two different ways:

1. download the plugin from [IntelliJ Script Monkey plugin](http://plugins.jetbrains.com/plugin?pr=idea&pluginId=3674) and installing it from disk via <kbd>Settings > Plugins</kbd> and clicking on <kbd>Install plugin from disk...</kbd>

2. Go to <kbd>Settings > Plugins</kbd> and clicking on <kbd>Browse Repositories...</kbd> 
    1. Select Script Monkey from the list of plugins. You can type 'monkey' into the search field to limit the list of plugins.
    2. In the right hand information panel click the install button.

3. Restart the IDE

4. You should see the Script Monkey tool window and main menu item in the IDE.

Troubleshooting
---------------
### Script Monkey Plugin causes exception *Could not load Script Engine*

The nashorn.jar files is needed to run this plugin. This error means that the boot jdk for the IDE does not have this library included. You will need to change the boot jdk for the IDE to use this plugin, see [Changing Boot JDK](#changing-boot-jdk)

### Script Monkey Plugin is working but global variables are missing

If you type `alert` in the Script Monkey JS Shell tool window prompt then hit enter you should see the listing of the alert function:

```js
js>alert
function alert(msg, title) {
    var JOptionPane = javax.swing.JOptionPane;
    msgBox(msg, title, JOptionPane.INFORMATION_MESSAGE);
}
js>
```
If instead you get:

```
js>alert
ReferenceError: "alert" is not defined in <Script Monkey JS Shell> at line 1
js>
``` 

This means that the global initalization script files are missing from the user HOME directory. On IDE startup, the plugin will copy its JS script library to the USER_HOME directory under scriptMonkey subdirectory. After the first run you should find the following under the system dependent user `HOME` directory:

```
scriptMonkey
└── js
    ├── global
    │   ├── gui.js
    │   ├── gui.js.bak
    │   ├── init.js
    │   ├── init.js.bak
    │   ├── intellij.js
    │   └── intellij.js.bak
    ├── lib
    │   └── trimpath.js
    ├── plugin-script
    │   ├── codespointer.js
    │   ├── codespointer.js.bak
    │   ├── timebar.js
    │   ├── timebar.js.bak
    │   ├── tools.js
    │   └── tools.js.bak
    └── samples
        ├── AntVersion.js
        ├── AntVersion.js.bak
        ├── BackupProjectFolder.js
        ├── BackupProjectFolder.js.bak
        ├── EchoEnvironmentVariables.js
        ├── EchoEnvironmentVariables.js.bak
        ├── FileStatistics.js
        ├── FileStatistics.js.bak
        ├── HelloRhino.js
        ├── ZipAndEmailProject.js
        └── ZipAndEmailProject.js.bak

5 directories, 24 files
```

If these files are missing then the global variables that are created by these scripts will be missing. These files are stored in the js.jar in the plugin's zip distribution file.

As a workaround you can extract the files from js.jar (it is just a zip file with a different extension) into the user `HOME` directory. 

It would also help if you make report a quick bug report on the [Script Monkey Issues page](https://github.com/siddii/scriptmonkey/issues) that this installation problem has occurred for your system configuration. Please let us know your IDE type, version number and the boot JDK version, a screenshot of the about dialog will have all the needed information so you can just include that and the version of the plugin that you have installed. You can find it in the IDE settings under <kbd>Settings > Plugins</kbd> by selecting Script Monkey from the installed plugins list. The installed version will be at the top of the information pane for the plugin.

### Changing Boot JDK
For earlier versions you can find the instructions in [Selecting the JDK version the IDE will run under](https://intellij-support.jetbrains.com/hc/en-us/articles/206827547-Selecting-the-JDK-version-the-IDE-will-run-under). 

For later products, starting with build 141 (not sure about the exact build cutoff, could be ), you can add a boot jdk config file to the product's configuration directory with the full path of the location of the JDK you want the product to use:

|Product|Boot JDK Config File|
|-------|--------------------|
|InjelliJ IDEA Ultimate & Community Edition| `idea.jdk`|
|PhpStorm| `phpstorm.jdk`|
|WebStorm| `webstorm.jdk`|
|PyCharm| `pycharm.jdk`|
| Other products probably follow a similar naming convention.|feel free to add to this list.|

The list of directories used by the IDE is operating system dependent, see [Directories used by the IDE to store settings, caches, plugins and logs – JetBrains Support](https://intellij-support.jetbrains.com/hc/en-us/articles/206827437-Directories-used-by-the-IDE-to-store-settings-caches-plugins-and-logs)