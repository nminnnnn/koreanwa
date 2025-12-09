FROM eclipse-temurin:21-jdk AS build
WORKDIR /app

# Copy Gradle wrapper and build scripts
COPY gradlew gradlew.bat build.gradle ./ 
COPY gradle ./gradle

# Copy source
COPY src ./src

# Build executable JAR (skip tests for faster container build)
RUN ./gradlew bootJar -x test

FROM eclipse-temurin:21-jre
WORKDIR /app

# Copy the fat jar from the build stage
COPY --from=build /app/build/libs/*.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
