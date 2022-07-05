Two possibilities, contributing a **plugin** or contributing a **module**. 

## 2 Collaborating for the app

+ Fork the repository
+ Clone from your forked repository
+ Checkout the development branch
+ Create a new branch for you to work on
+ Build (follow instructions **Build the App**)

### 2.1 Contributing a plugin
Creating a plugin is simple. Assuming that, 
```bash=
$CEMRG_SOURCE = /path/to/clone/of/cemrgapp
$CEMRG_BUILD = /path/to/cemrgapp/build/folder
```
Then, once you build CemrgApp, you have access to the plugin generator, first go to the following folder: 
```bash=
cd $CEMRG_BUILD/MITK-build/bin
```
Then, create the folder structure of your plugin like 
the example below: 
```bash=
./MitkPluginGenerator -y --out-dir /path/to/output_dir \ 
    --license /LICENSE \ 
    --vendor KCL \ 
    --project-copyright $CEMRG_SOURCE/Copyright.txt \
    --project-app-name CemrgApp \ 
    --view-class "ClassNameView" \ 
    --view-name "Class Name" \ 
    --plugin-symbolic-name kcl.cemrgapp.classname \ 
    --plugin-name "Name of Plugin"
```

If you are using this guide to create your own plugin, 
change the following line to your needs
```bash=
./MitkPluginGenerator -y -o /path/to/output_dir -vc "ClassNameView" -vn "Class Name" -ps kcl.cemrgapp.scar -pn "Name of Plugin" --project-app-name CemrgApp --vendor KCL --license $CEMRG_SOURCE/LICENSE --project-copyright $CEMRG_SOURCE/Copyright.txt
```

**Modify created plugin to match our plugins**
- Code standards
- Same structure
- Add to PluginList.cmake file

**Create new perspective on `kcl.cemrgapp.mainapp`** 
These steps will help you add your plugin to CemrgApp as a perspective.
- Create perspective: `QMitkCemrgYourNewPerspective.{h, cpp}`, then 
- Add a call to it in `kcl_cemrgapp_mainapp_Activator.cpp`,
- Add it to `plugin.xml`, and
- Add it to `files.cmake`

### 2.2 Contributing a module