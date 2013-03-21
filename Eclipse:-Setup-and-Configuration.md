# Eclipse: Setup and Configuration

## Eclipse Distro
- recommended: Eclipse STS ([download](http://www.springsource.org/sts))
- other options: Eclipse 3.x EE can also be used (but it requires some additional setup) <br/>


## Eclipse Plugins (already included in Eclipse STS)
- the `m2e` plugin - [install URLs](http://eclipse.org/m2e/download/)
- the `m2e-wtp` plugin (`m2e` plugin required for this) - [install URLs](http://www.eclipse.org/m2e-wtp/download/)


## Eclipse Configuration <br/>
### set up Eclipse formatter
- import [the code formatter from the course repository](https://github.com/eugenp/REST/tree/master/eclipse) into Eclipse
- _Preferences - Java - Code Style - Formatter - Import_


## Eclipse - Other TODOs

### Eclipse - Define a new (Tomcat 7) server: <br/>
- download and unarchive the latest Tomcat 7 distribution

- _Preferences - Server - Runtime Environment - Add - Apache Tomcat 7_ - point to the unarchived Tomcat 7 distribution
- add the Servers view in Eclipse (Window - Show View - Servers)
- create a new Server (rightclick - New - Server) and choose the Tomcat 7 Runtime Environment (defined above)
- Customize server (double click the server in the Servers view) 
-- In the *Publishing* section - check _Never Publish Automatically_ <br/>
-- In the *Timeouts* section -  set the _Start_ timeout to 90 sec <br/>
-- Open launch configuration: <br/>
--- in the Arguments tab - add to the VM Arguments: 
```
-Xmx512m 
-XX:MaxPermSize=256m
-Dorg.apache.coyote.USE_CUSTOM_STATUS_MSG_IN_HEADER=true
```

- in the `Environment` tab, add: `envTarget=dev`



## Eclipse - Editors Configuration
### General
- Menu: _Window > Preferences > General > Workspace_:
    - **set**: `Text file encoding` to **UTF-8**
    - **set**: `New text file line delimiter` to:
        - **Default (UNIX)** on Linux or Mac
        - **Default (Windows)** on Windows

**Note:** use the combobox for encoding, do not enter the value from keyboard.

**Note:** Eclipse **does not** honor the `New text file line delimiter` setting for files in `.settings` directory and always uses native line endings. Therefore to keep all the line endings in the repository consistent native line endings should be used. To keep Linux <-> Windows interoperability conversion will be performed by git. 

### Java
- Download: https://github.com/jasonkolb/Launchpad/tree/master/eclipse
- Menu: _Window > Preferences > Java > Code Style > Formatter > Import_, choose the file downloaded above (same for the JS formatter)

### HTML
- Menu: _Window > Preferences > Web > HTML Files > Editor_
- **set**: `Line Width` to **180**
- **check**: `Align final bracket in multi-line element tags`
- **check**: `Indent using spaces`
    - **set**: `Indentation size` to **2**
- **remove**: `input` from Inline Elements
- **uncheck**: everything else (from the Formatting section)

### XML
- Menu: _Window > Preferences > XML > XML Files > Editor_
- **set**: `Line Width` to **180**
- **check**: `Align final bracket in multi-line element tags`
- **check**: `Format comments`
    - **check**: `Join lines`
- **check**: `Indent using spaces`
    - **set**: `Indentation size` to **2**
- **uncheck**: everything else (from the Formatting section)

## Eclipse - Other TODOs
- Define the JDK Eclipse uses (by default, Eclipse only has the JRE defined)

### Eclipse - How to install plug-ins

Eclipse plug-ings are installed and updated from so-called _update sites_. Please use the update site url **exactly as provided**, sometimes there is a trailing slash, sometimes not.

- Menu: _Help > Install New Software_
- Check whether update site of your plug-in is listed in the drop-down left to the **Add** button.
- If not, press _Add_:
    - Fill in a reasonable name for the repository in the _Name_ field
    - Put the update site **exactly as provided** into the URL field.
    - Press _Ok_
- Select the update site of your plug-in from the drop-down list.
- Check the checkbox(es) next to the plugin(s) you require
- Press _Next_
- Accept the license
- Wait for the installation to finish and restart the IDE.

## Step by Step instructions on setting up/building a Project

- Clone the git repository
- Build the project from the command prompt using: `mvn install`
- Import the project in to Eclipse using the menu option: _File > Import > General > Existing projects in to workspace_
