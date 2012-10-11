
# Hit the ground running
```
git clone git://github.com/eugenp/REST.git
cd REST
mvn install
mvn -Pintegration cargo:run -f sec/pom.xml
```

# Build With Integration Tests
```
mvn clean install -Pintegration
```

# Run the project
- run with standard settings: 
`mvn -Pintegration cargo:run -f sec/pom.xml`

- run on different port: 
`mvn -Pintegration -Dcargo.servlet.port=8081 cargo:run -f sec/pom.xml`
