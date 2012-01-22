# Eclipse: Setup and Configuration
### Eclipse - Setup and Configuration <br/>
- needed plugins: _m2e_ (not the old m2eclipse), _Maven Integration for WTP_ <br/>

### Eclipse - Define a new (Tomcat 7) server: <br/>

- in Preferences - Server - Runtime Environments - add a new environment based on a Tomcat 7 server <br/>

- in the Servers view - create a new server from the Tomcat 7 environment <br/>

- Customize server (double click the server in the Servers view) 
-- In the *Publishing* section - check _Never Publish Automatically_ <br/>
-- In the *Timeouts* section -  set the _Start_ timeout to 90 sec <br/>
-- Open launch configuration: <br/>
--- in the Arguments tab - add to the VM Arguments: `-Xmx512m -XX:MaxPermSize=256m` <br/>
--- in the Environment tab - define the following variable: `spring.profiles.active = production` <br/>
