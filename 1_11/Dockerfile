FROM amazoncorretto:8-jdk 
EXPOSE 8080
WORKDIR /usr/local/bin/simple-button
COPY ./pom.xml .
COPY mvnw* .
COPY . .
RUN ./mvnw package
CMD ["java", "-jar", "./target/docker-example-1.1.3.jar"]
