# Eclipse: Setup and Configuration

## Eclipse Distro
- recommended: Eclipse STS ([download](http://www.springsource.org/sts))


## Eclipse Configuration <br/>

### set up Eclipse formatter
- import [the code formatter from the course repository](https://github.com/eugenp/REST-With-Spring/tree/master/eclipse) into Eclipse (`Preferences - Java - Code Style - Formatter - Import`)


### Eclipse - Define a new (Tomcat 8) server: <br/>
- download and unarchive the latest Tomcat 8 distribution

- _Preferences - Server - Runtime Environment - Add - Apache Tomcat 8_ - point to the unarchived Tomcat 8 distribution
- add the Servers view in Eclipse (Window - Show View - Servers)
- create a new Server (rightclick - New - Server) and choose the Tomcat 8 Runtime Environment (defined above)
- Customize server (double click the server in the Servers view) 
-- In the *Publishing* section - check _Never Publish Automatically_ <br/>
-- In the *Timeouts* section -  set the _Start_ timeout to 90 sec <br/>


## Eclipse - Other TODOs
- Define the JDK Eclipse uses (by default, Eclipse may use the JRE if one exists on the system)
- Import the project in to Eclipse


### HTML
- Menu: _Window > Preferences > Web > HTML Files > Editor_
- **set**: `Line Width` to **180**
- **check**: `Align final bracket in multi-line element tags`
- **check**: `Indent using spaces`
    - **set**: `Indentation size` to **3**
- **remove**: `input` from Inline Elements
- **uncheck**: everything else (from the Formatting section)

### XML
- Menu: _Window > Preferences > XML > XML Files > Editor_
- **set**: `Line Width` to **180**
- **check**: `Align final bracket in multi-line element tags`
- **check**: `Format comments`
    - **check**: `Join lines`
- **check**: `Indent using spaces`
    - **set**: `Indentation size` to **3**
- **uncheck**: everything else (from the Formatting section)
