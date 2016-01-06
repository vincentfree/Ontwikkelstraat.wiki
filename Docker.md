## Intro:

De volgende onderdelen worden behandeld op deze pagina:
* Dockerhub
* Dockerfile
* Data volumes

### [Dockerhub](http://hub.docker.com)

### Dockerfile
#### Opbouw van een Dockerfile:

    # voert automatisch install uit
    FROM maven:3-jdk-8-onbuild
    
    # commando voor het uitvoeren van java jar
    CMD ["java", "-jar", "/usr/src/app/target/Ontwikkelstraat-0.0.1-SNAPSHOT.jar"]

#### Gebruik van Dockerfile:

Navigeer naar directory waar de Dockerfile staat en voer het volgende commando uit:
    docker build

Controleer of er een nieuwe image aan je lokale repository is toegevoegd met
    docker images
Als het goed is staat er een nieuwe image bij, waarbij zowel de repository naam als tag <none> zijn.

Gebruik [tag](https://docs.docker.com/engine/reference/commandline/tag/) om een naam aan de repository toe te voegen

    docker tag <id van image> atostsnoord/test:v1

#### Resultaat:

### Data volumes
Waarom data volumes?
