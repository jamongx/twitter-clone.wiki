```
FROM amazoncorretto:17

WORKDIR /app

COPY ./*.jar /app/twitter-clone-user-service.jar
ENTRYPOINT ["java", "-jar", "twitter-clone-user-service.jar"]
```