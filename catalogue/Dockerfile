# Docker best practice

# Build stage
FROM node:24.23.0-alpine AS builder
WORKDIR /app
COPY package.json ./
COPY *.js ./
# Install dependencies and create node_modules
RUN npm install


# Final stage
FROM node:24.23.0-alpine
WORKDIR /app
EXPOSE 8080
# Create a system group and system user, and add the user to the group(alpine os)
# Sets the user and group ownership
RUN addgroup -S roboshop && adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app 
# Copy application files and node_modules from the builder stage
COPY --from=builder /app /app
USER roboshop
CMD [ "node", "server.js" ]



# create docker file for build the catalogue image

# FROM node:24.23.0
# EXPOSE 8080
# WORKDIR /app
# COPY package.json ./
# COPY *.js ./
# RUN npm install
# ENV MONGO_URL="mongodb://mongodb:27017/catalogue"
# CMD [ "node", "server.js" ]
