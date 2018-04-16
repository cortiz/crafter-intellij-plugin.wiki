# Debug Crafter CMS site scripts.

With the Crafter CMS Intellij Plugin you are available to debug local (or remote) groovy scripts (classes,rest,filters,controllers and pages) to do so:

1. Make sure that Crafter CMS is running in a [debug mode](http://docs.craftercms.org/en/3.0/developers/projects/craftercms/index.html?highlight=debug#authoring-and-delivery-environment-scripts)

2. [Create a Remote Debug Configuration](https://www.jetbrains.com/help/idea/creating-and-editing-run-debug-configurations.html)

    2.1 Make sure to use Crafer CMS default debug port (8000)

    ![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/groovyDebug1.gif)    

3. Start the debug session

    ![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/groovyDebug2.gif)   


### Notes:

1. Crafter CMS engine will cache all Groovy classes, any change made in the classes must be follow by a call to [_/api/1/site/context/rebuild_](http://docs.craftercms.org/en/3.0/developers/projects/engine/api/site/context/rebuild.html) like this: http://localhost:8080/api/1/site/context/rebuild