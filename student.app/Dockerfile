#FROM openjdk:17-jdk-slim
## Copy JAR into container
#COPY target/student-app.jar student-app.jar
#ENTRYPOINT ["java", "-jar", "/target/student-app.jar"]


FROM openjdk:17-jdk-slim
COPY target/student-app.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
