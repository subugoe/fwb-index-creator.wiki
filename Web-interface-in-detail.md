## Implementation

The web interface of the Importer is implemented with the Spring Boot framework. After you compile the whole project, there will be a .jar file inside the target/ directory of the corresponding Maven submodule. You can run it just like a normal Java program using the -jar option: `java -jar xxx.jar`. This will start the web interface and bind it to the default port 8080 (consult the Spring Boot docs on how to change the port). Now, it is a web application running on localhost:8080. However, it won't work properly, unless all the configuration values are available (see the next section). Another way to start the web interface is by using Docker (see [[Docker]]).

## Configuration