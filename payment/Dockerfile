
# Build Stage
FROM python:3.14 AS builder

# Set working directory
WORKDIR /app

# Copy Python dependencies file
COPY requirements.txt .

# Install Python dependencies into a separate directory (/install)
# These dependencies will be copied into the final stage
RUN pip install --prefix=/install -r requirements.txt


# Final Stage
FROM python:3.14-alpine

# Specify application port
EXPOSE 8080

# Set working directory
WORKDIR /app

# Create a system group and system user
# Change /app directory ownership to roboshop
RUN addgroup -S roboshop && \
    adduser -S roboshop -G roboshop && \
    chown -R roboshop:roboshop /app

# Copy Python dependencies from the builder stage to the standard Python installation directory.
# Python automatically searches its standard package directories, such as /usr/local/lib/python3.14/site-packages/
COPY --from=builder /install /usr/local

# Copy Python application files into the final image
COPY *.py .

# Switch from root user to non-root roboshop user
USER roboshop

# Start the Payment application using Gunicorn
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]




# FROM python:3.14
# WORKDIR /app
# EXPOSE 8080
# COPY requirements.txt .
# RUN pip install -r requirements.txt
# COPY *.py .
# CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]