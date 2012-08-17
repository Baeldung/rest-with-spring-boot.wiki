# Eclipse: Setup and Configuration
- note: Eclipse 3.x (EE) is recommended for development (Eclipse STS can also be used) <br/>

## Eclipse Plugins
### the `m2e` plugin: 
- list of install URIs: http://eclipse.org/m2e/download/

### the `m2e-wtp` plugin (`m2e` plugin required for this)
- list of install URIs: http://www.eclipse.org/m2e-wtp/download/


## Eclipse Configuration <br/>
### set up Eclipse formatter
- the code formatter is located here: 
https://github.com/eugenp/REST/tree/master/eclipse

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
--- in the Arguments tab - add to the VM Arguments: `-Xmx512m -XX:MaxPermSize=256m` <br/>
--- (NEW - TOMCAT) in the Arguments tab - add to the VM Arguments: `-Dorg.apache.coyote.USE_CUSTOM_STATUS_MSG_IN_HEADER=true`

