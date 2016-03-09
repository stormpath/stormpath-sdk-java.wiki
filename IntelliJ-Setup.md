### This guide walks you through setting up the `stormpath-sdk-java` project in IntelliJ

This guide is relevant if you will be editing or creating test cases within the TCK project or wish to visually select and run specific test cases (rather than running them individually on the command line).

Everything shown below is the one-time process required to get the project setup

1. Clone the project

    ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/clone_stormpath-sdk-java.gif)

1. Fire up IntelliJ (stock community edition shown)

    ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/welcome.png)

1. Configure the `GMavenPlus` plugin

    We recently switched away from the `gmaven-plugin` as it has not had a new release since 2013. 
    The [GMavenPlus](https://github.com/groovy/GMavenPlus) plugin is under active development.

    However, IntelliJ supports the `gmaven-plugin` as a default plugin. `GMavenPlus` must be installed manually.

    1. Open the `plugins` from the main IntelliJ screen

        ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/plugins.png)
    
    1. Click the `Browse repositories...` button at the bottom of the window.

        ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/plugins_browse.png)

    1. Type `gmaven` in the search field at the top and click the `Install` button for `GMavenPlus`.

        ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/gmaven_plus_install.png)

    1. Click the `Restart Intellij IDEA` button

        ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/gmaven_plus_restart.png)

    1. Click the `Restart` button

        ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/restart.png)

1. Click `Open` and select the `pom.xml` file from the `stormpath-sdk-java` folder. Click the `OK` button

    ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/pom_select.png)

    (Note: It may take up to a minute for IntelliJ to download all the dependencies and compile the project the first time)

1. Confirm that project folders are identified properly by IntelliJ

    When you expand one of the modules, say `impl` - and look within the folders, you should see the `src/main/java` is colored blue. This indicates that it's source code. `src/test/groovy` and `src/test/java` should be colored green, which indicates that it's test code.

    ![](https://raw.githubusercontent.com/wiki/stormpath/stormpath-sdk-java/images/intellij_setup/groovy_confirm.png)