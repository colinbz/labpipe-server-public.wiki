## Download binary releases
Pre-compiled releases can be downloaded from the [releases](https://github.com/colin-bz/labpipe-server-public/releases) page.

### Prerequisite
You will need to install the following components before running the binary jar file:

- JRE 8 and above
- MongoDB (Tested with 4.0.3) <sup>*</sup>

<sup>*</sup> You can also use online MongoDB service providers to avoid setting up the database server yourself. There are popular service providers who provides free plan, including [mLab](https://mlab.com) and [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).

## Build from source code
### Prerequisite
To build from source code, you will need to install the following components:

- JDK 8 and above (Tested with JDK 11)
- MongoDB (Tested with 4.0.3) <sup>*</sup>
- Gradle 5 and above (Tested with 5.4.1 and 5.5)

### Build and run
#### Build artifacts and run
```
gradle clean build
java -jar build/libs/labpipe-server-kotlin-all.jar
```
#### Run from source code
```
gradle clean run
```
If you are using ```gradle run```, you can pass commandline arguments with ```--args```, e.g. ```--args="--help"```.