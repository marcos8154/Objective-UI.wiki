With the **CLI properly configured**, and the **system environment variable defined** 
pointing to the directory where the CLI are located, <br>
let's create a project.

Create a folder (in any location) with the name of your app.<br>
Inside this folder, run the command:

```PowerShell
obj-ui new-project
```
You can also **open this folder with VSCode**, and from VSCode start a Terminal and run this same command
<br>
If all goes well, you will see a folder structure as follows:

```Dir
> .vscode         // a folder dedicated to configuration files between the environment and the IDE
> dist            // the final distribution folder of the app, containing only traditional static files (html,css,js)
> src             // this is the development folder, where we will write pure-OO code with TypeScript
  tsconfig.json   // the general TypeScript configuration file
```

**Let's focus on the .vscode folder first**

Inside the folder, we will see the following file scheme:

```Dir
.vscode
   extensions.json      // Here contains the extensions that the project requires the VSCode to have.
   launch.json          // Project startup configuration. Here is where we set the 'WebRoot' and also the URL of the application      
   settings.json        // This file configures the IDE extensions that were installed
   tasks.json           // This is where we configure the obj-ui CLI call asking to build the project
```

In the **extensions.json** file, the content is as follows:

```JSON
{
    "recommendations": [
        "ms-vscode.live-server"
    ]
}
```

As you can see, by default Objective-UI based projects require the "live-server" extension, which is available in the VSCode repository.<br>
You can replace this with any other http micro-server of your choice. <br><br>

In **launch.json** we will have the following:

```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "msedge",
            "request": "launch",
            "name": "Open index.html",
            "webRoot": "${workspaceFolder}/dist/",       // Here we define the output sub-folder inside the project folder 
            "url": "http://localhost:5501/index.html",   // Here we define the url (with the port) of the index page 
            "preLaunchTask": "Build-WebApp"
        }
    ]
}
```

In **settings.json** :

```
{
    "liveServer.settings.port": 5501,        // We define the port for the web server (live-server)
    "liveServer.settings.root": "./dist/",   // The web-directory where the static files that the server will serve will be
    "files.exclude": {                       // This will just "hide" certain files from the IDE's design panel visual file tree
        "**/.git": true,
        "**/.svn": true,
        "**/.hg": true,
        "**/CVS": true,
        "**/.DS_Store": true,
        "**/Thumbs.db": true
    }
}
```

And finally, in **tasks.json**, basically this is the file that responds when we press the "F5" key in our IDE:

```
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
        
            "label": "Build-WebApp",    // A name for the task
            "type": "shell",            // Indicates that we are going to run via SO shell

            "command": "obj-ui -build"  // Here we invoke the Objective-UI CLI, which will take care of invoking 'TSC' to compile the TypeScript 
        }                               // files and generate them in the output folder we defined earlier
    ]                                   // The CLI is also responsible for some modifications to the files to make them common JavaScript 
}                                       // without special calls to any structure (NodeJs for example)
```


Finally, we have the master of the opera, which is **tsconfig.json**
This is a compiler instruction file for TypeScript *TSC compiler*. <br>
When **'TSC'** command is invoked (remember this is done internally via **'obj-ui -build'** command, which was defined in **tasks.json**), <br>
this file is read by the *TSC compiler*, which then parameterizes the compiler according to the settings

```
{
    "compilerOptions":
    {
        "module": "commonjs",
        "target": "es6",
        "allowJs": false,

        "strict": true,
        "strictNullChecks": false,
        "strictPropertyInitialization": false,
        "importHelpers": true,
        "sourceMap": false,
        "forceConsistentCasingInFileNames": true,
      
        "noImplicitAny": true,
        "outDir": "./dist/",        // Remember to change here if you use another naming for the output directory
        "preserveConstEnums": true
    }
}
```

The library works by default with this configuration. <br>
Maybe some eventual modification fits here to obtain some gain. <br>
However, it is still something to be explored. Feel free to do that :)