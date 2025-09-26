// Jenkinsfile
// A declarative pipeline script for building and deploying a Flask application with Docker.

pipeline {
    // Agent is set to 'any', meaning the pipeline can run on any available Jenkins agent.
    // For more complex setups, you might use a specific label or Docker image.
    agent any

    // Define environment variables for the project.
    environment {
        // The name of the Docker image to be built.
        IMAGE_NAME = 'my-flask-app'
        // The name for the running container.
        CONTAINER_NAME = 'my-flask-app-container'
    }

    stages {
        // Stage to build the Docker image for the application.
        stage('Build') {
            steps {
                script {
                    // Use the `sh` command to execute the Docker build command directly.
                    // The `-t` flag tags the image with the specified name.
                    // The `.` indicates that the Dockerfile is in the current directory.
                    echo "Building Docker image..."
                    sh "docker build -t ${IMAGE_NAME} ."
                    echo "Docker image built successfully."
                }
            }
        }

        // Stage to run tests. This is a placeholder; you would add your test commands here.
        stage('Test') {
            steps {
                echo "Running tests..."
                // Example:
                // sh 'python -m pytest'
                echo "Tests passed."
            }
        }

        // Stage to deploy the application by running the Docker container.
        stage('Deploy') {
            steps {
                script {
                    echo "Deploying application..."

                    // Check if a container with the same name already exists and stop it if it does.
                    // The `|| true` prevents the script from failing if the container doesn't exist.
                    echo "Stopping existing container..."
                    sh "docker stop ${CONTAINER_NAME} || true"

                    // Remove the old container to avoid naming conflicts.
                    echo "Removing old container..."
                    sh "docker rm ${CONTAINER_NAME} || true"

                    // Run the new container in detached mode (`-d`).
                    // Assign a name (`--name`) and map the ports (`-p`).
                    // The image is specified by its tag.
                    echo "Starting new container..."
                    sh "docker run -d --name ${CONTAINER_NAME} -p 5000:5000 ${IMAGE_NAME}"

                    echo "Deployment complete! Application is running on port 5000."
                }
            }
        }
    }
}
