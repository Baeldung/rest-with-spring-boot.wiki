
# Environment Variables

- `envTarget` - defines the active Spring profiles (see: [Spring 3.1 M1: Introducing @Profile](http://blog.springsource.com/2011/02/14/spring-3-1-m1-introducing-profile/) )
- `persistenceTarget` - groups together persistence related properties
- `webTarget` - groups together HTTP related properties (mostly for testing purposes)


- **note**: even though the `...EnvTarget` variables do have defaults, they still need to be explicitly specified for the web server to correctly start; these are the only variables that need to be explicitly set


# Detailed Options

### `envTarget`
- default: `dev`
- all values: `client_cloud_dev`, `client_cloud`, `client_nocloud`, `noclient_nocloud`

###  `persistenceTarget`
- default: `h2`
- all values: `h2`, `hsqldb`, `mysql`

### `webTarget`
- default: `dev`
- all values: `cargo`, `dev`
