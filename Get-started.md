Objective-UI uses a small CLI (called **Objective-UI.exe**) used to automate some pre and post build processes, such as cleaning and reducing the generated .js files. <br/>
This CLI also created our project, which will be covered in the following topic.

**Let's install the dependencies and then the base-library:**

* Get Microsoft .NET Runtime version 5.x (or higher) from https://dotnet.microsoft.com/en-us/download/dotnet/
* Get the LTS version of Node.js here https://nodejs.org/en/
* Download the latest Release at https://github.com/marcos8154/Objective-UI/releases
* It will also be interesting to install the "Live Server" extension in your VSCode, by Ritwick Dey https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer
* Unzip and move the 'Objective-UI' folder to an easily accessible location
* Create an "Environment Variable" in your Windows/Linux that points to the path of the 'Objective-UI' folder
* Go to the 'Objective-UI' folder and open the **'Objective-UI.dll.config'** file in an editor

```XML
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <appSettings>
	<add key="VALID_DIST_PROJECT_FOLDERS" value="dist;wwwroot;www;publish;website;webroot;distribution;product;app;webapp"/>
	<add key="NPM_PATH" value="C:\Users\user_name\AppData\Roaming\npm"/>
	<add key="READ_ME" value="C:\Objective-UI\READ-ME.txt" />
	<add key="SDK_PATH" value="C:\Objective-UI\SDK" />
    </appSettings>
</configuration>
```

Among some keys that may have in this file, one of them is the most important:

```XML
<add key="NPM_PATH" value="C:\Users\user_name\AppData\Roaming\npm"/>
```

Enter here the NPM installation path generated on your system

* if you are using Linux, change the paths to a standard compatible with your OS. The CLI is cross-platform thanks to the .NET Core Runtime.