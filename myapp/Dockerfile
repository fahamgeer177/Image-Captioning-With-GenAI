# Use the official Python image with version 3.10
FROM python:3.10

# Set the working directory to /app
WORKDIR /app

# Copy the requirements.txt file into the image
COPY requirements.txt requirements.txt

# Install the dependencies from requirements.txt
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy the rest of your application's source code into the image
COPY . .

# Specify the command to run your application
CMD ["python", "demo.py"]
