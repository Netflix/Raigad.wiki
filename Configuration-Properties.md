[Configuration Package](https://github.com/Netflix/Raigad/tree/master/raigad/src/main/java/com/netflix/raigad/configuration) provides variety of properties which can be used during bootstrap process and normal processing of ES.

[Properties File](https://github.com/Netflix/Raigad/blob/master/raigad/src/main/java/com/netflix/raigad/configuration/PropertiesConfigSource.java) This class reads properties from "Raigad.properties" and reads all the properties provided in configuration.

[System Properties](https://github.com/Netflix/Raigad/blob/master/raigad/src/main/java/com/netflix/raigad/configuration/SystemPropertiesConfigSource.java) This class reads properties from "System.getProperties()" and reads all the properties provided.

[Properties Interface](https://github.com/Netflix/Raigad/blob/master/raigad/src/main/java/com/netflix/raigad/configuration/IConfiguration.java) This interface is a place holder for all the methods related to configuration.

[Properties Implementor](https://github.com/Netflix/Raigad/blob/master/raigad/src/main/java/com/netflix/raigad/configuration/RaigadConfiguration.java) This class implements above interface and also provides default properties to use.

### How to Use Properties:

Properties inherently use [Archaius](https://github.com/Netflix/Archaius) configuration.

But you can use any of the above methods to supply properties whichever way you would like. (eg. Raigad.properties or System properties)

_**Another way**_ to provide your properties is by using raigad{version}.jar in your web container and 
then implementing IConfiguration interface.