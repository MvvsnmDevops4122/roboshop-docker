# Docker best practice

# Build Stage
FROM node:24.23.0-alpine AS builder

# Set working directory
WORKDIR /app

# Copy package.json and JavaScript files
COPY package.json *.js ./

# Install Node.js dependencies and create node_modules directory
RUN npm install


# Final Stage
FROM node:24.23.0-alpine

# Set working directory
WORKDIR /app

# Specify application port
EXPOSE 8080

# Create a system group and system user
# Change /app directory ownership to roboshop
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app

# Copy application files and installed dependencies from the builder stage
COPY --from=builder /app /app

# Run the application as a non-root user
USER roboshop

# Start the Node.js application
CMD ["node", "server.js"]


# FROM node:24.23.0
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# CMD [ "node", "server.js" ]

