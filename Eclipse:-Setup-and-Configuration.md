# Eclipse: Setup and Configuration

- Eclipse 3.7.1 EE is recommended for development (Eclipse STS 3.8.1 may also be used) <br/>


## Eclipse configuration <br/>
### set up Eclipse formatter
- _Preferences - Java - Code Style - Formatter - Import_ (the formatter is located in the trunk/webservice/eclipse directory)


## Eclipse - Plugins <br/>

- **required** plugins: _m2e_ (not the old m2eclipse), _Maven Integration for WTP_ <br/>
- note: Eclipse STS has m2e already installed

- **optional**: **egit**/**jgit** (Info: http://www.eclipse.org/egit/download/) <br/>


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

