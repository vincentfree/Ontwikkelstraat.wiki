# Docker

## Topics:
* Dockerfile
* Data volumes

### Dockerfile
Opbouw van een Dockerfile:

    # voert automatisch install uit
    FROM maven:3-jdk-8-onbuild
    
    # commando voor het uitvoeren van java jar
    CMD ["java", "-jar", "/usr/src/app/target/Ontwikkelstraat-0.0.1-SNAPSHOT.jar"]

Gebruik van Dockerfile:

Resultaat:

### Data volumes
Waarom data volumes?
