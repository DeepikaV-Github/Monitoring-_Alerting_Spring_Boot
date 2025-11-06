# Use Java 17
FROM eclipse-temurin:24-jre

WORKDIR /app

# Copy the built jar
COPY build/libs/demo-0.0.1-SNAPSHOT.jar app.jar

# Expose Eureka port
EXPOSE 8761

# Run the jar
ENTRYPOINT ["java", "-jar", "app.jar"]
