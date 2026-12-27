# Contexto do build: a raiz do repositorio (docker build -f docker/Dockerfile .)
FROM maven:3.9-amazoncorretto-21 AS build
WORKDIR /build
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src ./src
RUN mvn -B -q package -DskipTests

FROM amazoncorretto:21
LABEL authors="leonardogloria"
WORKDIR /app
COPY --from=build /build/target/cars-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
