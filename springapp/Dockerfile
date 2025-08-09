# Use the official Ubuntu 20.04 base image
FROM ubuntu:20.04

# Set the working directory inside the container
WORKDIR /app

# Set environment variables to avoid interactive prompts during package installation
ENV DEBIAN_FRONTEND=noninteractive

# Install OpenJDK 17, Maven, and other necessary tools
RUN apt-get update && \
    apt-get install -y openjdk-17-jdk maven && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Verify Java installation
RUN java -version && \
    echo "JAVA_HOME is set to: $JAVA_HOME" || echo "JAVA_HOME not set, setting manually" && \
    export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 && \
    echo "JAVA_HOME set to: $JAVA_HOME"

# Copy the Maven project files
COPY . .


# Ensure Maven wrapper is executable and build the application
RUN  mvn clean package -DskipTests

# Expose the application port
EXPOSE 8082

# Run as non-root user for security
RUN addgroup --system appgroup && adduser --system --ingroup appgroup --no-create-home appuser
USER appuser

# Command to run the application
CMD ["java", "-jar", "target/springapp-0.0.1-SNAPSHOT.jar"]