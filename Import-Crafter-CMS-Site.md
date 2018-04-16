# Import Crafter CMS Site

1. Use _File | New | Project from Existing Sources_,  _File | New | Module from Existing Sources_ Or _Import Project_
   ![](https://raw.githubusercontent.com/wiki/cortiz/crafter-IntelliJ-plugin/img/import_site_start_window.png)

2. Select the Root folder of the Crafter CMS site you want to import. Usually something like _crafter-auth_install/data/repos/sites/samplesite/sandbox_

![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select.png)    

3. Use the _Import Project from External Model_, 
![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type.png)

the options now should be enabled, choose _Crafter CMS Site_ 

![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type_crafter.png)

4. If is the first time IntelliJ is running [you must setup an SDK](https://www.jetbrains.com/help/idea/creating-and-managing-projects.html#configure-jdk), keep in mind that for Crafter CMS 2.5 JDK must be 7, for 3.0 Java 8 JDK is needed.

![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type_crafter_noJDK.png)


5. You also need to set up a _"Crafter SDK_". A _Crafter SDK_ is a collection of all jars/classes that are available to be used in the Groovy scripting context.

    5.1 Download the _Crafter SDK_ [2.5.15](http://crafter.jmpeax.com/crafterSDK2.5.15.zip) or [3.0.10](http://crafter.jmpeax.com/crafterSDK2.5.15.zip).
    
    5.2 Extract the _Crafter SDK_.

    5.3 Use the _..._ button next to the Selection Box to create 
    a new Library

![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type_crafter_sdk.png)

   5.4 Navigate to the folder where _Crafter SDK_ was extracted.

   5.5 The selection box should now be filled with the _Crafter SDK_ version.
![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type_crafter_withJDK.png)

6. After completing the Import wizard, you should be available to see this

![](https://raw.githubusercontent.com/wiki/cortiz/crafter-intellij-plugin/img/import_site_select_build_type_crafter_loadedTree.png)
