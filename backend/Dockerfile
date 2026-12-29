# Build stage
FROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:21-jre

WORKDIR /appFROM maven:3.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY . .

RUN mvn clean package -DskipTests

FROM eclipse-temurin:21-jre

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar

EXPOSE 10000

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=60.0"

ENTRYPOINT ["java", "-jar", "app.jar"]

COPY --from=build /app/target/*.jar app.jar

EXPOSE 10000

ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=60.0"

ENTRYPOINT ["java", "-jar", "app.jar"]
