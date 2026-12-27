
# Build Stage
FROM maven:3.10.3-eclipse-temurin-25 AS builder

# Set working directory
WORKDIR /app

# Copy Maven configuration file
COPY pom.xml .

# Copy application source code
COPY src/ ./src/

# Build the Java application and generate JAR file
RUN mvn clean package

# Rename/move the generated JAR file
RUN mv target/shipping.jar shipping.jar


# Final Stage
FROM eclipse-temurin:25-jre-alpine

# Specify application port
EXPOSE 8080

# Set working directory
WORKDIR /app

# Create a system group and system user
# Change /app directory ownership to roboshop
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app

# Copy the shipping.jar file from the builder stage to the final image
# Assign ownership of the copied file to the roboshop user and group instead of root
COPY --from=builder --chown=roboshop:roboshop /app/shipping.jar shipping.jar

# Switch from root user to non-root roboshop user
USER roboshop

# Start the Java application
CMD ["java", "-jar", "shipping.jar"]




# FROM maven:3.10.3-eclipse-temurin-25
# WORKDIR /app
# EXPOSE 8080
# COPY pom.xml .
# COPY src/ ./src/
# RUN mvn clean package
# RUN mv target/shipping.jar shipping.jar
# CMD [ "java", "-jar", "shipping.jar" ]
